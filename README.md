# Ansible Collection - agnosticd.aro_workloads

ARO (Azure Red Hat OpenShift) specific workloads for AgnosticD v2.

## What this collection is for

Roles here are specific to the ARO installation method
(`host_ocp4_deploy_installation_method: aro`) rather than generic across cloud
providers. Use them in an AgnosticD v2 `openshift-cluster` config that deploys
an ARO cluster, to cover things that either only make sense on ARO or that ARO
needs to work around.

Generic OpenShift workloads (authentication, GitOps, operators, and so on) live
in [`agnosticd.core_workloads`](https://github.com/rhpds/core_workloads); the two
collections are meant to be used together in the same `workloads:` list.

## Roles

| Role | Description |
| ---- | ----------- |
| [`ocp4_workload_regenerate_kubeconfig`](roles/ocp4_workload_regenerate_kubeconfig/readme.adoc) | Rewrites the shared KUBECONFIG to use a stable cluster-admin ServiceAccount token, so later workloads (and optionally the bastion user) keep working after `kubeadmin` is removed. |
| [`ocp4_workload_osc_configure_aro`](roles/ocp4_workload_osc_configure_aro/readme.adoc) | Installs the OpenShift sandboxed containers (OSC) operator and configures a plain `kata` RuntimeClass via a `KataConfig`. |

## Installation

Consume the collection from the `requirements_content` of your AgnosticV
catalog item, pinned to a release tag:

```yaml
requirements_content:
  collections:
  - name: https://github.com/rhpds/core_workloads.git
    type: git
    version: main
  - name: https://github.com/rhpds/aro_workloads.git
    type: git
    version: v1.0.0
```

Pin to a tag (not `main`) so a catalog item does not change underneath you when
the collection is updated. See the
[Releases page](https://github.com/rhpds/aro_workloads/releases) for available
versions and [`CHANGELOG.md`](CHANGELOG.md) for what changed in each.

## Example `workloads:` ordering

```yaml
host_ocp4_deploy_installation_method: aro

# agnosticd-v2 setting; required by ocp4_workload_regenerate_kubeconfig
openshift_cluster_admin_service_account_enable: true

workloads:
# Must come first: before anything that removes kubeadmin.
- agnosticd.aro_workloads.ocp4_workload_regenerate_kubeconfig
# Removes kubeadmin by default (ocp4_workload_authentication_remove_kubeadmin: true)
- agnosticd.core_workloads.ocp4_workload_authentication
- agnosticd.aro_workloads.ocp4_workload_osc_configure_aro
```

Each role's readme documents its variables, prerequisites and caveats.

## Versioning and releases

* Releases are git tags of the form `vX.Y.Z` (for example `v1.0.0`) and follow
  [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
* The `version` in `galaxy.yml` must match the tag, without the leading `v`
  (tag `v1.0.0` goes with `version: 1.0.0`).
* Notable changes are recorded in [`CHANGELOG.md`](CHANGELOG.md), in
  [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

## Development: static checks

CI runs yamllint and ansible-lint through tox; run the same thing locally with:

```sh
pip install tox
tox -c tests/static
```

Note that the `ansible-lint` environment installs the collections listed in
`tests/static/collections-requirements.yml` (currently `kubernetes.core`) into
your default Ansible collections path.

The yamllint and ansible-lint configuration is in `.yamllint` and
`.ansible-lint`.
