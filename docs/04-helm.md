# Phase 4 – Helm

## Goal
Convert `k8s/` into `charts/order-saga` and manage Temporal + PostgreSQL as chart dependencies.

## Topics
- Chart structure: `Chart.yaml`, `values.yaml`, `templates/`, `_helpers.tpl`
- Templating: `include`, `toYaml`, `nindent`, conditionals, `range`, `required`, `default`
- Per-environment values files (`values-local.yaml`)
- Dependencies (official Temporal and PostgreSQL charts), `helm dependency update`
- Hooks (e.g. job that registers the Temporal namespace)
- `helm lint`, `helm template`, `helm diff` plugin, `upgrade --install`, `rollback`, `history`
- Note: the official Temporal chart is fine for learning but not intended for production as-is

## Tasks
- [ ] Scaffold chart, port Deployments/Services/Ingress/ConfigMap/Secret
- [ ] Parameterize image tags, replicas, resources, Temporal address
- [ ] Add Temporal + PostgreSQL dependencies
- [ ] Namespace registration hook
- [ ] Upgrade with a change, then roll back

## Done when
One `helm upgrade --install` brings up everything, and rollback works.

## Open questions
-

## Notes / session summaries
-
