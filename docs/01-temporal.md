# Phase 1 – Java + Temporal locally

## Goal
Build the order saga with the Temporal Java SDK against `temporal server start-dev`.

## Topics
- Workflows vs. activities; workers and task queues
- Determinism rules for workflow code (no I/O, no random, no system time; use `Workflow.*` APIs)
- Activity retry policies, start-to-close / schedule-to-close timeouts, heartbeats
- Saga compensation (`io.temporal.workflow.Saga`)
- Signals (`cancelOrder`) and queries (`getStatus`)
- Testing: `TestWorkflowEnvironment`, mocked activities, time skipping
- Versioning: `Workflow.getVersion`, what breaks on non-deterministic changes
- Spring Boot integration (`temporal-spring-boot-starter`)

## Tasks
- [ ] Multi-module build (order-api, order-worker, order-common)
- [ ] Workflow + 3 activities (+ compensations)
- [ ] Random failure injection in payment activity to see retries/compensation
- [ ] Signal + query
- [ ] Unit tests incl. a timer-based test with time skipping
- [ ] Change workflow code while an execution is running; fix with versioning
- [ ] REST endpoints in order-api

## Done when
Killing the worker mid-workflow and restarting it lets the workflow carry on to completion.

## Resources
- learn.temporal.io – Temporal 101 / 102 (Java)
- github.com/temporalio/samples-java

## Open questions
-

## Notes / session summaries
-
