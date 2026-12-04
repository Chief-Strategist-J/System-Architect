---
name: gortex-infrastructure-adapters-68-dirs
description: "Work in the infrastructure/adapters +68 dirs area — 1405 symbols across 93 files (51% cohesion)"
---

# infrastructure/adapters +68 dirs

1405 symbols | 93 files | 51% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.schema.go`
- `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go`
- `distributed-transaction-engine/src/features/audit-trail/domain/machines/audit-trail.machine.go`
- `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/audit-trail/infrastructure/ports/audit-trail.repository.port.go`
- `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/ports/authentication-authorization.repository.port.go`
- `distributed-transaction-engine/src/features/compensation-engine/contracts/compensation.types.go`
- `distributed-transaction-engine/src/features/compensation-engine/domain/machines/compensation.machine.go`
- `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.schema.go`
- `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.types.go`
- `distributed-transaction-engine/src/features/compensation-retry/domain/machines/compensation-retry.machine.go`
- `distributed-transaction-engine/src/features/compensation-retry/domain/rules/compensation-retry.rules.go`
- `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.schema.go`
- `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/ports/distributed-tracing.repository.port.go`
- `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.schema.go`
- `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/contracts/inbox-deduplication.schema.go`
- `distributed-transaction-engine/src/features/manual-intervention/contracts/manual-intervention.schema.go`
- `distributed-transaction-engine/src/features/manual-intervention/contracts/manual-intervention.types.go`
- `distributed-transaction-engine/src/features/manual-intervention/domain/machines/manual-intervention.machine.go`
- `distributed-transaction-engine/src/features/manual-intervention/domain/rules/manual-intervention.rules.go`
- `distributed-transaction-engine/src/features/manual-intervention/index.go`
- `distributed-transaction-engine/src/features/manual-intervention/infrastructure/adapters/manual-intervention.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/manual-intervention/infrastructure/adapters/manual-intervention.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/manual-intervention/infrastructure/ports/manual-intervention.repository.port.go`
- `distributed-transaction-engine/src/features/manual-intervention/service/manual-intervention.service.go`
- `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.integration_test.go`
- `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.machine_test.go`
- `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.rules_test.go`
- `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/ports/optimistic-concurrency-control.repository.port.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/contracts/reconciliation-engine.types.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.schema.go`
- `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_rules_test.go`
- `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.types.go`
- `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/ports/scheduled-execution.repository.port.go`
- `distributed-transaction-engine/src/features/sequential-execution/domain/rules/sequential-execution.rules.go`
- `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.schema.go`
- `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.types.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quota.service.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/machines/transaction-query-api.machine.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/workflows/transaction-query-api.export.workflow.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.service.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/service/transaction-state-machine.service.go`
- `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/ports/workflow-versioning.repository.port.go`
- `distributed-transaction-engine/src/infra/observability/goroutine.go`
- `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go`
- `event-driven-platform/src/features/event-ordering-protection/domain/machines/event-ordering-protection.machine.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/infrastructure/ports/eventual-consistency-monitoring.repository.port.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_service_test.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_analysis.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_dr_guard.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_orchestrator.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_traffic.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go`
- `internal-developer-platform/src/infra/observability/instrument/span.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | error |
| `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.schema.go` | query, ValidateListAuditEvents |
| `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go` | TotalEventsChecked, TenantID, PublicID, VerifiedBy, Signature, ... |
| `distributed-transaction-engine/src/features/audit-trail/domain/machines/audit-trail.machine.go` | CreateNewSegmentID |
| `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | ctx, MarkOutboxChained, tail, outbox, ctx, ... |
| `distributed-transaction-engine/src/features/audit-trail/infrastructure/ports/audit-trail.repository.port.go` | AuditTrailRepositoryPort |
| `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.types.go` | ProviderReplayRecord, KeyPrefix, CallerType, ID, ID, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | record, SaveRevocation, ctx, i, ctx, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | ctx, targetType, cidrs, spiffeID, ctx, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/ports/authentication-authorization.repository.port.go` | AuthRepositoryPort |
| `distributed-transaction-engine/src/features/compensation-engine/contracts/compensation.types.go` | StepCompensationStatus |
| `distributed-transaction-engine/src/features/compensation-engine/domain/machines/compensation.machine.go` | currentStatus, outcome, TransitionStep |
| `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go` | DispatchCompensation, step |
| `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.schema.go` | publicID, ValidatePublicID |
| `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.types.go` | StepType, CompensationRetryRecord, Source, PublicID, LastError, ... |
| `distributed-transaction-engine/src/features/compensation-retry/domain/machines/compensation-retry.machine.go` | IsTerminal, state |
| `distributed-transaction-engine/src/features/compensation-retry/domain/rules/compensation-retry.rules.go` | tenantUsageRatio, ShouldThrottleTenant |
| `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go` | ctx, now, key, record, existing, ... |
| `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go` | err, ctx, UpsertAttempt, r, record |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | ctx, tenantID, rec, result, limit, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.schema.go` | query, ValidateEvaluateSampling |
| `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go` | CorrelationID, SampleRate, TenantID, PublicID, SamplingRuleRecord, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go` | tenantID, GetSpansByTraceID, record, mu, SaveSamplingRule, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | err, tType, tenantID, criteriaBytes, tenantID, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/ports/distributed-tracing.repository.port.go` | TracingRepositoryPort |
| `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.schema.go` | ValidateAuditPublicID, ValidateLeasePublicID, publicID, publicID |
| `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | ctx, RecordAudit, audit |
| `distributed-transaction-engine/src/features/inbox-deduplication/contracts/inbox-deduplication.schema.go` | ComputeCanonicalPayloadHash, hash, err, bytes, payload |
| `distributed-transaction-engine/src/features/manual-intervention/contracts/manual-intervention.schema.go` | input |
| `distributed-transaction-engine/src/features/manual-intervention/contracts/manual-intervention.types.go` | InterventionActionType, ExecutionSummary, OldState, Reason, ExternalID, ... |
| `distributed-transaction-engine/src/features/manual-intervention/domain/machines/manual-intervention.machine.go` | ValidateActionEligibility, NewManualInterventionMachine, action, ManualInterventionMachine, currentSagaState |
| `distributed-transaction-engine/src/features/manual-intervention/domain/rules/manual-intervention.rules.go` | state, NewManualInterventionRules, DeriveNextState, ValidateTargetSagaState, action, ... |
| `distributed-transaction-engine/src/features/manual-intervention/index.go` | NewMemoryAdapter, ManualInterventionMachine, NewManualInterventionMachine |
| `distributed-transaction-engine/src/features/manual-intervention/infrastructure/adapters/manual-intervention.memory.repository.adapter.go` | mu, SaveAuditRecord, ctx, result, ListAuditRecordsByOperator, ... |
| `distributed-transaction-engine/src/features/manual-intervention/infrastructure/adapters/manual-intervention.postgres.repository.adapter.go` | results, tenantID, err, rows, sagaID, ... |
| `distributed-transaction-engine/src/features/manual-intervention/infrastructure/ports/manual-intervention.repository.port.go` | ManualInterventionRepositoryPort |
| `distributed-transaction-engine/src/features/manual-intervention/service/manual-intervention.service.go` | err, Machine, rules, validatePreconditions, Rules, ... |
| `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.integration_test.go` | repo, res, err, TestManualInterventionUnauthorized, t, ... |
| `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.machine_test.go` | err, err, TestManualInterventionMachineEligibility, m, t |
| `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.rules_test.go` | TestManualInterventionRulesDeriveNextState, r, st, err, st, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | ctx, key, session, CreateStreamSession, preview, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go` | err, snapshot, err, ctx, ctx, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go` | InputType, InputPayload, AttemptCount, Version, OCCPendingInput, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go` | key, tenantID, ctx, sagaID, pending, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go` | sagaID, err, pending, ctx, count, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/ports/optimistic-concurrency-control.repository.port.go` | RepositoryPort |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | Cancelled, Compensated, branchID, CancelBranch, Dispatched, ... |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go` | ParallelDispatcherPort |
| `distributed-transaction-engine/src/features/reconciliation-engine/contracts/reconciliation-engine.types.go` | ExternalAmountCents, CreatedAt, Currency, Source, ResolutionAction, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go` | SaveAnomaly, anomaly, key, ctx |
| `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.postgres.repository.adapter.go` | err, PostgresReconciliationRepositoryAdapter, ctx, resolutionAction, row, ... |
| `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go` | k, policy, SavePolicy, ctx |
| `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go` | err, policy, now, ctx, extID, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.schema.go` | publicID, ValidateSagaPublicID |
| `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | err, isAmbiguous, ClassifyStepResult |
| `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go` | CreateSaga, instance, ctx |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_rules_test.go` | succ, fail, TestRules_ClassifyStepResult, t, ambig |
| `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.types.go` | ExternalID, ID, PublicID, ScheduleID, LogicalOccurrenceAt, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go` | scheduleID, result, ListDueSchedules, ctx, key, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.postgres.repository.adapter.go` | err, ctx, limit, row, nextOccurrence, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/ports/scheduled-execution.repository.port.go` | ScheduledExecutionRepositoryPort |
| `distributed-transaction-engine/src/features/sequential-execution/domain/rules/sequential-execution.rules.go` | DetermineNextPhaseOnFailure, pivotReached |
| `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | cp, key, exists, entry, CreateSequentialSaga, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.schema.go` | input, err, ValidateUpdateSagaQuotaCounterInput |
| `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.types.go` | CreatedAt, TenantID, ActiveSagaCount, UpdateSagaQuotaCounterInput, Version, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go` | CreateSagaSlotReservation, input, record, record, tenantID, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quota.service.go` | span, input, spanCtx, err, UpdateSagaQuotaCounter, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go` | Message, StepID, State, Attempts, Sequence, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/machines/transaction-query-api.machine.go` | IsExportTerminal, status |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | IsCompensationState, state |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | internal, business, known, MapInternalToBusinessStatus |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | publicID, IsValidTransactionPublicID |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/workflows/transaction-query-api.export.workflow.go` | ExportGenerationSteps |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | ok, fields, ctx, watermarks, CreateExportChunk, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go` | plan, ctx, FindSearchWatermark, CompileSearchListQuery |
| `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.service.go` | seq, err, swallowedErr1, ctx, record, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/service/transaction-state-machine.service.go` | ctx, sagaID, GetAuditLogs, tenantID |
| `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go` | WorkerID, Reason, EventID, TenantID, TenantID, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | err, topic, EnsureKafkaTopic, conn, brokerHost, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go` | input, input, ok, ConfirmPublished, ok, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go` | latest, exists, key, entityID, ctx, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/ports/workflow-versioning.repository.port.go` | WorkflowVersioningRepositoryPort |
| `distributed-transaction-engine/src/infra/observability/goroutine.go` | errPointer, currentContext, spanCtx, name, attributes, ... |
| `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go` | positive, err, rulesSet, span, serviceSpan, ... |
| `event-driven-platform/src/features/event-ordering-protection/domain/machines/event-ordering-protection.machine.go` | to, TransitionHeldKeyState, HeldKeyState, from |
| `event-driven-platform/src/features/eventual-consistency-monitoring/infrastructure/ports/eventual-consistency-monitoring.repository.port.go` | ConsistencyRepositoryPort |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_service_test.go` | RegisterSilence, RecordDriftIncident, GetActiveDriftIncidents, GetWatermarksByView, checkRuns, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_analysis.adapter.go` | err, SetForcedError |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_dr_guard.adapter.go` | SetForcedError, err |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_orchestrator.adapter.go` | SetForcedError, err |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fake_traffic.adapter.go` | SetForcedError, err |
| `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go` | rawToken, jti, introspectFn, queueLatency, ctx, ... |
| `internal-developer-platform/src/infra/observability/instrument/span.go` | ok, u, asOriginError, o, err, ... |

## Connected Communities

- **infrastructure/adapters +64 dirs** (46 cross-edges)
- **. +41 dirs** (40 cross-edges)
- **infra/observability +45 dirs** (30 cross-edges)
- **infra/observability +177 dirs** (27 cross-edges)
- **v1/handlers +101 dirs** (26 cross-edges)
- **workflow-definitions/tests +53 dirs** (24 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (20 cross-edges)
- **infra/observability +86 dirs** (15 cross-edges)
- **infrastructure/adapters +10 dirs** (12 cross-edges)
- **domain/rules +73 dirs** (6 cross-edges)
- **dead-letter-queue/tests +68 dirs** (5 cross-edges)
- **infra/observability · TestTracedPostgresSpans** (5 cross-edges)
- **infrastructure/adapters +37 dirs** (4 cross-edges)
- **infrastructure/adapters +26 dirs** (3 cross-edges)
- **domain/machines +2 dirs** (2 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (2 cross-edges)
- **v1/handlers +47 dirs** (2 cross-edges)
- **transactional-outbox/tests +40 dirs** (1 cross-edges)
- **clients/gateway +22 dirs** (1 cross-edges)
- **infra/observability +3 dirs** (1 cross-edges)
- **infrastructure/adapters +39 dirs** (1 cross-edges)
- **infra/observability +1 dirs · TestTrace_RejectedRequestExplai…** (1 cross-edges)
- **infra/observability · newLayerSpan** (1 cross-edges)
- **v1/handlers +59 dirs** (1 cross-edges)
- **infrastructure/adapters +28 dirs** (1 cross-edges)
- **infra/chassis +6 dirs** (1 cross-edges)
- **features/tenant-isolation · TestTenantStatusMachineEveryPair** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-569")
explore(operation:"context", task:"understand infrastructure/adapters +68 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
