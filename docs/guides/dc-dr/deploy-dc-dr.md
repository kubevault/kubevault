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

This guide shows how to deploy a distributed `VaultServer` (`spec.distributed: true`) across multiple data centers (Kubernetes clusters) using [Open Cluster Management](https://open-cluster-management.io/) (OCM), `CattleSet`, `PlacementPolicy`, `FailoverGroup`, `dr-controlplane`, and [KubeSlice](https://kubeslice.io/).

When `spec.distributed` is `true`, KubeVault runs `spec.replicas` unsealed Vault (OpenBao) pods in every **Member** data center as one shared HA cluster backed by HA PostgreSQL storage. Standby pods are already running and unsealed in every site, and a guard in the unsealer sidecar keeps the active Vault node in the data center that holds the primary-DC `Lease`. If a data center is lost, Vault fails over automatically with no manual promotion and without depending on the hub to unseal standbys.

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

- **Stretched hub (or external coordination plane):** The OCM hub runs the KubeVault operator, the `CattleSet` controller, `dr-controlplane`'s topology/addon controllers, the `VaultServer`, `PlacementPolicy`, `FailoverGroup`, and the primary-DC `Lease`s in `dc-failover`. The hub itself is typically registered as the `Arbiter` cluster (running no Vault pods).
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

## Before you begin

Ensure the following are in place before deploying a distributed `VaultServer`:

1. **OCM hub and Member clusters:**
   - An OCM hub cluster with managed Member clusters joined (`clusteradm join`).
   - Do **not** include the hub (`local-cluster` or the operator's `--cluster-name`) as a `Member` in the `PlacementPolicy` — Vault pods run only in Member clusters so `ManifestWork` delivery does not overwrite source Secrets on the hub.
   - Member cluster names must be DNS-1123 labels, and `<vaultserver-name>-<deployment-hash>-<5chars>-<dc>` must stay within 63 characters (keep the `VaultServer` and cluster names short).
2. **Synchronized clocks:** NTP must be enabled on all nodes across the hub and Member clusters; the guard compares the marker's `renewTime` against the node clock (30 s skew trips the fail-closed fence).
3. **`dr-controlplane`:** Installed on the hub and with its agent running in **every** cluster named in the `PlacementPolicy` (including the `Arbiter`). Ensure the `dc-failover` namespace exists on every managed cluster.
4. **PetSet and CattleSet:** `PetSet` (providing `PlacementPolicy` and `FailoverGroup` CRDs) and `CattleSet` installed on the hub, with CattleSet's gate agent running on every Member cluster.
5. **KubeSlice:**
   - The hub is joined as a worker cluster on the slice, with the KubeVault operator's namespace onboarded so the operator can reach `*.svc.slice.local`.
   - The `VaultServer` namespace (for example, `demo`) is onboarded to the slice on every Member cluster.
6. **KubeVault operator & catalog:**
   - KubeVault installed on the hub with DC-DR settings as needed (using the `kubevault-operator.*` prefix when installing via the `kubevault` umbrella chart, or directly on the `kubevault-operator` chart):
     - `kubevault-operator.dcDR.markerNamespace` (`--dc-dr-marker-namespace`, default `dc-failover`)
     - `kubevault-operator.dcDR.coordKubeconfigSecret` (`--dc-dr-coord-kubeconfig`; Secret containing a `kubeconfig` key if `dr-controlplane` uses a separate coordination plane API server; leave empty when the stretched hub holds the Leases)
     - `kubevault-operator.kubernetesAuth.host` (`--kubernetes-auth-host`; optional hub Kubernetes API address reachable from pods in all Member clusters; defaults to `kube-public/cluster-info`)
   - A `VaultServerVersion` whose unsealer image supports distributed mode (`--slice-name`, `--dc-dr-guard-token-file`), such as `openbao-2.7.1` (OpenBao 2.7+ is also required if combining DC-DR with spoke relays).
7. **cert-manager** on the hub (TLS is recommended for cross-cluster traffic).
8. **Shared HA PostgreSQL backend:** A PostgreSQL instance reachable at the same URL from every Member data center (for example, a KubeDB DC-DR Postgres cluster whose Service is exported on the slice).

In this guide:

- The OCM hub is `hub` (acting as `Arbiter`).
- The two Member clusters are `dc-a` and `dc-b`.
- The KubeSlice project namespace is `kubeslice-demo` and the slice is `demo-slice`.
- All Vault resources live in namespace `demo`.

```bash
$ kubectl create ns demo
namespace/demo created
```

## Step 1: Prepare the PostgreSQL backend

Distributed `VaultServer` **requires** the PostgreSQL storage backend with `haEnabled: "true"`. Other backends (Raft, File, Inmem, MySQL, Consul, etc.) are rejected by the validating webhook.

Connect to your PostgreSQL instance and create the `vault` database, the `vault_kv_store` table (with `parent_path_idx`), and the `vault_ha_locks` table:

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

Create a connection Secret on the **hub** in namespace `demo` pointing to a PostgreSQL address reachable from every Member data center (for example, over KubeSlice):

```bash
$ kubectl create secret generic vault-db-cred -n demo \
  --from-literal=connection_url="postgres://postgres:<password>@vault-db.demo.svc.slice.local:5432/vault?sslmode=disable"
```

> **Note:** If you reference a KubeDB-managed PostgreSQL `AppBinding` via `spec.backend.postgresql.databaseRef` instead of `address`, the operator derives `<svc>.<ns>.svc.slice.local:<port>` (with `connect_timeout=10`), so the PostgreSQL Service must be exported on the slice under its own name.

## Step 2: Create a FailoverGroup and PlacementPolicy

A distributed `VaultServer` must use `failoverPolicy.failoverGroupRef` (CattleSet rejects the global `primary-dc` Lease for `ActivePassive` workloads). Create the `FailoverGroup` on the hub:

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: FailoverGroup
metadata:
  name: vault-dr
spec: {}
# Optional: order Vault failover behind a KubeDB Postgres FailoverGroup
# spec:
#   dependsOn:
#     - pg-dr
```

Create a `PlacementPolicy` listing the data centers, their roles, the KubeSlice slice, and the `FailoverGroup`:

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: PlacementPolicy
metadata:
  name: dc-dr
spec:
  clusterSpreadConstraint:
    slice:
      projectNamespace: kubeslice-demo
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

Apply both manifests on the hub:

```bash
$ kubectl apply -f failovergroup.yaml -f placementpolicy.yaml
failovergroup.apps.k8s.appscode.com/vault-dr created
placementpolicy.apps.k8s.appscode.com/dc-dr created
```

## Step 3: Deploy the distributed VaultServer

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
$ kubectl apply -f issuer.yaml -f vaultserver.yaml
issuer.cert-manager.io/vault-issuer created
vaultserver.kubevault.com/vault created
```

## Step 4: Verify the deployment

Watch the `VaultServer` on the hub until `STATUS` reaches `Ready`:

```bash
$ kubectl get vaultserver -n demo -w
NAME    REPLICAS   VERSION         STATUS         AGE
vault   3          openbao-2.7.1   Initializing   12s
vault   3          openbao-2.7.1   Ready          1m18s
```

Inspect the `VaultServer` conditions and `status.vaultStatus` (nodes are reported as `<pod>-<dc>`):

```bash
$ kubectl get vaultserver vault -n demo -o jsonpath='{.status.vaultStatus}' | jq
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
$ kubectl get cattleset -n demo
$ kubectl get failovergroup vault-dr
```

Check the delivered `ManifestWork`s in each Member cluster namespace on the hub (`dc-a`, `dc-b`):

```bash
$ kubectl get manifestwork -n dc-a
$ kubectl get manifestwork -n dc-b
```

Each Member cluster receives `ManifestWork`s for `config`, `site`, `rbac`, `guard-token`, `services`, and `unseal-keys` (or `k8s-auth` in cloud KMS modes, plus `relay` when `spec.relayPlacementRef` is set).

On Member cluster `dc-a` and `dc-b`, verify the Vault pods are running and unsealed (`2/2 Ready`), and verify the `apps.k8s.appscode.com/serving` label is `"true"` only in the primary-DC Lease holder:

```bash
$ kubectl --context dc-a get pods -n demo -L apps.k8s.appscode.com/serving
$ kubectl --context dc-b get pods -n demo -L apps.k8s.appscode.com/serving
```

Verify the hub `AppBinding` URL points at the slice-exported `vault` Service (`https://vault.demo.svc.slice.local:8200`) and check that all DR conditions are `True`:

```bash
$ kubectl get appbinding vault -n demo -o jsonpath='{.spec.clientConfig.url}{"\n"}'
https://vault.demo.svc.slice.local:8200

$ kubectl get vaultserver vault -n demo -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
```

## Planned switchover and failover

### Planned switchover

To move the active data center cleanly to another Member cluster (for example, `dc-b`), annotate the `VaultServer` on the hub:

```bash
$ kubectl annotate vaultserver vault -n demo dr.kubedb.com/switchover-to=dc-b
```

The operator checks that `dc-b` is a Member DC, its `dr-controlplane` health Lease (`dc-health-dc-b`) is fresh, and an unsealed Vault pod answers in `dc-b`. Once ready, it sets `handoff-to` on `primary-dc-vault-dr`; `dr-controlplane` hands the Lease to `dc-b`, the guard steps down the old leader in `dc-a`, and Vault converges on `dc-b`. When complete, the operator clears the switchover annotations and emits a `SwitchoverCompleted` event.

To abort an in-progress switchover before it completes:

```bash
$ kubectl annotate vaultserver vault -n demo dr.kubedb.com/switchover-abort=true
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

## Clean up

Delete the `VaultServer` (which removes the `CattleSet` and all companion `ManifestWork`s via finalizers), then remove the `PlacementPolicy`, `FailoverGroup`, and namespace on the hub:

```bash
$ kubectl delete vaultserver vault -n demo
$ kubectl delete placementpolicy dc-dr
$ kubectl delete failovergroup vault-dr
$ kubectl delete ns demo
```

## Next steps

- [VaultServer CRD reference](/docs/concepts/vault-server-crds/vaultserver.md) — full `spec.distributed` and `spec.distributedConfig` field reference.
- [Deploy Vault in a Hub-Spoke Model](/docs/guides/hub-spoke/deploy-hub-spoke.md) — connect spoke clusters to your VaultServer via `VaultRelay`.
- [PostgreSQL Storage Backend](/docs/guides/storage-backends/postgresql.md) — details on configuring PostgreSQL storage for Vault.
