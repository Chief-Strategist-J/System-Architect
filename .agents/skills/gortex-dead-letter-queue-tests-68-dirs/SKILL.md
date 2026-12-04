---
name: gortex-dead-letter-queue-tests-68-dirs
description: "Work in the dead-letter-queue/tests +68 dirs area — 1779 symbols across 85 files (69% cohesion)"
---

# dead-letter-queue/tests +68 dirs

1779 symbols | 85 files | 69% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/api/rest/v1/handlers/audit-trail.handler.go`
- `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go`
- `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `distributed-transaction-engine/src/features/audit-trail/index.go`
- `distributed-transaction-engine/src/features/audit-trail/service/audit-trail.service.go`
- `distributed-transaction-engine/src/features/audit-trail/tests/integration_test.go`
- `distributed-transaction-engine/src/features/audit-trail/tests/tracing_test.go`
- `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `distributed-transaction-engine/src/features/authentication-authorization/service/authentication-authorization.service.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/domain/machines/dead-letter-queue.machine.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/domain/rules/dead-letter-queue.rules.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/service/dead-letter-queue.service.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.integration_test.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.rules_test.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.schema_test.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.tracing_test.go`
- `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `distributed-transaction-engine/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `distributed-transaction-engine/src/features/manual-intervention/service/manual-intervention.service.go`
- `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `distributed-transaction-engine/src/features/operational-dashboard/service/operational-dashboard.service.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/service/reconciliation-engine.service.go`
- `distributed-transaction-engine/src/features/saga-orchestration/index.go`
- `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.types.go`
- `distributed-transaction-engine/src/features/scheduled-execution/domain/rules/scheduled-execution.rules.go`
- `distributed-transaction-engine/src/features/scheduled-execution/service/scheduled-execution.service.go`
- `distributed-transaction-engine/src/features/scheduled-execution/tests/scheduled-execution.rules_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.rules_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.schema_test.go`
- `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.kafka.integration_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.scenario_test.go`
- `distributed-transaction-engine/src/features/workflow-versioning/service/workflow-versioning.service.go`
- `event-driven-platform/src/features/audit-trail/tests/audit_trail_integration_test.go`
- `event-driven-platform/src/features/cqrs/contracts/cqrs.schema.go`
- `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go`
- `event-driven-platform/src/features/cqrs/service/cqrs.service.go`
- `event-driven-platform/src/features/cqrs/tests/cqrs_integration_test.go`
- `event-driven-platform/src/features/cqrs/tests/cqrs_unit_test.go`
- `event-driven-platform/src/features/distributed-tracing/contracts/distributed-tracing.schema.go`
- `event-driven-platform/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `event-driven-platform/src/features/distributed-tracing/index.go`
- `event-driven-platform/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_integration_test.go`
- `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_unit_test.go`
- `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.schema.go`
- `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.types.go`
- `event-driven-platform/src/features/domain-event-design/infrastructure/adapters/domain-event-design.postgres.repository.adapter.go`
- `event-driven-platform/src/features/domain-event-design/service/domain-event-design.service.go`
- `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_unit_test.go`
- `event-driven-platform/src/features/event-driven-communication/contracts/event-driven-communication.schema.go`
- `event-driven-platform/src/features/event-driven-communication/domain/rules/event-driven-communication.rules.go`
- `event-driven-platform/src/features/event-driven-communication/index.go`
- `event-driven-platform/src/features/event-driven-communication/infrastructure/adapters/event-driven-communication.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-driven-communication/service/event-driven-communication.service.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_integration_test.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go`
- `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.schema.go`
- `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.types.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.schema.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/service/eventual-consistency-monitoring.service.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go`
- `event-driven-platform/src/features/materialized-views/infrastructure/adapters/materialized-views.postgres.repository.adapter.go`
- `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_integration_test.go`
- `event-driven-platform/src/features/partitioning-strategy/tests/partition_integration_test.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go`
- `event-driven-platform/src/features/schema-evolution/index.go`
- `event-driven-platform/src/features/schema-evolution/infrastructure/adapters/schema-evolution.postgres.repository.adapter.go`
- `event-driven-platform/src/features/schema-evolution/service/schema-evolution.service.go`
- `event-driven-platform/src/features/schema-evolution/tests/schema_evolution_integration_test.go`
- `event-driven-platform/src/shared/utils/utils_test.go`
- `external-call::dep:github.com/google/uuid`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | ReplaceAll, Repeat |
| `distributed-transaction-engine/src/api/rest/v1/handlers/audit-trail.handler.go` | err, cid, cloned, enrichCaptureCommand, cmd, ... |
| `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go` | SegmentID, ActorIP, Payload, EventsChained, TenantID, ... |
| `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go` | tenantID, segmentID, seed, ComputeGenesisHash, mac, ... |
| `distributed-transaction-engine/src/features/audit-trail/index.go` | NewMemoryRepository |
| `distributed-transaction-engine/src/features/audit-trail/service/audit-trail.service.go` | prevHash, inputCmd, tail, err, ProcessChainerBatch, ... |
| `distributed-transaction-engine/src/features/audit-trail/tests/integration_test.go` | batchRes2, secretKey, err, err, err, ... |
| `distributed-transaction-engine/src/features/audit-trail/tests/tracing_test.go` | secret, TestAuditTrail_TracingSpans, err, segmentID, err, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.types.go` | ExpiresAt, PublicID, RegisterServiceIdentityCommand, SPIFFEID, SecretKey, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/service/authentication-authorization.service.go` | err, closure@341, ctx, span, closure@393, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go` | input |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | TenantID, FailureClass, ActorID, CorrelationID, OutcomeClass, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/domain/machines/dead-letter-queue.machine.go` | DeadLetterMachine, NewDeadLetterMachine |
| `distributed-transaction-engine/src/features/dead-letter-queue/domain/rules/dead-letter-queue.rules.go` | threshold, threshold, failureClass, IsSystemicBurst, recentCount, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | OutboxEvents |
| `distributed-transaction-engine/src/features/dead-letter-queue/service/dead-letter-queue.service.go` | ctx, Tracer, rec, Ledger, span, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.integration_test.go` | tenantID, i, writtenOff, repo, fp, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.rules_test.go` | t, TestRules_IsSystemicBurst, admissible, t, r, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go` | svc, newReplayFixture, bare, state, TestScenario_ServiceWithoutALedgerKeepsTheOriginalBehaviour, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.schema_test.go` | svc, err, admitAndCapturePayload, repo, t |
| `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.tracing_test.go` | svc, fetched, record, ctx, err, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.types.go` | Status, ID, TargetValue, ExternalID, DeepSessionRecord, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/service/distributed-tracing.service.go` | cmd, tracer, span, inputCmd, err, ... |
| `distributed-transaction-engine/src/features/manual-intervention/service/manual-intervention.service.go` | nextState, externalID, input, buildAuditRecord, publicID, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go` | Data, Details, ID, DataAgeMs, Tiles, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/service/operational-dashboard.service.go` | pubPreviewID, pubAuditID, auditID, ctx, now, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go` | tenant, db, sagaID, err, seedSaga, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/service/reconciliation-engine.service.go` | rawUUID, input, publicID, externalID, buildAnomalyRecord, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/index.go` | StepState |
| `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.types.go` | FrozenPayload, OccurrenceID, CreatedAt, Source, Reason, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/domain/rules/scheduled-execution.rules.go` | loc, loc, schedule, nextLocal, from, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/service/scheduled-execution.service.go` | err, handleExpiredOccurrence, occ, first, logicalTime, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/tests/scheduled-execution.rules_test.go` | sch, t, next, start, r, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | appSvc, insertEvent, TestPostgresNegativeConstraintMatrix, ctx, digest, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.rules_test.go` | TestValidateWebhookEndpoint, err, tc, t, cases |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.schema_test.go` | cases, tc, err, TestValidateTenantIDBoundaries, t |
| `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go` | principal, tc, record, tenant, svc, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.kafka.integration_test.go` | sagaID, debugEvent, t, db, repo, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.scenario_test.go` | err, total, otherSaga, t, other, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/service/workflow-versioning.service.go` | bundleID, buildCohortRecord, bucket, query |
| `event-driven-platform/src/features/audit-trail/tests/audit_trail_integration_test.go` | db, ctx, spans, repo, closure@140, ... |
| `event-driven-platform/src/features/cqrs/contracts/cqrs.schema.go` | NormalizeRegisterSigningKeyInput, err, in |
| `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go` | ExpiresAt, DispatchCommandOutput, SourceService, ResponsePayload, AggregateID, ... |
| `event-driven-platform/src/features/cqrs/service/cqrs.service.go` | corrUUID, pubID, CQRSService, newVersion, cmdPubID, ... |
| `event-driven-platform/src/features/cqrs/tests/cqrs_integration_test.go` | closure@140, tp, spans, TestCQRS_TracingCompliance, tenantID, ... |
| `event-driven-platform/src/features/cqrs/tests/cqrs_unit_test.go` | in, err, TestNormalizeRegisterSigningKeyInput_ShortSecret, t |
| `event-driven-platform/src/features/distributed-tracing/contracts/distributed-tracing.schema.go` | CorrelationID, TenantID, HopSource, HopType, CorrelationID, ... |
| `event-driven-platform/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | FormatW3CTraceparent, ctx, flags, flags |
| `event-driven-platform/src/features/distributed-tracing/index.go` | db, NewService, repo |
| `event-driven-platform/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | db, NewPostgresDistributedTracingAdapter |
| `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go` | corrUUID, ctx, NewDistributedTracingService, corrUUID, err, ... |
| `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_integration_test.go` | ctx, err, tenantID, covRes, TestDistributedTracing_PostgresLifecycle, ... |
| `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_unit_test.go` | t, closure@196, name, c, err, ... |
| `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.schema.go` | EventType, SourceService, TenantID, Visibility, PIIClassification, ... |
| `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.types.go` | UpdatedAt, PIIClassification, SchemaFingerprint, OwningAggregate, EventCatalogEntry, ... |
| `event-driven-platform/src/features/domain-event-design/infrastructure/adapters/domain-event-design.postgres.repository.adapter.go` | span, err, tr, UpsertTransactionGroup, res, ... |
| `event-driven-platform/src/features/domain-event-design/service/domain-event-design.service.go` | corrUUID, err, parsed, err, ctx, ... |
| `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_unit_test.go` | ok, GetCatalogEntry, entry, eventType |
| `event-driven-platform/src/features/event-driven-communication/contracts/event-driven-communication.schema.go` | StartSagaResult, StepIndex, SourceService, Compensation, SourceService, ... |
| `event-driven-platform/src/features/event-driven-communication/domain/rules/event-driven-communication.rules.go` | current, stepState, ClassifyLateReply |
| `event-driven-platform/src/features/event-driven-communication/index.go` | repo, db, NewService |
| `event-driven-platform/src/features/event-driven-communication/infrastructure/adapters/event-driven-communication.postgres.repository.adapter.go` | db, NewPostgresEventCommunicationAdapter |
| `event-driven-platform/src/features/event-driven-communication/service/event-driven-communication.service.go` | err, repo, parsed, inst, pubID, ... |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_integration_test.go` | db, repo, sagaName, ctx, stepRes, ... |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go` | err, startRes, repo, TestSagaServiceLifecycle, defCmd, ... |
| `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.schema.go` | input |
| `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.types.go` | RegisterSchemaInput, Schema, TenantID, ID, Subject, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.schema.go` | err, in, NormalizeRunCheckSweepInput, err, in, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go` | ObserveWatermarkInput, CanaryProbeOutput, ExternalID, Payload, CheckRunRecord, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/service/eventual-consistency-monitoring.service.go` | ConsistencyService, err, pubID, in, corrUUID, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go` | closure@71, db, tenantID, ctx, TestECM_PhysicalCheckConstraints, ... |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go` | HeldReason, SourceStore, TargetShadowTable, Payload, ID, ... |
| `event-driven-platform/src/features/materialized-views/infrastructure/adapters/materialized-views.postgres.repository.adapter.go` | ctx, contrib, ctx, err, QuarantineHeldEvent, ... |
| `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go` | ctx, evaluation, err, delta, now, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_integration_test.go` | regIn, ctx, eval, closure@70, rebuildLog, ... |
| `event-driven-platform/src/features/partitioning-strategy/tests/partition_integration_test.go` | rec, top, cancel, TestPartitionIntegration_PostgresLifecycle, ctx, ... |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go` | ConsumerGroup, OccurredAt, PublicID, TenantID, ExternalID, ... |
| `event-driven-platform/src/features/schema-evolution/index.go` | repo, db, NewPostgresSchemaEvolutionRepositoryAdapter, db, SchemaEvolutionService, ... |
| `event-driven-platform/src/features/schema-evolution/infrastructure/adapters/schema-evolution.postgres.repository.adapter.go` | db, NewPostgresSchemaEvolutionRepositoryAdapter |
| `event-driven-platform/src/features/schema-evolution/service/schema-evolution.service.go` | lineage, ctx, NewSchemaEvolutionService, span, RegisterSchema, ... |
| `event-driven-platform/src/features/schema-evolution/tests/schema_evolution_integration_test.go` | err, closure@125, db, svc, ctx, ... |
| `event-driven-platform/src/shared/utils/utils_test.go` | err, err, t, parsed, val, ... |
| `external-call::dep:github.com/google/uuid` | github.com/google/uuid |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.postgres.repository.adapter.go` | resolveCorrelationID, correlationID, err |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go` | err, correlationID, deriveCorrelationID |

## Connected Communities

- **v1/handlers +101 dirs** (126 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (114 cross-edges)
- **infra/observability +45 dirs** (89 cross-edges)
- **v1/handlers +59 dirs** (87 cross-edges)
- **workflow-definitions/tests +53 dirs** (50 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (46 cross-edges)
- **infrastructure/adapters +37 dirs** (40 cross-edges)
- **infra/observability +177 dirs** (40 cross-edges)
- **infra/observability +86 dirs** (24 cross-edges)
- **domain/rules +73 dirs** (23 cross-edges)
- **infra/config +49 dirs** (21 cross-edges)
- **infra/observability +25 dirs · SetStatus** (21 cross-edges)
- **infrastructure/adapters +26 dirs** (16 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (12 cross-edges)
- **infrastructure/adapters +68 dirs** (11 cross-edges)
- **clients/gateway +22 dirs** (9 cross-edges)
- **. +41 dirs** (9 cross-edges)
- **v1/handlers +47 dirs** (8 cross-edges)
- **infrastructure/adapters +64 dirs** (6 cross-edges)
- **infrastructure/adapters +39 dirs** (5 cross-edges)
- **domain/rules +51 dirs** (4 cross-edges)
- **infrastructure/adapters +23 dirs** (4 cross-edges)
- **tenant-isolation/tests** (3 cross-edges)
- **infra/config +27 dirs** (3 cross-edges)
- **clients/resilience +8 dirs** (2 cross-edges)
- **features/event-driven-communication · TestSagaStateMachineTransitions** (2 cross-edges)
- **features/scheduled-execution · TestScheduledExecutionRulesOver…** (2 cross-edges)
- **. +3 dirs · resolveRelative** (2 cross-edges)
- **event-versioning/tests +4 dirs** (2 cross-edges)
- **features/audit-trail · NewAuditTrailService** (2 cross-edges)
- **transactional-outbox/tests +40 dirs** (2 cross-edges)
- **features/distributed-tracing · Evaluate** (2 cross-edges)
- **. +1 dirs · relay** (2 cross-edges)
- **features/partitioning-strategy · MigrationRunbookRecord** (2 cross-edges)
- **infrastructure/adapters +28 dirs** (2 cross-edges)
- **features/cqrs** (2 cross-edges)
- **features/audit-trail · traverseAndValidateChain** (1 cross-edges)
- **features/workflow-versioning · WorkflowVersionMigrationRecord** (1 cross-edges)
- **. +12 dirs** (1 cross-edges)
- **. +2 dirs · writeError** (1 cross-edges)
- **infra/chassis +6 dirs** (1 cross-edges)
- **features/partitioning-strategy · NewService** (1 cross-edges)
- **features/materialized-views · NewPostgresViewRepositoryAdapter** (1 cross-edges)
- **features/operational-dashboard · DashboardTileSnapshot** (1 cross-edges)
- **v1/handlers +11 dirs** (1 cross-edges)
- **features/authentication-authorization · Evaluate5LayerAuthorization** (1 cross-edges)
- **domain/rules +3 dirs · queryError** (1 cross-edges)
- **features/materialized-views · NewService** (1 cross-edges)
- **features/dead-letter-queue · TestScenario_OverrideNeedsAnExa…** (1 cross-edges)
- **features/operational-dashboard · TestValidateVisualStateActionab…** (1 cross-edges)
- **infra/config +14 dirs** (1 cross-edges)
- **features/domain-event-design · TestEventTypeValidation** (1 cross-edges)
- **infrastructure/adapters +8 dirs** (1 cross-edges)
- **features/transactional-outbox · NewOutboxStateMachine** (1 cross-edges)
- **features/event-driven-communication · TriggerCompensation** (1 cross-edges)
- **features/schema-evolution** (1 cross-edges)
- **features/dead-letter-queue · MemoryIdempotencyLedgerAdapter** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-781")
explore(operation:"context", task:"understand dead-letter-queue/tests +68 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
