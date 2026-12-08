# Order Saga – IaC Learning Project (shared context)

> Upload this file to every chat (or to a Claude Project's knowledge). It is the
> stable context. Phase files hold the details for one phase at a time.

## About me
- Software engineer, refreshing infrastructure-as-code knowledge.
- Main goals: Temporal (needed for a real project), Kubernetes, Helm, Terraform.
- Language: Java.

## The project
A small order-processing system used as a vehicle for learning infra.

- **order-api** – Spring Boot REST. `POST /orders` starts a Temporal workflow,
  `GET /orders/{id}` queries workflow status.
- **order-worker** – Temporal worker. Workflow: reserve inventory → charge payment
  → ship, with saga-style compensation on failure. Signal `cancelOrder`,
  query `getStatus`.
- **order-common** – workflow/activity interfaces, DTOs.
- **Infra** – local kind cluster; Temporal + PostgreSQL via official Helm charts;
  own Helm chart for the app; everything provisioned with Terraform.

## Repo layout
```
order-saga/
├── app/
│   ├── order-api/
│   ├── order-worker/
│   └── order-common/
├── k8s/                    # raw manifests (phase 3)
├── charts/order-saga/      # own Helm chart (phase 4)
├── terraform/
│   ├── modules/            # cluster, temporal, app
│   └── envs/local/
└── .github/workflows/      # CI (phase 6)
```

## Tooling (phase 0)
JDK 21 or 25, Docker, kind (or k3d), kubectl, helm, terraform, Temporal CLI,
optionally k9s.
Done when: `kind create cluster` works and `temporal server start-dev` opens the UI.

## Phases
| # | Phase | File | Est. time | Status |
|---|-------|------|-----------|--------|
| 1 | Java + Temporal locally | 01-temporal.md | 1–1.5 wk | ⬜ |
| 2 | Containerize | 02-containers.md | 2–3 days | ⬜ |
| 3 | Kubernetes (raw YAML) | 03-kubernetes.md | 1 wk | ⬜ |
| 4 | Helm | 04-helm.md | 1 wk | ⬜ |
| 5 | Terraform | 05-terraform.md | 1–1.5 wk | ⬜ |
| 6 | Polish & production thinking | 06-production.md | ongoing | ⬜ |

Status legend: ⬜ not started · 🟨 in progress · ✅ done

## Decisions log
<!-- Short entries: date – decision – why. Keeps future chats consistent. -->
- (e.g.) 2026-12-08 – Build tool: Gradle (Kotlin DSL) – familiar, good multi-module support.

## How to start a phase chat
Upload `00-PROJECT.md` + the phase file, then paste:

> I'm working on phase N of my learning project (files attached). Act as a mentor:
> explain concepts when I ask, review my code/config, and push me toward the
> "done when" criteria rather than just giving full solutions unless I ask.
> At the end of the session, give me a short summary to paste into the phase
> file's Notes section.
