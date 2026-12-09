# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Documentation: rewrote the collection `README.md` (purpose, role table, install
  snippet pinned to a release tag, example `workloads:` ordering, versioning notes
  and how to run the static checks) and both role readmes to a consistent structure
  with complete variable tables, steps, removal behaviour, idempotency/timing and
  troubleshooting.
- `ocp4_workload_osc_configure_aro` documentation and role description: corrected the
  statement that no node reboots. The role performs no explicit reboot, but creating
  the `KataConfig` makes the OSC operator roll the `kata-oc` MachineConfigPool, which
  reboots the labelled worker node(s). Documented the three wait-timeout variables and
  how they relate to `ocp4_workload_osc_configure_aro_kata_worker_count`.
- `ocp4_workload_regenerate_kubeconfig` documentation and role description: clarified
  that `openshift_api_url` is not published by the cluster-admin service account role,
  and that no workload creates the service account identity.
- Role `meta/main.yml`: `min_ansible_version` raised from `2.9` to `2.16` to match
  `requires_ansible: '>=2.16.0'` in `meta/runtime.yml`.

### Added

- `CHANGELOG.md`.

## [1.0.0] - 2026-12-09

### Added

- `ocp4_workload_osc_configure_aro` and `ocp4_workload_regenerate_kubeconfig` roles
  ([#1](https://github.com/rhpds/aro_workloads/pull/1)).
- `ocp4_workload_regenerate_kubeconfig_student_user` and
  `ocp4_workload_regenerate_kubeconfig_oc_path` variables to optionally replace the
  bastion user's kubeconfig ([#2](https://github.com/rhpds/aro_workloads/pull/2)).

[Unreleased]: https://github.com/rhpds/aro_workloads/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/rhpds/aro_workloads/releases/tag/v1.0.0
