---
title: Deploy Vault Across Data Centers (DC-DR) | KubeVault
menu:
  docs_{{ .version }}:
    identifier: deploy-dc-dr
    name: Deploy DC-DR
    parent: dc-dr-guides
    weight: 10
menu_name: docs_{{ .version }}
section_menu_id: guides
---

> New to KubeVault? Please start [here](/docs/concepts/README.md).

# Cross Data Center Disaster Recovery (DC-DR) for VaultServer

## Introduction

KubeVault can run one Vault (OpenBao) HA cluster across several data centers (Kubernetes clusters). Every **Member** data center runs `spec.replicas` unsealed Vault pods, all backed by one shared HA PostgreSQL database. Standby pods are already running and unsealed in every site, so when a data center is lost Vault fails over automatically, with no manual promotion and without depending on the hub to unseal standbys.

This guide is an end-to-end setup. Starting from three empty Kubernetes clusters, it walks you through:

- [Open Cluster Management](https://open-cluster-management.io/) (OCM) for multi-cluster orchestration,
- KubeSlice for pod-to-pod network connectivity across clusters,
- `dr-controlplane` for failover coordination,
- `PetSet`, `CattleSet`, `PlacementPolicy` and `FailoverGroup` for data-center-aware workloads,
- a distributed KubeDB PostgreSQL as the shared storage backend, and
- a distributed `VaultServer` (`spec.distributed: true`) on top of it, followed by a planned switchover and an unplanned failover.

## How it works

```
     DC A (Member)                 DC B (Member)                 DC W (Arbiter / Witness)
+-----------------------+     +-----------------------+     +----------------------------+
| hub node (API + etcd) |     | hub node (API + etcd) |     | etcd tie-breaker / hub     |
+-----------------------+     +-----------------------+     +----------------------------+
| dc-a: CattleSet Pods  |     | dc-b: CattleSet Pods  |     | (no Vault pods on Arbiter) |
|  - vault + unsealer   |     |  - vault + unsealer   |     +----------------------------+
|  - dr-controlplane    |     |  - dr-controlplane    |
|    marker + gate      |     |    marker + gate      |
+-----------+-----------+     +-----------+-----------+
            |                             |
            +-----> Shared HA PostgreSQL <+
                 (reachable from every DC)
```

Key pieces of the architecture:

- **Hub (coordination plane):** The OCM hub runs the KubeVault operator, the `CattleSet` controller, `dr-controlplane`'s topology/addon controllers, the `VaultServer`, `PlacementPolicy`, `FailoverGroup`, and the primary-DC `Lease`s in `dc-failover`. The hub is registered as the `Arbiter` cluster and runs no Vault pods.
- **CattleSet in `ActivePassive` mode:** Instead of a `StatefulSet`, KubeVault renders a `CattleSet` (`distributed: true`, `topology.mode: ActivePassive`, `standbyReplicas: spec.replicas`, `memberReport: Owner`). Every Member cluster runs `spec.replicas` unsealed pods, while CattleSet's gate agent labels pods `apps.k8s.appscode.com/serving: "true"` only in the serving data center so its local `vault` Service routes only there.
- **Unsealer DC-DR guard:** `dr-controlplane` agents project the active-DC marker ConfigMap (`primary-dc-<group>`) into `dc-failover` on each Member cluster every 5 seconds. Every second, the unsealer sidecar on the active Vault node reads its local marker and calls `sys/step-down` (using a scoped `kubevault-dc-dr-guard` token) when:
  - another Member data center holds the Lease (with a 12–30 s damper window when `renewTime` freezes so a surviving node does not churn while the Lease is expiring), or
  - the marker is missing, unreadable, or older than 30 seconds (fail closed).
- **KubeSlice networking:** Every Vault pod registers a per-pod headless Service and `ServiceExport` named `<pod>-<dc>` and advertises `https://$(POD_NAME)-$(DC_NAME).<ns>.svc.slice.local` on ports `8200` (`VAULT_API_ADDR`) and `8201` (`VAULT_CLUSTER_ADDR`), so standbys in any data center can forward requests to the active node. KubeVault also ships a per-DC headless internal Service (`<vs>-internal-<dc>`) and exports the `vault` Service across the slice (`<vs>.<ns>.svc.slice.local:8200`).
- **Companion `ManifestWork`s:** For each Member cluster, the operator ships `config`, `site` (`<vs>-site`), `rbac`, `guard-token` (`<vs>-dc-dr-guard-token`), `services`, and—depending on the unsealer mode—either `unseal-keys` (`kubernetesSecret` mode, filtered to unseal keys only; the root token stays on the hub) or `k8s-auth` (cloud KMS modes).
- **Hub-managed Kubernetes auth:** Because Vault validates logins against the hub's Kubernetes API server, the operator configures `auth/kubernetes` with the hub's host, CA, and token-reviewer JWT (in cloud KMS modes, the active node's unsealer performs the initial bootstrap).

### Failover timeline on data center loss

```
t=0      Active data center dies; Vault HA lock (15 s TTL) and primary Lease (45 s) stop renewing.
t=12s    Marker renewTime age crosses 12 s; the damper applies.
t=15s    Vault HA lock expires; a surviving standby acquires the lock and keeps it under the damper.
t=30s    Marker is stale (>30 s); the guard fails closed and steps down active nodes until the Lease moves.
t≈45-47s Primary-DC Lease expires and a surviving dr-controlplane agent acquires it.
t≈50s    Markers name the new primary DC; a node in that DC keeps the lock and CattleSet admits its Services.
```

## Understanding hub and Member clusters

In an OCM setup, clusters play one of the following roles:

- **Hub cluster:** The central control plane where the KubeVault and KubeDB operators run and where `VaultServer`, `PlacementPolicy`, and `FailoverGroup` resources are defined. It delivers workloads to managed clusters through `ManifestWork`s.
- **Member cluster:** A managed cluster registered with the hub that runs the actual workloads (Vault and PostgreSQL pods). Each Member is a data center.
- **Arbiter cluster:** A managed cluster that holds only a failover vote and never runs Vault pods. In this guide the hub is the Arbiter.

When a managed cluster is joined to the hub with `clusteradm join`, OCM creates a namespace on the hub with the same name as the managed cluster (for example, `dc-a`). The hub uses that namespace to hold the `ManifestWork`s for that cluster.

## Prerequisites

Before you begin, ensure the following requirements are met:

- **Three Kubernetes clusters** (version 1.26 or higher) in three failure domains, with `kubectl` contexts named `hub`, `dc-a` and `dc-b`. Each node should have at least 4 vCPUs and 16 GB of RAM.
- **Synchronized clocks:** NTP must be enabled on all nodes of all clusters. The guard compares the marker's `renewTime` against the node clock, and a 30 s skew trips the fail-closed fence.
- **Cluster names:** Cluster names must be DNS-1123 labels, and `<vaultserver-name>-<deployment-hash>-<5chars>-<dc>` must stay within 63 characters, so keep the `VaultServer` and cluster names short.
- **Tools:** [`clusteradm`](https://open-cluster-management.io/docs/getting-started/installation/start-the-control-plane/), `kubectl`, and [Helm](https://helm.sh/docs/intro/install/) installed on your workstation.
- **Persistent storage:** A default `StorageClass` (for example, `local-path` or a cloud-provider class) in every cluster.
- **Licenses:** A free KubeDB license and a KubeVault license from the [AppsCode License Server](https://appscode.com/issue-license), tied to the `kube-system` namespace UID of the hub:

  ```bash
  $ kubectl get ns kube-system --context hub -o jsonpath='{.metadata.uid}{"\n"}'
  ```

In this guide:

| Cluster | Role | OCM cluster name |
|---|---|---|
| Hub | OCM hub, operators, coordination plane, `Arbiter` | `hub` |
| Data center A | `Member`, runs Vault and PostgreSQL pods | `dc-a` |
| Data center B | `Member`, runs Vault and PostgreSQL pods | `dc-b` |

The KubeSlice project is `demo-dc-dr` (namespace `kubeslice-demo-dc-dr`), the slice is `demo-slice`, and all Vault and PostgreSQL resources live in the namespace `demo`.

> **Note:** Do **not** register the hub as a `Member` in the `PlacementPolicy`. Vault pods run only in Member clusters so `ManifestWork` delivery does not overwrite source Secrets on the hub.

## Step 1: Set up Open Cluster Management (OCM)

### 1. Initialize the OCM hub

On the `hub` cluster, initialize the OCM hub:

```bash
$ kubectl config use-context hub
$ clusteradm init --wait --feature-gates=ManifestWorkReplicaSet=true
```

Check that all components are running:

```bash
$ kubectl get pods -n open-cluster-management-hub
NAME                                                        READY   STATUS    RESTARTS   AGE
cluster-manager-addon-manager-controller-5f99f56896-qpzj8   1/1     Running   0          7m2s
cluster-manager-placement-controller-597d5ff644-wqjq2       1/1     Running   0          7m2s
cluster-manager-registration-controller-6d79d7dcc6-b8h9p    1/1     Running   0          7m2s
cluster-manager-registration-webhook-5d88cf97c7-2sq5m       1/1     Running   0          7m2s
cluster-manager-work-controller-7468bf4dc-5qn6q             1/1     Running   0          7m2s
cluster-manager-work-webhook-c5875947-d272b                 1/1     Running   0          7m2s
```

All pods should be `Running` with `1/1` readiness and no restarts.

### 2. Register the Member clusters

Get the join token from the hub:

```bash
$ clusteradm get token
token=<Your_Clusteradm_Join_Token>
please log on spoke and run:
clusteradm join --hub-token <Your_Clusteradm_Join_Token> --hub-apiserver https://<hub-apiserver-ip>:6443 --cluster-name <cluster_name>
```

On each of `dc-a` and `dc-b`, join the cluster to the hub. Include the `RawFeedbackJsonString` feature gate so the hub can read resource status back from the Member clusters:

```bash
$ kubectl config use-context dc-a
$ clusteradm join --hub-token <Your_Clusteradm_Join_Token> --hub-apiserver https://<hub-apiserver-ip>:6443 --cluster-name dc-a --feature-gates=RawFeedbackJsonString=true

$ kubectl config use-context dc-b
$ clusteradm join --hub-token <Your_Clusteradm_Join_Token> --hub-apiserver https://<hub-apiserver-ip>:6443 --cluster-name dc-b --feature-gates=RawFeedbackJsonString=true
```

Register the hub itself as a managed cluster named `hub` too. This is what lets the KubeSlice worker and the `dr-controlplane` agent run on the hub:

```bash
$ kubectl config use-context hub
$ clusteradm join --hub-token <Your_Clusteradm_Join_Token> --hub-apiserver https://<hub-apiserver-ip>:6443 --cluster-name hub --feature-gates=RawFeedbackJsonString=true
```

### 3. Accept the clusters

On the hub, accept all three clusters:

```bash
$ kubectl config use-context hub
$ clusteradm accept --clusters dc-a,dc-b,hub
Starting approve csrs for the cluster dc-a
CSR dc-a-2p2pb approved
set hubAcceptsClient to true for managed cluster dc-a
Your managed cluster dc-a has joined the Hub successfully.
...
```

> **Note:** It may take a few attempts (for example, retry every 10 seconds) if a cluster is not immediately available.

### 4. Verify

```bash
# Hub: lists all registered clusters
$ kubectl get managedclusters
NAME   HUB ACCEPTED   MANAGED CLUSTER URLS            JOINED   AVAILABLE   AGE
dc-a   true           https://<dc-a-apiserver>:6443   True     True        2m
dc-b   true           https://<dc-b-apiserver>:6443   True     True        2m
hub    true           https://<hub-apiserver>:6443    True     True        1m

# Hub: one namespace per managed cluster
$ kubectl get ns | grep -E 'dc-a|dc-b|hub'

# Every managed cluster: shows this cluster's registered name
$ kubectl get klusterlet klusterlet -o jsonpath='{.spec.clusterName}{"\n"}'
```

## Step 2: Configure the OCM WorkConfiguration

Run this on **every** managed cluster (`hub`, `dc-a` and `dc-b`). It enables the `RawFeedbackJsonString` feature gate that KubeVault and KubeDB need to read pod and Service status across clusters, and raises the API rate limits so the klusterlet agent is not throttled during initial cluster formation.

> **Note:** Even if you passed `--feature-gates=RawFeedbackJsonString=true` during `clusteradm join`, the rate limit fields are not set by that flag. Run this patch on all managed clusters regardless.

```bash
$ kubectl patch klusterlet klusterlet --type=merge -p '{
  "spec": {
    "workConfiguration": {
      "featureGates": [{"feature": "RawFeedbackJsonString", "mode": "Enable"}],
      "hubKubeAPIBurst": 100,
      "hubKubeAPIQPS": 50,
      "kubeAPIBurst": 100,
      "kubeAPIQPS": 50
    }
  }
}'
```

Run it once per cluster by switching context (`--context hub`, `--context dc-a`, `--context dc-b`), then verify:

```bash
$ kubectl get klusterlet klusterlet -o yaml --context dc-a
apiVersion: operator.open-cluster-management.io/v1
kind: Klusterlet
metadata:
  name: klusterlet
spec:
  clusterName: dc-a
  workConfiguration:
    featureGates:
    - feature: RawFeedbackJsonString
      mode: Enable
    hubKubeAPIBurst: 100
    hubKubeAPIQPS: 50
    kubeAPIBurst: 100
    kubeAPIQPS: 50
```

> **Why this matters:** The operators use OCM's `ManifestWork` feedback to watch the status of workloads on remote clusters. Without `RawFeedbackJsonString`, the hub never receives pod status updates and the distributed `VaultServer` and PostgreSQL stay non-`Ready` indefinitely.

## Step 3: Configure KubeSlice for network connectivity

KubeSlice enables pod-to-pod communication across clusters. You install the KubeSlice **controller** on the hub and the KubeSlice **worker** on `hub`, `dc-a` and `dc-b`. The hub joins the slice too, so the KubeVault operator can reach `*.svc.slice.local` addresses.

### 1. Install the KubeSlice controller

On the hub, get the API server address:

```bash
$ kubectl cluster-info --context hub | grep 'Kubernetes control plane'
```

Create a `controller.yaml` file, using that address as `endpoint`:

```yaml
kubeslice:
  controller:
    loglevel: info
    rbacResourcePrefix: kubeslice-rbac
    projectnsPrefix: kubeslice
    endpoint: https://<hub-apiserver-ip>:6443
```

```bash
$ helm upgrade -i kubeslice-controller oci://ghcr.io/appscode-charts/kubeslice-controller \
    --version v2026.1.15 \
    -f controller.yaml \
    --namespace kubeslice-controller \
    --create-namespace \
    --set ocm.enabled=true \
    --kube-context hub \
    --wait --burst-limit=10000 --debug

$ kubectl get pods -n kubeslice-controller --context hub
NAME                                            READY   STATUS    RESTARTS   AGE
kubeslice-controller-manager-7fd756fff6-5kddd   2/2     Running   0          98s
```

### 2. Create a KubeSlice project

```yaml
apiVersion: controller.kubeslice.io/v1alpha1
kind: Project
metadata:
  name: demo-dc-dr
  namespace: kubeslice-controller
spec:
  serviceAccount:
    readWrite:
      - admin
```

```bash
$ kubectl apply -f project.yaml --context hub
project.controller.kubeslice.io/demo-dc-dr created

$ kubectl get sa -n kubeslice-demo-dc-dr --context hub
NAME                      SECRETS   AGE
default                   0         69s
kubeslice-rbac-rw-admin   1         68s
```

### 3. Label the gateway nodes

Label one node in each cluster where the KubeSlice worker's gateway will run:

```bash
$ kubectl get nodes --context hub
$ kubectl label node <hub-node-name> kubeslice.io/node-type=gateway --context hub

$ kubectl get nodes --context dc-a
$ kubectl label node <dc-a-node-name> kubeslice.io/node-type=gateway --context dc-a

$ kubectl get nodes --context dc-b
$ kubectl label node <dc-b-node-name> kubeslice.io/node-type=gateway --context dc-b
```

### 4. Register the clusters with KubeSlice

On the gateway node of **each** cluster, find the primary network interface:

```bash
$ ip route get 8.8.8.8 | awk '{ print $5 }'
enp1s0
```

> **Important:** The `networkInterface` value must match the primary network interface of that cluster's gateway node. Interface names can differ per cluster, so run the command on each node and do not assume they are the same. A wrong value makes the WireGuard gateway fail silently, and cross-cluster traffic never connects.

Create a `registration.yaml` file. The `Cluster` name must exactly match the OCM cluster name, and the `ManagedClusterAddOn` must be created in the namespace of the same name so OCM installs the KubeSlice worker automatically:

```yaml
apiVersion: controller.kubeslice.io/v1alpha1
kind: Cluster
metadata:
  name: hub
  namespace: kubeslice-demo-dc-dr
spec:
  networkInterface: <hub-interface>   # output of the ip route command
  clusterProperty: {}
---
apiVersion: controller.kubeslice.io/v1alpha1
kind: Cluster
metadata:
  name: dc-a
  namespace: kubeslice-demo-dc-dr
spec:
  networkInterface: <dc-a-interface>
  clusterProperty: {}
---
apiVersion: controller.kubeslice.io/v1alpha1
kind: Cluster
metadata:
  name: dc-b
  namespace: kubeslice-demo-dc-dr
spec:
  networkInterface: <dc-b-interface>
  clusterProperty: {}
---
apiVersion: addon.open-cluster-management.io/v1alpha1
kind: ManagedClusterAddOn
metadata:
  name: kubeslice
  namespace: hub
spec:
  installNamespace: kubeslice-system
  configs:
    - name: hub
      namespace: kubeslice-demo-dc-dr
      group: controller.kubeslice.io
      resource: clusters
---
apiVersion: addon.open-cluster-management.io/v1alpha1
kind: ManagedClusterAddOn
metadata:
  name: kubeslice
  namespace: dc-a
spec:
  installNamespace: kubeslice-system
  configs:
    - name: dc-a
      namespace: kubeslice-demo-dc-dr
      group: controller.kubeslice.io
      resource: clusters
---
apiVersion: addon.open-cluster-management.io/v1alpha1
kind: ManagedClusterAddOn
metadata:
  name: kubeslice
  namespace: dc-b
spec:
  installNamespace: kubeslice-system
  configs:
    - name: dc-b
      namespace: kubeslice-demo-dc-dr
      group: controller.kubeslice.io
      resource: clusters
```

Apply it on the hub and wait for OCM to deploy the worker on every cluster:

```bash
$ kubectl apply -f registration.yaml --context hub

$ kubectl get managedclusteraddon -A --context hub
NAMESPACE   NAME        AVAILABLE   DEGRADED   PROGRESSING
dc-a        kubeslice   Unknown                True
dc-b        kubeslice   Unknown                True
hub         kubeslice   Unknown                True
```

`PROGRESSING: True` means OCM is still deploying. Wait until `kubeslice-operator` is `2/2 Running` on every cluster:

```bash
# Run against each cluster
$ kubectl get pods -n kubeslice-system --context dc-a --watch
NAME                                 READY   STATUS      RESTARTS   AGE
forwarder-kernel-bw5l4               1/1     Running     0          4m43s
kubeslice-dns-6bd9749f4d-pvh7g       1/1     Running     0          4m43s
kubeslice-install-crds-szhvc         0/1     Completed   0          4m56s
kubeslice-netop-g4dfn                1/1     Running     0          4m43s
kubeslice-operator-949b7d6f7-9wj7h   2/2     Running     0          4m43s
nsc-grpc-server-sbjj7                1/1     Running     0          4m43s
nsm-install-crds-5z4j9               0/1     Completed   0          4m53s
nsmgr-zzwgh                          2/2     Running     0          4m43s
registry-k8s-979455d6d-q2j8x         1/1     Running     0          4m43s
```

### 5. Onboard the application namespaces

Create a `SliceConfig` that puts all three clusters on one slice and onboards `demo` (Vault and PostgreSQL), `kubevault` (the KubeVault operator, hub only), and `kubedb` (the KubeDB operator, hub only):

```yaml
apiVersion: controller.kubeslice.io/v1alpha1
kind: SliceConfig
metadata:
  name: demo-slice
  namespace: kubeslice-demo-dc-dr
spec:
  sliceSubnet: 10.1.0.0/16
  maxClusters: 16
  sliceType: Application
  sliceGatewayProvider:
    sliceGatewayType: Wireguard
    sliceCaType: Local
  sliceIpamType: Local
  rotationInterval: 60
  vpnConfig:
    cipher: AES-128-CBC
  clusters:
    - hub
    - dc-a
    - dc-b
  qosProfileDetails:
    queueType: HTB
    priority: 1
    tcType: BANDWIDTH_CONTROL
    bandwidthCeilingKbps: 5120
    bandwidthGuaranteedKbps: 2560
    dscpClass: AF11
  namespaceIsolationProfile:
    applicationNamespaces:
      - namespace: demo
        clusters:
          - '*'
      - namespace: kubevault
        clusters:
          - hub
      - namespace: kubedb
        clusters:
          - hub
    isolationEnabled: false
    allowedNamespaces:
      - namespace: kube-system
        clusters:
          - '*'
```

```bash
$ kubectl apply -f sliceconfig.yaml --context hub
sliceconfig.controller.kubeslice.io/demo-slice created
```

A `vl3-slice-router` pod appears in `kubeslice-system` on each cluster once the slice VPN tunnel is being established.

### 6. Configure DNS for KubeSlice

You must forward `*.slice.local` lookups to the KubeSlice DNS service on **every** cluster in the slice. This guide uses CoreDNS; if your cluster uses a different DNS server, apply an equivalent forwarding rule.

> **Important:** Complete this on all three clusters before moving on. Vault and PostgreSQL pods use `.slice.local` names to find each other across clusters, and replication or HA will not form if DNS is not configured before the pods start.

Get the KubeSlice DNS service IP on each cluster:

```bash
$ kubectl get svc -n kubeslice-system -owide -l 'app=kubeslice-dns' --context dc-a
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE   SELECTOR
kubeslice-dns   ClusterIP   10.43.172.191   <none>        53/UDP,53/TCP   8d    app=kubeslice-dns
```

Edit the CoreDNS ConfigMap and add the following block at the top of the `Corefile`, using that cluster's own IP:

```bash
$ kubectl edit cm coredns -n kube-system --context dc-a
```

```
slice.local:53 {
    errors
    cache 30
    forward . 10.43.172.191
}
```

Restart CoreDNS to apply the change, and repeat for `hub` and `dc-b`:

```bash
$ kubectl rollout restart deploy/coredns -n kube-system --context dc-a
```

## Step 4: Install dr-controlplane

`dr-controlplane` is the failover authority. It is shared by every DC-DR workload, PostgreSQL and Vault alike. It consists of:

- an etcd quorum that decides which data center is primary,
- an OCM control plane that serves the `Lease` API on that etcd,
- one **agent** per data center that renews the data center's health Lease, contends for the primary-DC `Lease` (Member clusters only), and projects the active-DC marker, and
- a **topology controller** that reads `PlacementPolicy`s on the hub and creates a primary-DC `Lease` per failover group.

Create the namespaces the operators will use, so `dr-controlplane` can mirror its coordination kubeconfig into them:

```bash
$ kubectl create ns kubedb --context hub
$ kubectl create ns kubevault --context hub
```

Install the `dr-controlplane` chart from the [kubeops installer](https://github.com/kubeops/installer) on the hub:

```bash
$ helm upgrade -i dr-controlplane oci://ghcr.io/appscode-charts/dr-controlplane \
    --version v0.1.0 \
    --namespace dc-failover --create-namespace \
    --set controlplane.image=<ocm-multicluster-controlplane-image> \
    --set controlplane.externalHostname=<hub-address-reachable-from-all-dcs> \
    --set 'addon.coordKubeconfigMirrorNamespaces={kubedb,kubevault}' \
    --kube-context hub \
    --wait --burst-limit=10000 --debug
```

With `addon.autoInstall` (enabled by default), OCM installs the agent on every managed cluster in the `global` cluster set, which covers `hub`, `dc-a` and `dc-b`, and copies the coordination kubeconfig into each of them as the Secret `coord-kubeconfig`.

> **Note:** The default `etcd.deploy=true` runs a three-member etcd inside the hub cluster, which is meant for development and testing. In production, run one etcd member per data center so the quorum survives the loss of any one site (see the `etcd.member.*` and `etcd.externalEndpoints` values of the chart).

> **Warning:** Do not lower `agent.election.leaseDurationSeconds` below `30` (the default is `45`). The guard's fence closes 30 seconds after the last marker renewal, and the primary-DC `Lease` must not move before that.

Verify on the hub and on each managed cluster:

```bash
$ kubectl get pods -n dc-failover --context hub
$ kubectl get pods -n dc-failover --context dc-a
$ kubectl get pods -n dc-failover --context dc-b
$ kubectl get secret coord-kubeconfig -n kubevault --context hub
```

## Step 5: Install KubeDB (PetSet) on the hub

Vault stores its data in PostgreSQL, so you first need KubeDB. The KubeDB chart also installs `PetSet`, which provides the `PlacementPolicy` and `FailoverGroup` CRDs.

Install KubeDB on the **hub only**; the operator manages PostgreSQL pods on `dc-a` and `dc-b` through OCM. Obtain a free license for the hub's `kube-system` UID (see [Prerequisites](#prerequisites)), then run:

```bash
$ helm upgrade -i kubedb oci://ghcr.io/appscode-charts/kubedb \
    --version v2026.11.15 \
    --namespace kubedb --create-namespace \
    --set-file global.license=/path/to/kubedb-license.txt \
    --set petset.features.ocm.enabled=true \
    --set kubedb-provisioner.dcDR.enabled=true \
    --set kubedb-provisioner.dcDR.localDC=hub \
    --set kubedb-provisioner.dcDR.coordKubeconfigSecret=coord-kubeconfig \
    --kube-context hub \
    --wait --burst-limit=10000 --debug
```

| Value | Meaning |
|---|---|
| `petset.features.ocm.enabled` | Required for distributed deployments across OCM clusters. |
| `kubedb-provisioner.dcDR.enabled` | Turns on the DC-DR orchestrator. |
| `kubedb-provisioner.dcDR.localDC` | The OCM cluster name of the cluster the operator runs in. |
| `kubedb-provisioner.dcDR.coordKubeconfigSecret` | Secret in the operator namespace whose `kubeconfig` key reaches `dr-controlplane`. |

```bash
$ kubectl get pods -n kubedb --context hub
NAME                                           READY   STATUS    RESTARTS   AGE
kubedb-kubedb-autoscaler-0                     2/2     Running   0          2m
kubedb-kubedb-ops-manager-0                    2/2     Running   0          2m
kubedb-kubedb-provisioner-0                    2/2     Running   0          2m
kubedb-kubedb-webhook-server-df667cd85-tjdp9   2/2     Running   0          2m
kubedb-petset-cf9f5b6f4-d9558                  2/2     Running   0          2m
kubedb-sidekick-5dbf7bcf64-4b8cw               2/2     Running   0          2m
```

## Step 6: Install CattleSet

A distributed `VaultServer` is rendered as a `CattleSet`. CattleSet has two parts:

- the **hub controller**, installed once on the hub from the `cattleset` chart, and
- the **gate agent**, installed on **every Member cluster** (`dc-a` and `dc-b`), which labels pods as serving only in the active data center.

Install the hub controller:

```bash
$ helm upgrade -i cattleset oci://ghcr.io/appscode-charts/cattleset \
    --version v2026.7.8 \
    --namespace cattleset-system --create-namespace \
    --set features.ocm.enabled=true \
    --kube-context hub \
    --wait --burst-limit=10000 --debug
```

Install the gate agent on each Member cluster from the [reference manifest](https://github.com/kubeops/cattleset/blob/master/deploy/gate-agent.yaml). Set `--dc-name` to that cluster's OCM name and pin the image to a release tag:

```bash
$ curl -fsSL https://raw.githubusercontent.com/kubeops/cattleset/master/deploy/gate-agent.yaml \
    | sed 's/REPLACE-WITH-THIS-SPOKES-MANAGED-CLUSTER-NAME/dc-a/' \
    | kubectl apply --context dc-a -f -

$ curl -fsSL https://raw.githubusercontent.com/kubeops/cattleset/master/deploy/gate-agent.yaml \
    | sed 's/REPLACE-WITH-THIS-SPOKES-MANAGED-CLUSTER-NAME/dc-b/' \
    | kubectl apply --context dc-b -f -
```

Verify:

```bash
$ kubectl get pods -n cattleset-system --context hub
$ kubectl get pods -n cattleset-system --context dc-a
$ kubectl get pods -n cattleset-system --context dc-b
```

## Step 7: Install cert-manager and KubeVault

Install [cert-manager](https://cert-manager.io/docs/installation/) on the hub. TLS is recommended for cross-cluster traffic and is required if you later add spoke relays:

```bash
$ helm repo add jetstack https://charts.jetstack.io --force-update
$ helm upgrade -i cert-manager jetstack/cert-manager \
    --namespace cert-manager --create-namespace \
    --set crds.enabled=true \
    --kube-context hub \
    --wait
```

Install KubeVault on the hub with the DC-DR settings:

```bash
$ helm install kubevault oci://ghcr.io/appscode-charts/kubevault \
    --version {{< param "info.version" >}} \
    --namespace kubevault --create-namespace \
    --set-file global.license=/path/to/kubevault-license.txt \
    --set kubevault-operator.dcDR.coordKubeconfigSecret=coord-kubeconfig \
    --set kubevault-operator.kubernetesAuth.host=https://<hub-apiserver-ip>:6443 \
    --kube-context hub \
    --wait --burst-limit=10000 --debug
```

| Value | Meaning |
|---|---|
| `kubevault-operator.dcDR.markerNamespace` | Namespace of the primary-DC `Lease`s and marker ConfigMaps (`--dc-dr-marker-namespace`). Defaults to `dc-failover`, so you do not need to set it here. |
| `kubevault-operator.dcDR.coordKubeconfigSecret` | Secret containing a `kubeconfig` key for the `dr-controlplane` API server (`--dc-dr-coord-kubeconfig`). Leave it empty only when the hub itself holds the Leases. |
| `kubevault-operator.kubernetesAuth.host` | Hub Kubernetes API address reachable from pods in all Member clusters (`--kubernetes-auth-host`). Defaults to `kube-public/cluster-info`. |

Verify the operator and that a `VaultServerVersion` whose unsealer image supports distributed mode (`--slice-name`, `--dc-dr-guard-token-file`), such as `openbao-2.7.1`, is available:

```bash
$ kubectl get pods -n kubevault --context hub
$ kubectl get vaultserverversions --context hub
```

> **Note:** OpenBao 2.7+ is also required if you combine DC-DR with spoke relays.

## Step 8: Prepare the PostgreSQL backend

A distributed `VaultServer` **requires** the PostgreSQL storage backend with `haEnabled: "true"`. Other backends (Raft, File, Inmem, MySQL, Consul, etc.) are rejected by the validating webhook. The database must be reachable at the same address from every Member data center, so you deploy a distributed KubeDB PostgreSQL that spans `dc-a` and `dc-b`.

Create the namespace on the hub (`demo` was onboarded to the slice on every cluster in Step 3):

```bash
$ kubectl create ns demo --context hub
namespace/demo created
```

### 1. Create a FailoverGroup and PlacementPolicy for PostgreSQL

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: FailoverGroup
metadata:
  name: pg-dr
spec: {}
---
apiVersion: apps.k8s.appscode.com/v1
kind: PlacementPolicy
metadata:
  name: pg-dc-dr
spec:
  clusterSpreadConstraint:
    slice:
      projectNamespace: kubeslice-demo-dc-dr
      sliceName: demo-slice
    failoverPolicy:
      mode: TwoDC
      failoverGroupRef:
        name: pg-dr
    distributionRules:
      - clusterName: dc-a
        role: Member
        replicaIndices: [0, 1, 2]
      - clusterName: dc-b
        role: Member
        replicaIndices: [3, 4, 5]
      - clusterName: hub
        role: Arbiter
        replicaIndices: []
```

```bash
$ kubectl apply -f pg-placement.yaml --context hub
failovergroup.apps.k8s.appscode.com/pg-dr created
placementpolicy.apps.k8s.appscode.com/pg-dc-dr created
```

### 2. Create the distributed PostgreSQL

```yaml
apiVersion: kubedb.com/v1
kind: Postgres
metadata:
  name: vault-db
  namespace: demo
spec:
  version: "18.3"
  distributed: true
  replicas: 6
  storageType: Durable
  storage:
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 2Gi
  podTemplate:
    spec:
      podPlacementPolicy:
        name: pg-dc-dr
  deletionPolicy: WipeOut
```

```bash
$ kubectl apply -f postgres.yaml --context hub
postgres.kubedb.com/vault-db created

$ kubectl get postgres -n demo vault-db --context hub -w
NAME       VERSION   STATUS         AGE
vault-db   18.3      Provisioning   30s
vault-db   18.3      Ready          3m12s
```

### 3. Export the PostgreSQL Service on the slice

Export the primary's Service on `dc-a` and `dc-b` so it resolves as `vault-db.demo.svc.slice.local` from every cluster:

```yaml
apiVersion: networking.kubeslice.io/v1beta1
kind: ServiceExport
metadata:
  name: vault-db
  namespace: demo
spec:
  slice: demo-slice
  selector:
    matchLabels:
      app.kubernetes.io/instance: vault-db
      app.kubernetes.io/name: postgreses.kubedb.com
      kubedb.com/role: primary
  ingressEnabled: false
  ports:
    - name: db
      containerPort: 5432
      protocol: TCP
```

```bash
$ kubectl apply -f vault-db-export.yaml --context dc-a
$ kubectl apply -f vault-db-export.yaml --context dc-b
```

> **Note:** If you reference the KubeDB-managed PostgreSQL `AppBinding` via `spec.backend.postgresql.databaseRef` instead of `address`, the operator derives `<svc>.<ns>.svc.slice.local:<port>` (with `connect_timeout=10`), so the PostgreSQL Service must be exported on the slice under its own name.

### 4. Create the Vault schema

Find the primary pod (it runs in whichever Member data center holds the active role), then connect to it:

```bash
$ kubectl get pods -n demo -l kubedb.com/role=primary --context dc-a
$ kubectl get pods -n demo -l kubedb.com/role=primary --context dc-b

$ kubectl exec -it -n demo <primary-pod> -c postgres --context <dc-with-primary> -- psql -U postgres
```

Create the `vault` database, the `vault_kv_store` table (with `parent_path_idx`), and the `vault_ha_locks` table:

```sql
CREATE DATABASE vault;
\c vault;

CREATE TABLE vault_kv_store (
  parent_path TEXT COLLATE "C" NOT NULL,
  path        TEXT COLLATE "C",
  key         TEXT COLLATE "C",
  value       BYTEA,
  CONSTRAINT pkey PRIMARY KEY (path, key)
);

CREATE INDEX parent_path_idx ON vault_kv_store (parent_path);

CREATE TABLE vault_ha_locks (
  ha_key      TEXT COLLATE "C" NOT NULL,
  ha_identity TEXT COLLATE "C" NOT NULL,
  ha_value    TEXT COLLATE "C",
  valid_until TIMESTAMP WITH TIME ZONE NOT NULL,
  CONSTRAINT ha_key PRIMARY KEY (ha_key)
);
```

### 5. Create the connection Secret

On the **hub**, create a Secret in namespace `demo` that points at an address reachable from every Member data center (here, over KubeSlice). The password comes from the `vault-db-auth` Secret that KubeDB created:

```bash
$ PGPASS=$(kubectl get secret vault-db-auth -n demo --context hub -o jsonpath='{.data.password}' | base64 -d)
$ kubectl create secret generic vault-db-cred -n demo --context hub \
    --from-literal=connection_url="postgres://postgres:${PGPASS}@vault-db.demo.svc.slice.local:5432/vault?sslmode=disable"
secret/vault-db-cred created
```

## Step 9: Create a FailoverGroup and PlacementPolicy for Vault

A distributed `VaultServer` must use `failoverPolicy.failoverGroupRef` (CattleSet rejects the global `primary-dc` Lease for `ActivePassive` workloads). The Vault `FailoverGroup` depends on the PostgreSQL group, so Vault fails over only after PostgreSQL has moved, and Vault is admitted in a data center only when PostgreSQL is active and writable there.

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: FailoverGroup
metadata:
  name: vault-dr
spec:
  dependsOn:
    - pg-dr
---
apiVersion: apps.k8s.appscode.com/v1
kind: PlacementPolicy
metadata:
  name: dc-dr
spec:
  clusterSpreadConstraint:
    slice:
      projectNamespace: kubeslice-demo-dc-dr
      sliceName: demo-slice
    failoverPolicy:
      mode: TwoDC
      failoverGroupRef:
        name: vault-dr
    distributionRules:
      - clusterName: dc-a
        role: Member
        replicaIndices: [0, 1, 2]
      - clusterName: dc-b
        role: Member
        replicaIndices: [3, 4, 5]
      - clusterName: hub
        role: Arbiter
        replicaIndices: []
```

For a `ThreeDC` topology, set `failoverPolicy.mode: ThreeDC` and list three `Member` clusters (each with non-empty `replicaIndices`) with no `Arbiter`.

```bash
$ kubectl apply -f vault-placement.yaml --context hub
failovergroup.apps.k8s.appscode.com/vault-dr created
placementpolicy.apps.k8s.appscode.com/dc-dr created
```

## Step 10: Deploy the distributed VaultServer

Create a self-signed `Issuer` (or use your own CA `Issuer`) on the hub in namespace `demo`:

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: vault-issuer
  namespace: demo
spec:
  selfSigned: {}
```

Create the `VaultServer` with `spec.distributed: true` and `spec.podTemplate.spec.podPlacementPolicy` referencing `dc-dr`:

```yaml
apiVersion: kubevault.com/v1alpha2
kind: VaultServer
metadata:
  name: vault
  namespace: demo
spec:
  version: "openbao-2.7.1"
  replicas: 3
  distributed: true
  distributedConfig:
    rolloutOrder: StandbyFirst
  podTemplate:
    spec:
      podPlacementPolicy:
        name: dc-dr
  tls:
    issuerRef:
      apiGroup: "cert-manager.io"
      kind: Issuer
      name: vault-issuer
  backend:
    postgresql:
      credentialSecretRef:
        name: vault-db-cred
      table: vault_kv_store
      haEnabled: "true"
      haTable: vault_ha_locks
  unsealer:
    secretShares: 5
    secretThreshold: 3
    mode:
      kubernetesSecret:
        secretName: vault-keys
  terminationPolicy: Delete
```

> **Unsealer mode & secret exposure:** In `kubernetesSecret` mode, the operator initializes Vault from the hub, keeps `<prefix>-root-token` on the hub, and ships `<prefix>-unseal-key-*` to every Member cluster inside `ManifestWork` specs. For deployments that cannot allow unseal keys in `ManifestWork` specs on the hub, use a cloud KMS unsealer mode (`googleKmsGcs`, `awsKmsSsm`, or `azureKeyVault`) with workload identity on each Member cluster instead; the unsealer then coordinates `sys/init` with the `<vs>-dc-dr-init` Lease in the active DC and bootstraps Kubernetes auth from the active node.

Apply the `Issuer` and `VaultServer` on the hub:

```bash
$ kubectl apply -f issuer.yaml -f vaultserver.yaml --context hub
issuer.cert-manager.io/vault-issuer created
vaultserver.kubevault.com/vault created
```

## Step 11: Verify the deployment

Watch the `VaultServer` on the hub until `STATUS` reaches `Ready`:

```bash
$ kubectl get vaultserver -n demo -w --context hub
NAME    REPLICAS   VERSION         STATUS         AGE
vault   3          openbao-2.7.1   Initializing   12s
vault   3          openbao-2.7.1   Ready          1m18s
```

Inspect `status.vaultStatus` (nodes are reported as `<pod>-<dc>`):

```bash
$ kubectl get vaultserver vault -n demo --context hub -o jsonpath='{.status.vaultStatus}' | jq
{
  "active": "vault-6f9c8d7b4-xk2pq-dc-a",
  "standby": [
    "vault-6f9c8d7b4-7m4nz-dc-a",
    "vault-6f9c8d7b4-9p3wl-dc-a",
    "vault-6f9c8d7b4-4r8tv-dc-b",
    "vault-6f9c8d7b4-8n5qx-dc-b",
    "vault-6f9c8d7b4-c2jkm-dc-b"
  ],
  "unsealed": [
    "vault-6f9c8d7b4-4r8tv-dc-b",
    "vault-6f9c8d7b4-7m4nz-dc-a",
    "vault-6f9c8d7b4-8n5qx-dc-b",
    "vault-6f9c8d7b4-9p3wl-dc-a",
    "vault-6f9c8d7b4-c2jkm-dc-b",
    "vault-6f9c8d7b4-xk2pq-dc-a"
  ]
}
```

Check the `CattleSet` and `FailoverGroup` on the hub:

```bash
$ kubectl get cattleset -n demo --context hub
$ kubectl get failovergroup vault-dr --context hub
```

Check the delivered `ManifestWork`s in each Member cluster namespace on the hub:

```bash
$ kubectl get manifestwork -n dc-a --context hub
$ kubectl get manifestwork -n dc-b --context hub
```

Each Member cluster receives `ManifestWork`s for `config`, `site`, `rbac`, `guard-token`, `services`, and `unseal-keys` (or `k8s-auth` in cloud KMS modes, plus `relay` when `spec.relayPlacementRef` is set).

On each Member cluster, verify the Vault pods are running and unsealed (`2/2 Ready`), and that the `apps.k8s.appscode.com/serving` label is `"true"` only in the data center that holds the primary-DC Lease:

```bash
$ kubectl get pods -n demo -L apps.k8s.appscode.com/serving --context dc-a
$ kubectl get pods -n demo -L apps.k8s.appscode.com/serving --context dc-b
```

Verify the hub `AppBinding` URL points at the slice-exported `vault` Service and check that all DR conditions are `True`:

```bash
$ kubectl get appbinding vault -n demo --context hub -o jsonpath='{.spec.clientConfig.url}{"\n"}'
https://vault.demo.svc.slice.local:8200

$ kubectl get vaultserver vault -n demo --context hub -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
```

## Planned switchover and failover

### Planned switchover

To move the active data center cleanly to another Member cluster (for example, `dc-b`), annotate the `VaultServer` on the hub:

```bash
$ kubectl annotate vaultserver vault -n demo dr.kubedb.com/switchover-to=dc-b --context hub
```

The operator checks that `dc-b` is a Member DC, its `dr-controlplane` health Lease (`dc-health-dc-b`) is fresh, and an unsealed Vault pod answers in `dc-b`. Once ready, it sets `handoff-to` on `primary-dc-vault-dr`; `dr-controlplane` hands the Lease to `dc-b`, the guard steps down the old leader in `dc-a`, and Vault converges on `dc-b`. When complete, the operator clears the switchover annotations and emits a `SwitchoverCompleted` event.

To abort an in-progress switchover before it completes:

```bash
$ kubectl annotate vaultserver vault -n demo dr.kubedb.com/switchover-abort=true --context hub
```

### Unplanned data center loss

If the active data center (`dc-a`) fails:

1. `dr-controlplane` stops seeing `dc-a`'s Lease renewals; after the Lease duration (~45 s), `dc-b`'s agent takes `primary-dc-vault-dr`.
2. Any pod in `dc-b` that wins the Vault HA lock after the 15 s PostgreSQL lock TTL keeps it once the markers name `dc-b` (and if `dc-a` is only partitioned from the hub, its guard steps down its active node after 30 s).
3. `CattleSet` admits `dc-b`'s `vault` Service (and `<vs>-relay` Service if configured).
4. When `dc-a` returns, its pods unseal as standbys and their guards prevent them from holding the active lock while `dc-b` holds the Lease.

## Optional: Spoke relays with distributed VaultServer

You can combine `spec.distributed: true` with `spec.relayPlacementRef` (see [Deploy Vault in a Hub-Spoke Model](/docs/guides/hub-spoke/deploy-hub-spoke.md)) so spoke clusters connect to whichever data center is currently serving:

```yaml
spec:
  serviceTemplates:
    - alias: vault
      spec:
        type: LoadBalancer # do not set a per-DC loadBalancerIP
  relayPlacementRef:
    name: db-spokes
  relayTemplate:
    namespace: vault-relays # must differ from the VaultServer's namespace
    bootstrapTokenTTL: 24h
```

In this mode, the operator ships `<vs>-relay` (ports `8200` and `50053`, selecting only pods labeled `apps.k8s.appscode.com/serving: "true"`) to every Member cluster, reads each DC's LoadBalancer address via `ManifestWork` feedback, includes every DC's relay address in the server and relay hub TLS SANs, and repoints the spoke relays when `CattleSet.status.servingDCs` flips on failover.

> **Requirements:** `spec.tls` must be enabled, `spec.relayTemplate.namespace` must be set and differ from the `VaultServer`'s namespace, the `kubevault.com/server-address` annotation must not be set, and OpenBao 2.7+ (such as `openbao-2.7.1`) is recommended so standbys in the serving DC handle relay traffic seamlessly.

## Day-2 operations and limitations

- **Per-site overrides (`sitePatches`) and rollout sequencing (`rolloutOrder`):** Use `spec.distributedConfig.rolloutOrder` (`StandbyFirst` [default], `OneSiteAtATime`, or `Parallel`) to control how pod template updates roll across sites, and `spec.distributedConfig.sitePatches` to apply cluster-specific strategic merge patches (for example, node selectors or tolerations; patches cannot change `replicas`, `selector`, selector labels, or the admission gate label).
- **Immutability:** `spec.distributed` cannot be changed after creation; converting between distributed and non-distributed `VaultServer`s is not supported.
- **Rejected fields:** `spec.exposePrimary: true` and `spec.unsealer.overwriteExisting: true` are rejected when `spec.distributed` is `true`.
- **VaultOpsRequests:** `VaultOpsRequest`s (`Restart`, `ReconfigureTLS`) are not supported on distributed `VaultServer`s (they target StatefulSet pods by name). TLS certificate updates still roll the pods automatically via the certificate hash on the pod template.
- **Kubernetes auth & CSI driver:** Vault authenticates workloads against the hub's Kubernetes API server, so hub `ServiceAccount`s (including the Secrets Store CSI driver running on the hub with the `AppBinding` URL) can log in directly, whereas Member-cluster or spoke-local `ServiceAccount` tokens are not reviewed by the hub.
- **Database secret engines:** Configure database `SecretEngine`s through spoke relays (`spec.relayPlacementRef`) rather than directly on the distributed `VaultServer` when databases are local to individual clusters.

## Troubleshooting

| Condition / Symptom | Cause & What to check |
|---|---|
| `DRCoordinationReady=False` (`LeaseUnavailable`) | The operator cannot read `primary-dc-<group>` in `dc-failover` (or `--dc-dr-coord-kubeconfig`). Check `dr-controlplane` and hub RBAC. |
| `DRCoordinationReady=False` (`GuardTokenUnavailable` / `GuardTokenNotDelivered`) | The `<vs>-dc-dr-guard-token` Secret is missing/invalid or its `guard-token` `ManifestWork` has not been applied in one or more Member clusters. |
| `LeaderInActiveDC=False` (`LeaderOutsideActiveDC` / `NoActiveNode`) | Vault's active node is still converging after a Lease change, or guards are stepping down because markers in `dc-failover` are stale (check `dr-controlplane` agents and NTP clock sync). |
| `AllReplicasAreReady=False` | Not all `spec.replicas` pods in the serving DC (the primary-DC Lease holder) are Ready. Inspect `CattleSet.status.sites` and the pods in that Member cluster. |
| `UnsealKeysDistributed=False` | The `unseal-keys` `ManifestWork` is not yet `Applied` and `Available` in every Member cluster (`kubernetesSecret` mode). |
| `InitKeysConsistent=False` | Vault reports initialized, but the hub key Secret lacks `<prefix>-root-token`. Recover or restore the hub key Secret; KubeVault will not re-initialize Vault. |
| `KubernetesAuthConfigured=False` | Check the reason (`WaitingForBootstrap`, `ConfigUnavailable`, `RootTokenUnavailable`, `LoginFailed`, `ConfigureFailed`). Verify `kube-public/cluster-info` or `kubernetesAuth.host` is reachable from Member pods. |
| `RelayPlacementResolved=False` (`WaitingForServingDC` / `WaitingForLoadBalancer`) | `CattleSet.status.servingDCs` is empty or the `<vs>-relay` LoadBalancer Service in the Member DCs does not have an ingress IP/hostname yet. |
| Vault pods cannot reach PostgreSQL | Check that `*.slice.local` DNS forwarding is configured on every cluster (Step 3.6), the slice gateways are up (`kubeslice-system` pods), and the `vault-db` Service is exported from both Member clusters. |
| Cross-cluster traffic never connects | The `networkInterface` in a KubeSlice `Cluster` does not match the primary interface of that cluster's gateway node (Step 3.4). |

## Clean up

Delete the resources in reverse order. Deleting the `VaultServer` removes the `CattleSet` and all companion `ManifestWork`s via finalizers:

```bash
$ kubectl delete vaultserver vault -n demo --context hub
$ kubectl delete placementpolicy dc-dr --context hub
$ kubectl delete failovergroup vault-dr --context hub
$ kubectl delete postgres vault-db -n demo --context hub
$ kubectl delete placementpolicy pg-dc-dr --context hub
$ kubectl delete failovergroup pg-dr --context hub
$ kubectl delete serviceexport vault-db -n demo --context dc-a
$ kubectl delete serviceexport vault-db -n demo --context dc-b
$ kubectl delete ns demo --context hub
```

To remove the rest of the stack, uninstall the Helm releases (`kubevault`, `cattleset`, `kubedb`, `dr-controlplane`, `kubeslice-controller`) and the OCM components.

## Next steps

- [VaultServer CRD reference](/docs/concepts/vault-server-crds/vaultserver.md) — full `spec.distributed` and `spec.distributedConfig` field reference.
- [Deploy Vault in a Hub-Spoke Model](/docs/guides/hub-spoke/deploy-hub-spoke.md) — connect spoke clusters to your VaultServer via `VaultRelay`.
- [PostgreSQL Storage Backend](/docs/guides/storage-backends/postgresql.md) — details on configuring PostgreSQL storage for Vault.
