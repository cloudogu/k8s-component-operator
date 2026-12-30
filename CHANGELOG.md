# k8s-component-operator Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v1.15.2] - 2026-12-30
### Security
- [#127] Update Go to 1.27.5 to fix CVE-2026-111943
- [#127] Update `golang.org/x/net` to v0.64.0 to fix CVE-2026-97044, CVE-2026-97032, CVE-2026-78663,
  CVE-2026-78669, CVE-2026-78660 and CVE-2026-78659

## [v1.15.1] - 2026-09-28
### Fixed
- [#123] If the Helm client can't delete resources during a rollback, the installation gets stuck 
  in the `uninstalling` state. To prevent this, we reinstall the component.

## [v1.15.0] - 2026-09-10
### Changed
- [#121] Implementation of an LRU cache for Helm charts to prevent peak loads in the Harbor registry
- [#121] Use exponential backoff with cap for reconciliation of components 
- [#121] Update go version to 1.26.8 and dependencies

## [v1.14.1] - 2026-07-23
### Added
- [#116] continue installing components when the component operator restarts while installing/upgrading
- [#119] add german translation for proxy_configuration.md

## [v1.14.0] - 2026-05-20
### Fixed
- [#114] Revert reconciling configmaps

## [v1.13.1] - 2026-05-13
### Fixed
- [#110] Fix stale Helm capabilities in the component operator
    - a fresh Helm client gets created for each reconcile, so newly available CRDs are picked up without restarting the operator

## [v1.13.0] - 2026-05-05
### Added
- [#106] reconcile on a configmap with the label `k8s.cloudogu.com/component.config`
  - config map contains a multiline yaml to overwrite values

### Changed
- [#108] overwrite dev make targets when ecosystem-core is enabled
- [#111] add k8s proxy server docs

## [v1.12.2] - 2026-03-25
### Security
- [#104] Fix `google.golang.org/grpc` CVE-2026-33186

## [v1.12.1] - 2026-02-17
### Security
- [#102] Fix Golang stdlib CVE-2025-68121

### Changed
- Upgrade Golang to v1.26.0

## [v1.12.0] - 2025-11-07
### Added
- [#100] Added a reference to a config map to the component cr
  - config map contains a multiline yaml to overwrite values

## [v1.11.0] - 2025-10-07
### Changed
- [#98] Extracted Component-CRD and associated clients to own [repository](https://github.com/cloudogu/k8s-component-lib)

## [v1.10.1] - 2025-09-25
### Changed
- [#96] Upgrade Golang to v1.25.1
- [#96] Upgrade Dependencies
- [#96] Update Makefiles to 10.4.0

## [v1.10.0] - 2025-07-10
### Added
- [#95] Added mappedValues field to component cr
  - This field is a generic key/value map
- [#95] Added feature to read a components `component-values-metadata.yaml` file from helm chart
  - This file contains mappings from a field in mappedValues to a field in values.yaml

## [v1.9.1] - 2025-07-08
### Fixed
- [#93] Component health occasionally wouldn't be set to `available` after installation.  
  This was due to a race condition between two processes setting `available` and `unavailable` at the same time.
  If the health had first been set to `available`, the other process would reset it to `unavailable` without reevaluating the actual health state.
### Changed
- [#93] When setting component health, reevaluate health state on conflict.
- [#93] Regularly sync component health to avoid inconsistent states, e.g. when reconciliation fails.

## [v1.9.0] - 2025-04-23
### Changed
- [#90] Set sensible resource requests and limits

## [v1.8.0] - 2025-03-31
### Added
- [#87] Add additional print columns and aliases to CRD

### Changed
- [#87] Upgrade Golang to v1.24.1

## [v1.7.0] - 2025-01-27
### Added
- [#85] Proxy support for the registry http client in helm. The proxy will be used from the secret `ces-proxy` which will be created by the setup.

## [v1.6.2] - 2024-12-19
### Fixed
- [#83] CVE-2024-45337 by updating dependencies

## [v1.6.1] - 2024-12-18
### Fixed
- [#81] Components' status after rolling update of component operator deployment is not `unknown` any more
   - When we detect a change in the component operator deployment, the status of *ALL* components is updated, instead of just that of the component operator.

## [v1.6.0] - 2024-12-17
### Fixed
- [#79] Restart and unhealthy component operator after it is installed
### Changed
- [#79] Set version in component before installation when version is empty.

## [v1.5.0] - 2024-12-12
### Added
- [#77] Add labels with component name and version also to pod-templates of Deployments, StatefulSets, DaemonSets, Jobs & CronJobs 

## [v1.4.0] - 2024-12-04
### Fixed
- [#73] Increase wait limit to prevent problems with slow internet connection

### Added
- [#75] Add a `deny-all` network-policy, to block all incoming traffic 

### Removed
- [#75] Remove RBAC-Proxy along with k8s-metrics-service, because metrics are currently no used and all incoming traffic is blocked by the network-policy
- [#75] Remove unused `manager-config` config-map
- [#75] Remove unused WebHookServer

## [v1.3.0] - 2024-11-19
### Added 
- [#71] Add comments for RBAC permissions

### Removed
- [#71] Remove unused ClusterRole for reading metrics
- [#71] Remove unused leader-election along with its RBAC permissions

## [v1.2.1] - 2024-11-04
### Fixed
- [#69] Image path for rbac proxy registry in patch templates.

### Changed
- Update samples

## [v1.2.0] - 2024-10-28
### Changed
- [#66] Make imagePullSecrets configurable via helm values and use `ces-container-registries` as default.

## [v1.1.1] - 2024-10-07
### Changed
- Upgrade go to v1.23
- Upgrade golang-ci to v1.61.0
- Update Dependencies

## [v1.1.0] - 2024-09-19
### Changed
- Relicense to AGPL-3.0-only

## [v1.0.1] - 2024-06-10
### Changed
- Throw error if the current deployment and the component target namespaces do not match
- Upgrade to go 1.22
- Upgrade to latest Makefiles, ces-build-lib and linter version

## [v1.0.0] - 2024-03-21
### Added
- [#54] Helm-Credentials can be stored in base64 encoding and clarified escaping rules if not
  (see [here](docs/development/developing_the_operator_en.md) or [here](.env.template))
- [#56] installed version in component status, so that health checks can check for the actual installed version
- [#58] Set health status of components on startup and shutdown.
  ([see here](docs/operations/component_health_en.md))

## [v0.8.0] - 2024-01-30
### Changed
- [#51] Requeue components on errors during install, update and delete.
### Added
- [#48] Add labels with component name and version to all resources of a component
- [#48] Track health on component CR

## [v0.7.0] - 2023-12-08
### Added
- [#44] Patch-templates for mirroring this operator and its images
- [#46] Added documentation for upgrading kubebuilder components.
### Changed
- [#42] Replace monolithic K8s resource YAML into Helm templates
- Update Makefiles to 9.0.1

## [v0.6.0] - 2023-11-16
### Added
- [#40] Components default values.yaml can be overwritten (with the field valuesYamlOverwrite)
- [#38] Add [documentation](docs/operations/creating_components_en.md) for creating components and component-patch-templates

### Changed
- [#36] Allow insecure TLS certificates with configuration options

## [v0.5.1] - 2023-10-11
### Changed
- [#33] Replace mittwald-go-helm-client with a reduced implementation fitted to our needs

## [v0.5.0] - 2023-10-06
### Added
- [#29] Add permissions on all namespaces to install components in namespaces like monitoring or longhorn-system. Add a new property deployNamespace. It is used to determine where the helm deployment should go. If it is empty the namespace from the component-operator is used.

## [v0.4.0] - 2023-10-05
### Added
- [#30] Add CRD-Release to Jenkinsfile

## [v0.3.0] - 2023-09-15
### Changed
- [#25] Use component-dependencies from the annotations of a HelmChart instead of the Helm-dependencies
- [#27] updated go dependencies
- [#27] updated kube-rbac-proxy

### Fixed
- [#27] deprecation warning for argument `logtostderr` in kube-rbac-proxy

### Removed
- [#27] deprecated argument `logtostderr` from kube-rbac-proxy

## [v0.2.0] - 2023-09-07
### Added
- [#23] Validate that `metadata.Name` equals `spec.Name`.

## [v0.1.2] - 2023-09-01
### Fixed
- [#21] Fixes dependency-check for components with the version-format "x.x.x-x"
  - "x.x.x-x"-versions are not treated as "pre-release"-versions and are ordered accordingly

## [v0.1.1] - 2023-08-25
### Fixed
- [#19] Fixes operator configuration by splitting helm registry endpoint and schema into separate configmap fields
- Fixes K8s resource conflicts while updating components that may have changed concurrently

## [v0.1.0] - 2023-08-24
### Added
- [#15] Check if component dependencies are installed and if their version is appropriate
  - you can find more information about components in the [operations docs](docs/operations/managing_components_en.md)
- this release adds the ability to requeue CR requests

## [v0.0.3] - 2023-08-21
### Changed
- [#17] Make helmClient more generic to be usable by other components (e.g. "k8s-ces-setup")

## [v0.0.2] - 2023-07-14
### Added
- [#12] Add upgrade of components and self-upgrade of component-operator
- Add documentation for component operator usage in a development environment

### Fixed
- Operator finishes uninstallation steps even if component has been uninstalled already
- [#12] Fix the log-format for the logger used in the helm-client

## [v0.0.1] - 2023-07-07
### Changed
- [#8] Stabilise the installation process with atomic helm operations and a timeout for the underlying k8s client.

### Added
- [#4] Add Helm chart release process to project
- [#3] Initialize a first version for the `k8s-component-operator`. In contrast to the prior PoC status the operator pulls charts from an OCI registry.
