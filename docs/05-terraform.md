# Phase 5 – Terraform

## Goal
Provision the whole local environment (cluster + Temporal + Postgres + app) with Terraform.

## Topics
- Providers, resources, data sources, variables, outputs, locals
- `init` / `plan` / `apply` / `destroy` lifecycle
- State: what it is, local vs. remote backends, locking, `import`, `state mv`, drift
- Modules: inputs/outputs, composition (`modules/cluster`, `modules/temporal`, `modules/app`)
- Providers used: `kind` (tehcyx/kind), `helm`, `kubernetes`
- Provider configuration that depends on another resource (cluster kubeconfig) – pitfalls
- `terraform fmt`, `validate`, version pinning, `.terraform.lock.hcl`

## Tasks
- [ ] `envs/local` root module
- [ ] Cluster module (kind)
- [ ] Temporal + Postgres module (helm_release)
- [ ] App module (helm_release of own chart)
- [ ] Outputs: API URL, Temporal UI URL
- [ ] Simulate drift (kubectl change) and observe `plan`

## Done when
`terraform destroy && terraform apply` recreates everything with zero manual steps.

## Open questions
-

## Notes / session summaries
-
