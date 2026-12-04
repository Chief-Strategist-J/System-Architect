---
name: gortex-infra-observability-45-dirs
description: "Work in the infra/observability +45 dirs area — 1601 symbols across 57 files (68% cohesion)"
---

# infra/observability +45 dirs

1601 symbols | 57 files | 68% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/api/rest/v1/handlers/crash-recovery.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/saga-orchestration.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/transaction-state-machine.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/workflow-definitions.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/routers/crash-recovery.router.go`
- `distributed-transaction-engine/src/api/rest/v1/routers/saga-orchestration.router.go`
- `distributed-transaction-engine/src/api/rest/v1/routers/transaction-state-machine.router.go`
- `distributed-transaction-engine/src/features/audit-trail/service/audit-trail.service.go`
- `distributed-transaction-engine/src/features/compensation-retry/service/compensation-retry.service.go`
- `distributed-transaction-engine/src/features/crash-recovery/contracts/crash-recovery.types.go`
- `distributed-transaction-engine/src/features/crash-recovery/service/crash-recovery.service.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/service/dead-letter-queue.service.go`
- `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `distributed-transaction-engine/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `distributed-transaction-engine/src/features/fencing-tokens/service/fencing-tokens.service.go`
- `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.schema.go`
- `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.types.go`
- `distributed-transaction-engine/src/features/idempotency-keys/service/idempotency-keys.service.go`
- `distributed-transaction-engine/src/features/idempotency-keys/tests/idempotency-keys.integration_test.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/service/inbox-deduplication.pruner.service.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.conflict-response_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.types.go`
- `distributed-transaction-engine/src/features/parallel-execution/service/parallel-execution.service.go`
- `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.tracing_test.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/service/reconciliation-engine.service.go`
- `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go`
- `distributed-transaction-engine/src/features/saga-orchestration/service/saga-poller.service.go`
- `distributed-transaction-engine/src/features/scheduled-execution/service/scheduled-execution.service.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/contracts/transaction-state-machine.types.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/service/transaction-state-machine.service.go`
- `distributed-transaction-engine/src/features/transactional-outbox/service/outbox.service.go`
- `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.types.go`
- `distributed-transaction-engine/src/features/workflow-definitions/service/workflow-definitions.service.go`
- `distributed-transaction-engine/src/infra/auth/middleware.go`
- `distributed-transaction-engine/src/infra/observability/layers.go`
- `distributed-transaction-engine/src/infra/observability/logger.go`
- `distributed-transaction-engine/src/infra/observability/middleware.go`
- `distributed-transaction-engine/src/infra/observability/observability_test.go`
- `distributed-transaction-engine/src/infra/observability/tracer.go`
- `event-driven-platform/src/features/audit-trail/contracts/audit-trail.types.go`
- `event-driven-platform/src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go`
- `event-driven-platform/src/features/audit-trail/infrastructure/ports/audit-trail.repository.port.go`
- `event-driven-platform/src/features/audit-trail/service/audit-trail.service.go`
- `event-driven-platform/src/features/encryption/contracts/encryption.types.go`
- `event-driven-platform/src/features/encryption/infrastructure/adapters/encryption.postgres.repository.adapter.go`
- `event-driven-platform/src/features/encryption/infrastructure/ports/encryption.repository.port.go`
- `event-driven-platform/src/features/encryption/service/encryption.service.go`
- `event-driven-platform/src/features/replay-mechanism/tests/replay_test.go`
- `internal-developer-platform/cpp-modules/src/shared/errors/application_error.hpp`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/ports/role-based-access-control.repository.port.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | NewTicker, WithCancelCause, context, Unix |
| `distributed-transaction-engine/src/api/rest/v1/handlers/crash-recovery.handler.go` | w, ctx, GetOrphans, start, writeFailure, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/saga-orchestration.handler.go` | start, corrID, span, offset, reqID, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/transaction-state-machine.handler.go` | input, traceparent, reqID, ctx, service, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/workflow-definitions.handler.go` | WorkflowDefinitionsHandler, err, def, tenantID, ctx, ... |
| `distributed-transaction-engine/src/api/rest/v1/routers/crash-recovery.router.go` | NewCrashRecoveryRouter, h, RegisterRoutes, closure@34, mux, ... |
| `distributed-transaction-engine/src/api/rest/v1/routers/saga-orchestration.router.go` | closure@38, RegisterRoutes, closure@27, SagaRouter, mux, ... |
| `distributed-transaction-engine/src/api/rest/v1/routers/transaction-state-machine.router.go` | closure@27, RegisterRoutes, h, NewTransactionStateMachineRouter, closure@18, ... |
| `distributed-transaction-engine/src/features/audit-trail/service/audit-trail.service.go` | inputQuery, ctx, ctx, query, closure@341, ... |
| `distributed-transaction-engine/src/features/compensation-retry/service/compensation-retry.service.go` | nextRetry, closure@213, recordID, tenantID, stepType, ... |
| `distributed-transaction-engine/src/features/crash-recovery/contracts/crash-recovery.types.go` | CurrentState, WorkflowVersion, OrphanCandidate, ID, SpecHash, ... |
| `distributed-transaction-engine/src/features/crash-recovery/service/crash-recovery.service.go` | err, limit, takeoverRes, err, CrashRecoveryService, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | TenantID, Currency, EvidenceRef, CorrelationID, AttemptID, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | recKey, AdmitAtomic, now, outboxPayload, ctx, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/service/dead-letter-queue.service.go` | verifyReplayIdempotency, machine, span, tenantID, sagaState, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go` | TenantID, StepName, LinkType, SpanID, TraceID, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/service/distributed-tracing.service.go` | closure@191, ctx, ctx, tenantID, span, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/service/fencing-tokens.service.go` | ctx, ctx, ctx, ctx, ReleaseLease, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.schema.go` | itemBytes, valBytes, s, err, i, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.types.go` | Headers, Body, ResponseSnapshot, StatusCode |
| `distributed-transaction-engine/src/features/idempotency-keys/service/idempotency-keys.service.go` | ctx, tracer, tenantID, ctx, logger, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/tests/idempotency-keys.integration_test.go` | operationID, userBobInput, err, corrID, err, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/service/inbox-deduplication.pruner.service.go` | Run, service, deleted, interval, InboxPruner, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go` | CurrentEpoch, ErrorMessage, CurrentVersion, CurrentState, Cause, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go` | saga, inputKey, ctx, ExecuteCAS, input, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.conflict-response_test.go` | alwaysConflictingRepository, ExecuteCAS, MemoryOCCRepositoryAdapter |
| `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.types.go` | Branches, ParallelGroupInstance, CreatedAt, QuorumCount, FailedBranches, ... |
| `distributed-transaction-engine/src/features/parallel-execution/service/parallel-execution.service.go` | err, err, bID, tracer, dec, ... |
| `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.tracing_test.go` | port, TestParallelExecution_EndToEndTracingAndRealDB, tracer, groupID, err, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/service/reconciliation-engine.service.go` | closure@106, err, input, span, rules, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/service/saga-orchestration.service.go` | publicID, deadline, conflictErr, span, err, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/service/saga-poller.service.go` | err, instance, execErr, PollAndExecuteNext, ctx |
| `distributed-transaction-engine/src/features/scheduled-execution/service/scheduled-execution.service.go` | ctx, input, sch, err, CreateSchedule, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | key, UpdateTransactionProjection, row, ctx, record |
| `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go` | spanCtx, prepared, err, limit, keyset, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/contracts/transaction-state-machine.types.go` | Source, TenantID, ExternalID, FencingToken, Version, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/service/transaction-state-machine.service.go` | now, InitializeState, err, err, sagaID, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/service/outbox.service.go` | closure@147, tenantID, span, eventID, GetOutboxEvent, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.types.go` | WorkflowDefinitionResponse, Error, ContractsError, StatusCode, Success, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/service/workflow-definitions.service.go` | span, specHash, err, ctx, err, ... |
| `distributed-transaction-engine/src/infra/auth/middleware.go` | code, principal, authenticate, denied, err, ... |
| `distributed-transaction-engine/src/infra/observability/layers.go` | err, RecordError, err, options |
| `distributed-transaction-engine/src/infra/observability/logger.go` | ep, service, ctx, Warn, ep, ... |
| `distributed-transaction-engine/src/infra/observability/middleware.go` | r, r, finishRootSpan, handlePanic, onEnvelope, ... |
| `distributed-transaction-engine/src/infra/observability/observability_test.go` | buf, entry, logger, t, err, ... |
| `distributed-transaction-engine/src/infra/observability/tracer.go` | StartSpan, spanName, attrs, ctx |
| `event-driven-platform/src/features/audit-trail/contracts/audit-trail.types.go` | AnchorSignature, Status, VerifyChainInput, ShardID, VerifyChainOutput, ... |
| `event-driven-platform/src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go` | ctx, AppendCheckpoint, err, span, ctx, ... |
| `event-driven-platform/src/features/audit-trail/infrastructure/ports/audit-trail.repository.port.go` | AuditTrailRepositoryPort |
| `event-driven-platform/src/features/audit-trail/service/audit-trail.service.go` | ctx, startSeq, seqNum, latestCP, currentPrevHash, ... |
| `event-driven-platform/src/features/encryption/contracts/encryption.types.go` | DecryptFieldOutput, CryptoShreddingRecord, DEKPublicID, Reason, KeyVersion, ... |
| `event-driven-platform/src/features/encryption/infrastructure/adapters/encryption.postgres.repository.adapter.go` | pubID, span, tenantID, span, tracer, ... |
| `event-driven-platform/src/features/encryption/infrastructure/ports/encryption.repository.port.go` | EncryptionRepositoryPort |
| `event-driven-platform/src/features/encryption/service/encryption.service.go` | payloadMap, cachedDEKPair, headers, ok, err, ... |
| `event-driven-platform/src/features/replay-mechanism/tests/replay_test.go` | TestRuleGenerateReplayConsumerGroup, grp, now, t, expected |
| `internal-developer-platform/cpp-modules/src/shared/errors/application_error.hpp` | statusCode, ApplicationError, ApplicationError, what, code |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/ports/role-based-access-control.repository.port.go` | UnitOfWorkPort |

## Entry Points

- `distributed-transaction-engine/src/features/transaction-state-machine/service/transaction-state-machine.service.go::TransactionStateMachineService.TransitionState`

## Connected Communities

- **v1/handlers +101 dirs** (160 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (42 cross-edges)
- **v1/handlers +59 dirs** (41 cross-edges)
- **dead-letter-queue/tests +68 dirs** (40 cross-edges)
- **infra/observability +86 dirs** (34 cross-edges)
- **workflow-definitions/tests +53 dirs** (32 cross-edges)
- **infra/observability +177 dirs** (30 cross-edges)
- **infrastructure/adapters +26 dirs** (26 cross-edges)
- **v1/handlers +47 dirs** (12 cross-edges)
- **infra/config +49 dirs** (12 cross-edges)
- **infrastructure/adapters +68 dirs** (12 cross-edges)
- **domain/rules +73 dirs** (11 cross-edges)
- **infrastructure/adapters +10 dirs** (9 cross-edges)
- **infrastructure/adapters +23 dirs** (8 cross-edges)
- **cmd/idp +4 dirs** (7 cross-edges)
- **. +41 dirs** (7 cross-edges)
- **infrastructure/adapters +64 dirs** (6 cross-edges)
- **infrastructure/adapters +37 dirs** (5 cross-edges)
- **infrastructure/adapters +39 dirs** (4 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (4 cross-edges)
- **infra/observability · forwardToOtel** (4 cross-edges)
- **features/idempotency-keys · Ingest** (4 cross-edges)
- **infra/config +14 dirs** (4 cross-edges)
- **infra/observability +25 dirs · SetStatus** (3 cross-edges)
- **transactional-outbox/tests +40 dirs** (3 cross-edges)
- **infra/observability · TraceValue** (2 cross-edges)
- **features/dead-letter-queue · TestMachine_Transitions** (2 cross-edges)
- **v1/handlers +11 dirs** (2 cross-edges)
- **features/dead-letter-queue · TestScenario_OverrideNeedsAnExa…** (2 cross-edges)
- **shared/middleware +10 dirs** (2 cross-edges)
- **clients/kms +13 dirs** (2 cross-edges)
- **features/dead-letter-queue · TestRules_EvaluateReplaySafety** (2 cross-edges)
- **features/reconciliation-engine · EvaluateReconciliationInput** (1 cross-edges)
- **features/crash-recovery · TestStepReconciliationClassific…** (1 cross-edges)
- **rest/v1 +20 dirs** (1 cross-edges)
- **features/dead-letter-queue · EvaluateReplayIdempotency** (1 cross-edges)
- **infra/auth · TestVerifier_RejectsAttackTokens** (1 cross-edges)
- **infra/observability +3 dirs** (1 cross-edges)
- **. +1 dirs · bodyTenantMismatch** (1 cross-edges)
- **features/inbox-deduplication · PruneExpired** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **domain/rules +51 dirs** (1 cross-edges)
- **features/parallel-execution · ParallelExecutionServiceDeps** (1 cross-edges)
- **infra/observability · TestTracedPostgresSpans** (1 cross-edges)
- **features/parallel-execution · NewPostgresAdapter** (1 cross-edges)
- **features/parallel-execution · TestParallelExecutionMachine_Jo…** (1 cross-edges)
- **infrastructure/adapters +28 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-555")
explore(operation:"context", task:"understand infra/observability +45 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"distributed-transaction-engine/src/features/transaction-state-machine/service/transaction-state-machine.service.go::TransactionStateMachineService.TransitionState"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
