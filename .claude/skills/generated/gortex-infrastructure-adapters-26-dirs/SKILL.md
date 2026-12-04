---
name: gortex-infrastructure-adapters-26-dirs
description: "Work in the infrastructure/adapters +26 dirs area — 667 symbols across 32 files (67% cohesion)"
---

# infrastructure/adapters +26 dirs

667 symbols | 32 files | 67% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/api/rest/v1/handlers/operational-dashboard.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/routers/operational-dashboard.router.go`
- `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `distributed-transaction-engine/src/features/operational-dashboard/service/operational-dashboard.service.go`
- `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.types.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.types.go`
- `distributed-transaction-engine/src/features/saga-orchestration/domain/machines/saga-orchestration.machine.go`
- `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_rules_test.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_rules_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/service/outbox.service.go`
- `distributed-transaction-engine/src/infra/observability/goroutine.go`
- `distributed-transaction-engine/src/infra/observability/middleware.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go`
- `event-driven-platform/src/features/event-versioning/contracts/event-versioning.schema.go`
- `event-driven-platform/src/features/schema-evolution/domain/rules/schema-compatibility.rules.go`
- `internal-developer-platform/src/features/autoscaling/tests/autoscaling_rest_test.go`
- `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go`
- `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.types.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.repository.adapter.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Unmarshal, Fprint |
| `distributed-transaction-engine/src/api/rest/v1/handlers/operational-dashboard.handler.go` | w, flusher, req, tenantID, StreamEvents, ... |
| `distributed-transaction-engine/src/api/rest/v1/routers/operational-dashboard.router.go` | routeStream, w, req |
| `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go` | segmentID, rec, GetTailEvent, err, rawPayload, ... |
| `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go` | lastErr, s, ctx, residualsBytes, tenantID, ... |
| `distributed-transaction-engine/src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go` | inputBytes, ctx, err, outputBytes, tenantID, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go` | SpanStatusCode, SpanKind |
| `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | linksBytes, eventsBytes, rows, statusStr, results, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go` | ExecutedAt, UpdatedAt, CreatedAt, ActionType, SagaID, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/service/operational-dashboard.service.go` | DashboardService, err, currentVersion, clients, audit, ... |
| `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.types.go` | BranchState, BranchEffectType, BranchRole, GroupState, JoinPolicy |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go` | tenantID, err, row, ctx, outBytes, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.types.go` | WorkflowDefinitionID, StepOutput, SagaState, IdempotencyKey, ExternalID, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/domain/machines/saga-orchestration.machine.go` | current, next, SagaStateMachine, TransitionTo, NewSagaStateMachine |
| `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | DeriveResumeCompensationSet, step, IsProcessableState, DeriveCompensationIdempotencyKey, compensationSet, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go` | ok, IsAmbiguousError, err |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go` | ctx, tenantID, started, updated, initJSON, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go` | drainCompensationSet, steps, targetState, incarnationID, stepMap, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_rules_test.go` | s, t, t, err, err, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_rules_test.go` | TestRules_IsProcessableState, TestRules_DeriveResumeCompensationSet, TestCanTransition, want, want, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go` | tenantID, leaseOwner, payloadBytes, eventID, headersBytes, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/service/outbox.service.go` | nextStatus, event, ctx, workerID, tenantID, ... |
| `distributed-transaction-engine/src/infra/observability/goroutine.go` | NoteSwallowed, err, wrapper |
| `distributed-transaction-engine/src/infra/observability/middleware.go` | flusher, Flush, ok |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go` | GetSagaInstance, inst, instID, ok |
| `event-driven-platform/src/features/event-versioning/contracts/event-versioning.schema.go` | err, ValidateRawJSON, m, data |
| `event-driven-platform/src/features/schema-evolution/domain/rules/schema-compatibility.rules.go` | err, hasDefault, rraw, err, prop, ... |
| `internal-developer-platform/src/features/autoscaling/tests/autoscaling_rest_test.go` | TestRest_Int64QuantitiesAreStrings, raw, body, t, err, ... |
| `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go` | FlowKind |
| `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.types.go` | OnboardingMode |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go` | ctx, ListEnvTypes, ctx, out, warnBefore, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.repository.adapter.go` | scanTenantProject, apisRaw, err, s, statusStr, ... |

## Entry Points

- `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go::SagaOrchestrationService.CancelSaga`

## Connected Communities

- **infra/observability +45 dirs** (31 cross-edges)
- **infrastructure/adapters +68 dirs** (28 cross-edges)
- **. +41 dirs** (23 cross-edges)
- **infra/observability +86 dirs** (21 cross-edges)
- **v1/handlers +101 dirs** (20 cross-edges)
- **infrastructure/adapters +64 dirs** (15 cross-edges)
- **infra/observability +177 dirs** (12 cross-edges)
- **domain/rules +73 dirs** (11 cross-edges)
- **workflow-definitions/tests +53 dirs** (10 cross-edges)
- **v1/handlers +59 dirs** (9 cross-edges)
- **dead-letter-queue/tests +68 dirs** (5 cross-edges)
- **infrastructure/adapters +10 dirs** (4 cross-edges)
- **v1/handlers +11 dirs** (3 cross-edges)
- **features/saga-orchestration · TestSagaService_DurableRetriesH…** (3 cross-edges)
- **. +4 dirs · PruneApplied** (2 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (2 cross-edges)
- **domain/machines +2 dirs** (2 cross-edges)
- **features/transactional-outbox · CanTransitionOutboxStatus** (1 cross-edges)
- **infra/chassis +3 dirs** (1 cross-edges)
- **environment-management/internal · TenantProjectRecord** (1 cross-edges)
- **domain/rules +51 dirs** (1 cross-edges)
- **features/saga-orchestration · FindNextExecutableSteps** (1 cross-edges)
- **event-versioning/tests +4 dirs** (1 cross-edges)
- **rest/v1 · GetOverview** (1 cross-edges)
- **shared/utils · DispatchIdentity** (1 cross-edges)
- **app/bridges +41 dirs** (1 cross-edges)
- **rest/v1 +20 dirs** (1 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (1 cross-edges)
- **features/operational-dashboard · TestValidateSnapshotMatch** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-550")
explore(operation:"context", task:"understand infrastructure/adapters +26 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go::SagaOrchestrationService.CancelSaga"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
