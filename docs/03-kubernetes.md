# Phase 3 – Kubernetes (raw YAML)

## Goal
Deploy the app to a local kind cluster using hand-written manifests in `k8s/`.
Temporal can be installed via its Helm chart here as a black box (own chart comes in phase 4).

## Topics
- Pods, Deployments, ReplicaSets, Services (ClusterIP/NodePort), Ingress (ingress-nginx on kind)
- ConfigMaps, Secrets, env vs. mounted files
- Liveness / readiness / startup probes (Spring Actuator)
- Resource requests & limits, QoS classes
- Namespaces, labels & selectors
- Getting images into kind: `kind load docker-image`
- Rolling updates, `kubectl rollout`
- Debugging: `describe`, `logs`, `events`, `port-forward`, `exec`, k9s
- Why Temporal workers scale independently (HPA idea)

## Tasks
- [ ] kind cluster config (with ingress port mappings)
- [ ] Namespace, ConfigMap, Secret
- [ ] Deployments + Services for api and worker
- [ ] Ingress for api
- [ ] Probes and resources set
- [ ] Scale worker to 3, observe activity distribution in Temporal UI
- [ ] Break something on purpose (bad image, failing probe) and debug it

## Done when
Worker scaled to 3 replicas and work is visibly distributed between them.

## Open questions
-

## Notes / session summaries
-
