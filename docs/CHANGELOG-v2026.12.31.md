---
title: Changelog | KubeVault
description: Changelog
menu:
  docs_{{.version}}:
    identifier: changelog-kubevault-v2026.12.31
    name: Changelog-v2026.12.31
    parent: welcome
    weight: 20261231
product_name: kubevault
menu_name: docs_{{.version}}
section_menu_id: welcome
url: /docs/{{.version}}/welcome/changelog-v2026.12.31/
aliases:
  - /docs/{{.version}}/CHANGELOG-v2026.12.31/
---

# KubeVault v2026.12.31 (2026-12-29)


## [kubevault/apimachinery](https://github.com/kubevault/apimachinery)

### [v0.28.0](https://github.com/kubevault/apimachinery/releases/tag/v0.28.0)

- [52968cb0](https://github.com/kubevault/apimachinery/commit/52968cb0) Add cross data center DR API for VaultServer (#186)
- [426df389](https://github.com/kubevault/apimachinery/commit/426df389) Update deps



## [kubevault/cli](https://github.com/kubevault/cli)

### [v0.28.0](https://github.com/kubevault/cli/releases/tag/v0.28.0)

- [0a062f91](https://github.com/kubevault/cli/commit/0a062f91) Prepare for release v0.28.0 (#242)
- [bd4883ae](https://github.com/kubevault/cli/commit/bd4883ae) Migrate from aws-sdk-go v1 to aws-sdk-go-v2 (#241)
- [87ecbcd4](https://github.com/kubevault/cli/commit/87ecbcd4) Make the key stores and generators work for a distributed VaultServer (#239)



## [kubevault/crd-manager](https://github.com/kubevault/crd-manager)

### [v0.4.0](https://github.com/kubevault/crd-manager/releases/tag/v0.4.0)

- [f20d6ce](https://github.com/kubevault/crd-manager/commit/f20d6ce) Prepare for release v0.4.0 (#7)



## [kubevault/installer](https://github.com/kubevault/installer)

### [v2026.12.31](https://github.com/kubevault/installer/releases/tag/v2026.12.31)

- [72be2925](https://github.com/kubevault/installer/commit/72be2925) Prepare for release v2026.12.31 (#492)
- [d32d39b2](https://github.com/kubevault/installer/commit/d32d39b2) Use helm dependency update in gen-custom-role (#491)
- [29cc2886](https://github.com/kubevault/installer/commit/29cc2886) Pin busybox init container image to 1.36 (#490)
- [57d35e91](https://github.com/kubevault/installer/commit/57d35e91) Add cross data center DR settings to the charts (#488)



## [kubevault/operator](https://github.com/kubevault/operator)

### [v0.28.0](https://github.com/kubevault/operator/releases/tag/v0.28.0)

- [55b56d43](https://github.com/kubevault/operator/commit/55b56d43c) Prepare for release v0.28.0 (#256)
- [5d2e8d56](https://github.com/kubevault/operator/commit/5d2e8d56c) Migrate from aws-sdk-go v1 to aws-sdk-go-v2 (#255)
- [2b86f9ae](https://github.com/kubevault/operator/commit/2b86f9ae8) Fix orphaned finalizers when SecretEngine or VaultServer is already deleted (#254)
- [dddcdd3a](https://github.com/kubevault/operator/commit/dddcdd3a5) Fix PKI SecretEngine URL config, SecretAccessRequest roleRef fallback, and PKIRole SecretRoleBinding (#253)
- [535a7df9](https://github.com/kubevault/operator/commit/535a7df92) Add cross data center DR for VaultServer (#250)
- [da286b34](https://github.com/kubevault/operator/commit/da286b34e) Load bundled plugin config for Sigilr 2.7+ images (#249)



## [kubevault/unsealer](https://github.com/kubevault/unsealer)

### [v0.28.0](https://github.com/kubevault/unsealer/releases/tag/v0.28.0)

- [b9f8d0ba](https://github.com/kubevault/unsealer/commit/b9f8d0ba) Migrate from aws-sdk-go v1 to aws-sdk-go-v2 (#170)
- [686116be](https://github.com/kubevault/unsealer/commit/686116be) Update deps
- [0b6a5c34](https://github.com/kubevault/unsealer/commit/0b6a5c34) Add cross data center DR support (#169)




