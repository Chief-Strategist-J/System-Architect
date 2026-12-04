---
name: gortex-41-dirs
description: "Work in the . +41 dirs area — 1132 symbols across 42 files (69% cohesion)"
---

# . +41 dirs

1132 symbols | 42 files | 69% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go`
- `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/crash-recovery/infrastructure/ports/crash-recovery.repository.port.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/ports/dead-letter-queue.repository.port.go`
- `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.types.go`
- `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.types.go`
- `distributed-transaction-engine/src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/idempotency-keys/infrastructure/ports/idempotency-keys.repository.port.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/circuit_breaker.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_resilience_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/index.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/transaction-query-api/index.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/ports/transaction-query-api.repository.port.go`
- `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.types.go`
- `distributed-transaction-engine/src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/workflow-versioning/contracts/workflow-versioning.types.go`
- `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/infra/database/migrator.go`
- `distributed-transaction-engine/src/infra/observability/sqltrace.go`
- `distributed-transaction-engine/src/shared/errors/application.error.go`
- `event-driven-platform/src/infra/database/migrator.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/ports/environment-management.registry.ports.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.approval.adapter.go`
- `internal-developer-platform/src/infra/db/db.pool.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Parse, Valid |
| `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go` | RawRecord, CorrelationID, ActorIP, ExternalID, CreatedAt, ... |
| `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go` | results, err, reasonStr, record, ids, ... |
| `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go` | ctx, err, compensatedSteps, CreateCompensationPlanAtomic, tenantID, ... |
| `distributed-transaction-engine/src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go` | db, tenantID, tenantID, t, err, ... |
| `distributed-transaction-engine/src/features/crash-recovery/infrastructure/ports/crash-recovery.repository.port.go` | CrashRecoveryRepositoryPort |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go` | businessDeadline, id, outboxPayload, disposition, GetRecordByID, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/ports/dead-letter-queue.repository.port.go` | RepositoryPort |
| `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | record, ctx, err, record, err, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.types.go` | HolderID, ID, PublicID, ViolationType, ID, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.postgres.repository.adapter.go` | err, ctx, tenantID, resourceID, epoch, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.types.go` | IdempotencyState |
| `distributed-transaction-engine/src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go` | ctx, err, ctx, leaseUntil, now, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/infrastructure/ports/idempotency-keys.repository.port.go` | RepositoryPort |
| `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go` | err, msg, rows, payloadBytes, ctx, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go` | ctx, err, s, tenantScope, err, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go` | outboxID, tx, diagVersion, err, currentState, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/circuit_breaker.go` | GetState, AcquirePermission, b, threshold, maxBulkhead, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go` | rowsAffected, t, parseErr, tenantID, tenantID, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_resilience_test.go` | err, TestSagaService_CircuitBreakerBlocksCascadingFailures, err, cb, err, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/index.go` | NewSystemRuntimeAdapter |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go` | err, NewID, id, SystemRuntimeAdapter, NewSystemRuntimeAdapter |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go` | IDGeneratorPort, ClockPort |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | fixture, err, ctx, err, err, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/index.go` | NewSystemRuntimeAdapter, keys |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go` | Decrypt, NewID, ciphertext, keys, size, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/ports/transaction-query-api.repository.port.go` | IDGeneratorPort, BlindIndexPort, ClockPort, TokenSignerPort |
| `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go` | Topic, TenantID, BatchLimit, ClaimOutboxEventsInput, WorkerID, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go` | payloadBytes, affected, ListRelayTargets, eventIDs, ctx, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.postgres.integration_test.go` | err, err, appErr, tx, duplicateErr, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.types.go` | PublicID, UpdatedAt, CorrelationID, Version, WorkflowDefinitionInstance, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.postgres.repository.adapter.go` | updatedAtStr, err, ctx, depJSON, err, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/contracts/workflow-versioning.types.go` | CohortBucket, WorkflowBundleRecord, ID, EntityID, VersionTag, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.postgres.repository.adapter.go` | rows, row, err, ctx, ctx, ... |
| `distributed-transaction-engine/src/infra/database/migrator.go` | err, ctx, applyMigration, err, tx, ... |
| `distributed-transaction-engine/src/infra/observability/sqltrace.go` | tx, ctx, err, base, ctx, ... |
| `distributed-transaction-engine/src/shared/errors/application.error.go` | message, NewInternalError |
| `event-driven-platform/src/infra/database/migrator.go` | err, entry, ctx, createTableQuery, err, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.adapter.go` | SystemClock |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/ports/environment-management.registry.ports.go` | ClockPort |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.approval.adapter.go` | maxPeriodBudget, approvalID, ctx, VerifyAndConsumeApproval, expectedPlan, ... |
| `internal-developer-platform/src/infra/db/db.pool.go` | BeginFeatureTx, tx, execErr, db, stmt, ... |

## Connected Communities

- **infrastructure/adapters +68 dirs** (75 cross-edges)
- **infra/observability +177 dirs** (44 cross-edges)
- **v1/handlers +101 dirs** (33 cross-edges)
- **v1/handlers +59 dirs** (29 cross-edges)
- **infrastructure/adapters +26 dirs** (23 cross-edges)
- **dead-letter-queue/tests +68 dirs** (21 cross-edges)
- **infra/observability +86 dirs** (18 cross-edges)
- **infrastructure/adapters +10 dirs** (16 cross-edges)
- **infrastructure/adapters +64 dirs** (15 cross-edges)
- **infra/observability +45 dirs** (11 cross-edges)
- **domain/rules +73 dirs** (7 cross-edges)
- **workflow-definitions/tests +53 dirs** (7 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (6 cross-edges)
- **infrastructure/adapters +37 dirs** (5 cross-edges)
- **infra/database +15 dirs** (5 cross-edges)
- **transactional-outbox/tests +40 dirs** (4 cross-edges)
- **features/workflow-versioning · Transition** (2 cross-edges)
- **clients/gateway +22 dirs** (2 cross-edges)
- **domain/rules +51 dirs** (2 cross-edges)
- **infra/config +49 dirs** (2 cross-edges)
- **transactional-outbox/tests · TestPostgresOutbox_PartitionKey… · outbox.postgres.integration_test (34)** (2 cross-edges)
- **clients/kms +13 dirs** (2 cross-edges)
- **domain/machines +2 dirs** (1 cross-edges)
- **tests/chaos +3 dirs** (1 cross-edges)
- **infra/observability · ExecContext** (1 cross-edges)
- **infrastructure/adapters +6 dirs** (1 cross-edges)
- **features · TestEvaluateMessageTenantPartit…** (1 cross-edges)
- **audit-trail/contracts +3 dirs** (1 cross-edges)
- **infrastructure/adapters +11 dirs** (1 cross-edges)
- **tenant-isolation/tests** (1 cross-edges)
- **features/idempotency-keys · TestRules_EvaluateExistingRecord** (1 cross-edges)
- **internal/contracts +14 dirs** (1 cross-edges)
- **shared/middleware +10 dirs** (1 cross-edges)
- **infra/db** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-566")
explore(operation:"context", task:"understand . +41 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
