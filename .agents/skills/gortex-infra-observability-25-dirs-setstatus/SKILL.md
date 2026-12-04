---
name: gortex-infra-observability-25-dirs-setstatus
description: "Work in the infra/observability +25 dirs · SetStatus area — 705 symbols across 26 files (71% cohesion)"
---

# infra/observability +25 dirs · SetStatus

705 symbols | 26 files | 71% cohesion

## When to Use

Use this skill when working on files in:
- `distributed-transaction-engine/src/infra/observability/layers.go`
- `event-driven-platform/src/api/rest/v1/handlers/tenant_scope_handler_test.go`
- `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go`
- `event-driven-platform/src/features/cqrs/infrastructure/adapters/cqrs.postgres.repository.adapter.go`
- `event-driven-platform/src/features/cqrs/infrastructure/ports/cqrs.repository.port.go`
- `event-driven-platform/src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `event-driven-platform/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `event-driven-platform/src/features/distributed-tracing/infrastructure/ports/distributed-tracing.repository.port.go`
- `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_unit_test.go`
- `event-driven-platform/src/features/event-authorization/service/event-authorization.service.go`
- `event-driven-platform/src/features/event-driven-communication/contracts/event-driven-communication.types.go`
- `event-driven-platform/src/features/event-driven-communication/infrastructure/adapters/event-driven-communication.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-driven-communication/infrastructure/ports/event-driven-communication.repository.port.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go`
- `event-driven-platform/src/features/event-operations-dashboard/infrastructure/adapters/event-operations-dashboard.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-operations-dashboard/service/event-operations-dashboard.service.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/infrastructure/adapters/eventual-consistency-monitoring.postgres.repository.adapter.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go`
- `event-driven-platform/src/features/materialized-views/infrastructure/adapters/materialized-views.postgres.repository.adapter.go`
- `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_query_unit_test.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go`
- `event-driven-platform/src/features/schema-evolution/infrastructure/adapters/schema-evolution.postgres.repository.adapter.go`
- `event-driven-platform/src/features/schema-evolution/infrastructure/ports/schema-evolution.repository.port.go`

## Key Files

| File | Symbols |
|------|---------|
| `distributed-transaction-engine/src/infra/observability/layers.go` | SetStatus, markFailed, description, code, span, ... |
| `event-driven-platform/src/api/rest/v1/handlers/tenant_scope_handler_test.go` | GetIdempotencyRecord, CreateIdempotencyRecord, GetAggregateForUpdate, GetActiveSigningKey, UpdateIdempotencyRecord, ... |
| `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go` | Version, CurrentVersion, Status, AggregateID, ID, ... |
| `event-driven-platform/src/features/cqrs/infrastructure/adapters/cqrs.postgres.repository.adapter.go` | ctx, ctx, aggregateID, status, RegisterSigningKey, ... |
| `event-driven-platform/src/features/cqrs/infrastructure/ports/cqrs.repository.port.go` | CQRSRepositoryPort |
| `event-driven-platform/src/features/distributed-tracing/contracts/distributed-tracing.types.go` | IsActive, ServiceName, SampleRate, TenantID, TotalSpans, ... |
| `event-driven-platform/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | span, audit, err, span, ctx, ... |
| `event-driven-platform/src/features/distributed-tracing/infrastructure/ports/distributed-tracing.repository.port.go` | DistributedTracingRepositoryPort |
| `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_unit_test.go` | RecordSpanAudit, ok, UpsertPropagationCoverage, memoryTracingRepo, SaveSamplingPolicy, ... |
| `event-driven-platform/src/features/event-authorization/service/event-authorization.service.go` | tracer, ProvisionPolicy, err, EventAuthorizationService, err, ... |
| `event-driven-platform/src/features/event-driven-communication/contracts/event-driven-communication.types.go` | CreatedAt, TotalSteps, IsActive, UpdatedAt, SourceService, ... |
| `event-driven-platform/src/features/event-driven-communication/infrastructure/adapters/event-driven-communication.postgres.repository.adapter.go` | now, err, tr, ctx, GetSagaInstance, ... |
| `event-driven-platform/src/features/event-driven-communication/infrastructure/ports/event-driven-communication.repository.port.go` | Payload, AggregateID, TenantID, SchemaVersion, UpdateStepParams, ... |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go` | ok, GetSagaDefinition, def, defID |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go` | TriageFlowOutput, FlowName, HopStatus, TriagedAt, CorrelationID, ... |
| `event-driven-platform/src/features/event-operations-dashboard/infrastructure/adapters/event-operations-dashboard.postgres.repository.adapter.go` | ctx, t, err, SaveTriageLog |
| `event-driven-platform/src/features/event-operations-dashboard/service/event-operations-dashboard.service.go` | brokenHop, err, pReason, localizedCode, ctx, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go` | FreshnessLagMs, ID, UpdatedAt, PublicID, Status, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/infrastructure/adapters/eventual-consistency-monitoring.postgres.repository.adapter.go` | GetActiveSilence, status, tenantID, ctx, ctx, ... |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go` | RecordPeriodEventInput, PublicID, IsSatisfied, AggregateID, QueryViewOutput, ... |
| `event-driven-platform/src/features/materialized-views/infrastructure/adapters/materialized-views.postgres.repository.adapter.go` | period, ctx, err, ctx, span, ... |
| `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go` | newPeriod, requiredSeq, err, err, deadline, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_query_unit_test.go` | TestQueryViewUnknownViewIsNotFound, err, appErr, err, t, ... |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go` | DualPublishRecord, CreatedAt, ExternalID, ConsumerSupportRecord, TenantID, ... |
| `event-driven-platform/src/features/schema-evolution/infrastructure/adapters/schema-evolution.postgres.repository.adapter.go` | span, err, attested, ctx, RegisterConsumerSupport, ... |
| `event-driven-platform/src/features/schema-evolution/infrastructure/ports/schema-evolution.repository.port.go` | SchemaEvolutionRepositoryPort |

## Connected Communities

- **v1/handlers +101 dirs** (83 cross-edges)
- **infra/observability +45 dirs** (53 cross-edges)
- **infra/observability +177 dirs** (32 cross-edges)
- **infrastructure/adapters +23 dirs** (23 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (13 cross-edges)
- **dead-letter-queue/tests +68 dirs** (6 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (6 cross-edges)
- **transactional-outbox/tests +40 dirs** (5 cross-edges)
- **infrastructure/adapters +64 dirs** (4 cross-edges)
- **v1/handlers +59 dirs** (3 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (2 cross-edges)
- **workflow-definitions/tests +53 dirs** (2 cross-edges)
- **features/event-operations-dashboard · GetHopsByFlow** (2 cross-edges)
- **infrastructure/adapters +37 dirs** (2 cross-edges)
- **. +41 dirs** (2 cross-edges)
- **infrastructure/adapters +26 dirs** (1 cross-edges)
- **tests/chaos +3 dirs** (1 cross-edges)
- **infra/config +14 dirs** (1 cross-edges)
- **infra/config +27 dirs** (1 cross-edges)
- **features/materialized-views · NewService** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-726")
explore(operation:"context", task:"understand infra/observability +25 dirs · SetStatus", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
