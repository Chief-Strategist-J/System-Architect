---
name: gortex-transactional-outbox-tests-40-dirs
description: "Work in the transactional-outbox/tests +40 dirs area — 793 symbols across 55 files (68% cohesion)"
---

# transactional-outbox/tests +40 dirs

793 symbols | 55 files | 68% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/infra/auth/jwks.go`
- `distributed-transaction-engine/src/infra/chassis/auth.go`
- `distributed-transaction-engine/src/infra/database/checksums.go`
- `distributed-transaction-engine/src/infra/messaging/manifest.go`
- `distributed-transaction-engine/src/infra/messaging/reconcile.go`
- `event-driven-platform/messaging/engine/producers/producer.go`
- `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go`
- `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.memory.repository.adapter.go`
- `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-driven-communication/contracts/event-driven-communication.schema.go`
- `event-driven-platform/src/features/event-driven-communication/service/event-driven-communication.service.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go`
- `event-driven-platform/src/features/event-ordering-protection/contracts/event-ordering-protection.types.go`
- `event-driven-platform/src/features/event-ordering-protection/service/event-ordering-protection.service.go`
- `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.types.go`
- `event-driven-platform/src/features/event-schema-registry/infrastructure/adapters/event-schema-registry.apicurio.adapter.go`
- `event-driven-platform/src/features/event-schema-registry/infrastructure/ports/event-schema-registry.repository.port.go`
- `event-driven-platform/src/features/event-versioning/contracts/event-versioning.types.go`
- `event-driven-platform/src/features/event-versioning/domain/machines/event-versioning.machine.go`
- `event-driven-platform/src/features/event-versioning/index.go`
- `event-driven-platform/src/features/event-versioning/infrastructure/adapters/event-versioning.memory.repository.adapter.go`
- `event-driven-platform/src/features/event-versioning/service/event-versioning.service.go`
- `event-driven-platform/src/features/event-versioning/tests/event_versioning_rules_test.go`
- `event-driven-platform/src/features/event-versioning/tests/event_versioning_service_test.go`
- `event-driven-platform/src/features/transactional-outbox/contracts/transactional-outbox.schema.go`
- `event-driven-platform/src/features/transactional-outbox/contracts/transactional-outbox.types.go`
- `event-driven-platform/src/features/transactional-outbox/service/outbox.service.go`
- `event-driven-platform/src/features/transactional-outbox/tests/outbox_headers_conflict_test.go`
- `event-driven-platform/src/features/transactional-outbox/tests/outbox_rules_test.go`
- `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go`
- `event-driven-platform/src/infra/config/config.go`
- `internal-developer-platform/src/cmd/idp/main.go`
- `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.schema.go`
- `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.types.go`
- `internal-developer-platform/src/features/cost-allocation/internal/contracts/cost-allocation.schema.go`
- `internal-developer-platform/src/features/cost-allocation/internal/contracts/cost-allocation.types.go`
- `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_service_test.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.schema.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.cloud.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.terraform.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/contracts/role-based-access-control.types.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.redis.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.sidecar.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/lifecycle/role-based-access-control.audit-relay.lifecycle.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/ports/role-based-access-control.repository.port.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.reservation.adapter.go`
- `internal-developer-platform/src/infra/clients/backup/backup_generator.go`
- `internal-developer-platform/src/infra/clients/backup/backup_test.go`
- `internal-developer-platform/src/infra/clients/backup/types.go`
- `internal-developer-platform/src/infra/config/config.go`
- `internal-developer-platform/src/infra/config/config_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | NewRequestWithContext, slices, Errorf, Contains, PathEscape |
| `distributed-transaction-engine/src/infra/auth/jwks.go` | err, keys, entry, entry, duplicate, ... |
| `distributed-transaction-engine/src/infra/chassis/auth.go` | environment, clock, err, jwks, verifier, ... |
| `distributed-transaction-engine/src/infra/database/checksums.go` | checksum, found, actual, found, expected, ... |
| `distributed-transaction-engine/src/infra/messaging/manifest.go` | Name, RetentionMillis, TopicSpec, Partitions, validate, ... |
| `distributed-transaction-engine/src/infra/messaging/reconcile.go` | err, config, missing, createTopics, topic, ... |
| `event-driven-platform/messaging/engine/producers/producer.go` | NewMemoryProducerAdapter |
| `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go` | TenantID, State, PauseReason, PausedAt, PauseReason, ... |
| `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.memory.repository.adapter.go` | clone, key, now, UpsertBackpressureRecord, ok, ... |
| `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.postgres.repository.adapter.go` | BackpressurePostgresRepositoryAdapter, span, version, err, result, ... |
| `event-driven-platform/src/features/event-driven-communication/contracts/event-driven-communication.schema.go` | CorrelationID, TenantID, CommandID, ExternalID, CommandPayload, ... |
| `event-driven-platform/src/features/event-driven-communication/service/event-driven-communication.service.go` | req, envelope, err, externalID, cmdPayload, ... |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go` | t, res, TestDispatchAsyncCommandPersistsOutbox, repo, svc, ... |
| `event-driven-platform/src/features/event-ordering-protection/contracts/event-ordering-protection.types.go` | DrainHeldEventsResult, RemainingHeld, NewVersion, IsUnheld, EventsDrained |
| `event-driven-platform/src/features/event-ordering-protection/service/event-ordering-protection.service.go` | tracker, remaining, currentHash, currentHash, err, ... |
| `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.types.go` | CreatedAt, TenantID, Format, SchemaDefinition, Version, ... |
| `event-driven-platform/src/features/event-schema-registry/infrastructure/adapters/event-schema-registry.apicurio.adapter.go` | resp, body, id, err, url, ... |
| `event-driven-platform/src/features/event-schema-registry/infrastructure/ports/event-schema-registry.repository.port.go` | SchemaRegistryRepositoryPort |
| `event-driven-platform/src/features/event-versioning/contracts/event-versioning.types.go` | TransformerName, SourceService, EventType, ToVersion, SourceService, ... |
| `event-driven-platform/src/features/event-versioning/domain/machines/event-versioning.machine.go` | outBytes, step, err, ExecuteChain, err, ... |
| `event-driven-platform/src/features/event-versioning/index.go` | NewEventVersioningService, EventVersioningService, EventVersioningRepositoryPort, engine, repo |
| `event-driven-platform/src/features/event-versioning/infrastructure/adapters/event-versioning.memory.repository.adapter.go` | NewMemoryEventVersioningAdapter |
| `event-driven-platform/src/features/event-versioning/service/event-versioning.service.go` | EventVersioningService, RegisterTransformer, err, ctx, input, ... |
| `event-driven-platform/src/features/event-versioning/tests/event_versioning_rules_test.go` | closure@178, t, TestEventVersioning_Tier0_UpcasterSequentialStepsValidation, tests, tc |
| `event-driven-platform/src/features/event-versioning/tests/event_versioning_service_test.go` | err, err, schemaV2Compatible, err, TestEventVersioningService_BuiltInIdentityUpcaster, ... |
| `event-driven-platform/src/features/transactional-outbox/contracts/transactional-outbox.schema.go` | input, ValidateCreateOutboxRecord |
| `event-driven-platform/src/features/transactional-outbox/contracts/transactional-outbox.types.go` | CreateOutboxRecordInput, SourceService, CorrelationID, SchemaVersion, EventType, ... |
| `event-driven-platform/src/features/transactional-outbox/service/outbox.service.go` | appErr, publishedCount, err, repo, producer, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/outbox_headers_conflict_test.go` | appErr, externalID, svc, err, corrID, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/outbox_rules_test.go` | repo, producer, record, err, ctx, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go` | rec1, leaseDuration, err, err, repo, ... |
| `event-driven-platform/src/infra/config/config.go` | cfg, validateConfig |
| `internal-developer-platform/src/cmd/idp/main.go` | err, token, resp, bootstrapSecret, err, ... |
| `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.schema.go` | value, isKnownEnvironment, plan, value, ingestion, ... |
| `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.types.go` | SignalState, ReplicaWriter, VPAMode |
| `internal-developer-platform/src/features/cost-allocation/internal/contracts/cost-allocation.schema.go` | evaluateRequests, isKnownCostType, value, line, input, ... |
| `internal-developer-platform/src/features/cost-allocation/internal/contracts/cost-allocation.types.go` | Invoice, CostType, SourceKind, Source, Requests, ... |
| `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_service_test.go` | closure@122, mutate, closure@131, closure@118, closure@127, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.schema.go` | step, previousWeight, previousWeight, idx, ValidateRolloutPlan |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.cloud.adapter.go` | ctx, cfg, clusterID, ExecuteRestorePlan, backupID, ... |
| `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go` | Region, OwnerRole, Address, TerraformPlanResource, ProjectID, ... |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go` | requested, allowed, r, ValidateRegionsSubset |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.terraform.go` | ownedProjects, allowedRegions, checkPlanResource, retention, res |
| `internal-developer-platform/src/features/role-based-access-control/internal/contracts/role-based-access-control.types.go` | TenantID, OccurredAt, RBACAuditEvent, SubjectID, Resource, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go` | ctx, HTTPBreakGlassTicketAdapter, Incident, pagerDutyIncidentResponse, rawToken, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.redis.repository.adapter.go` | PublishInvalidation, subjectID, ctx, closure@151 |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.sidecar.adapter.go` | err, HealthCheck, httpReq, base, resp, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/lifecycle/role-based-access-control.audit-relay.lifecycle.go` | err, ev, err, relayBatch, events, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/ports/role-based-access-control.repository.port.go` | BreakGlassTicketVerifierPort |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.reservation.adapter.go` | req, closure@40, Reserve, ctx |
| `internal-developer-platform/src/infra/clients/backup/backup_generator.go` | conflictPolicy, Cluster, Kind, BackupPlan, VolumeDataRestorePolicy, ... |
| `internal-developer-platform/src/infra/clients/backup/backup_test.go` | TestGenerateRestorePlanYAML_Success, t, yamlOut, err, cfg |
| `internal-developer-platform/src/infra/clients/backup/types.go` | Location, Namespace, SelectedNamespaces, SourceBackupPlan, Name, ... |
| `internal-developer-platform/src/infra/config/config.go` | Token, WebhookSecret, validateConfig, ConnMaxLifetimeMinutes, URL, ... |
| `internal-developer-platform/src/infra/config/config_test.go` | cfg, err, TestValidateConfigPortCollision, err, t, ... |

## Entry Points

- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.reservation.adapter.go::PostgresProvisioningReservationAdapter.Reserve`

## Connected Communities

- **v1/handlers +101 dirs** (52 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (34 cross-edges)
- **infra/observability +177 dirs** (20 cross-edges)
- **infra/observability +86 dirs** (19 cross-edges)
- **v1/handlers +59 dirs** (19 cross-edges)
- **domain/rules +73 dirs** (18 cross-edges)
- **workflow-definitions/tests +53 dirs** (14 cross-edges)
- **infrastructure/adapters +37 dirs** (12 cross-edges)
- **dead-letter-queue/tests +68 dirs** (9 cross-edges)
- **event-versioning/tests +4 dirs** (8 cross-edges)
- **infrastructure/adapters +28 dirs** (5 cross-edges)
- **infrastructure/adapters +64 dirs** (4 cross-edges)
- **domain/rules +51 dirs** (4 cross-edges)
- **. +2 dirs · writeError** (4 cross-edges)
- **internal/contracts +14 dirs** (3 cross-edges)
- **. +41 dirs** (3 cross-edges)
- **infrastructure/adapters +26 dirs** (3 cross-edges)
- **clients/certificates +32 dirs** (3 cross-edges)
- **cmd/idp +4 dirs** (2 cross-edges)
- **infra/auth · jwk** (2 cross-edges)
- **infra/config +27 dirs** (2 cross-edges)
- **audit-trail/contracts +3 dirs** (2 cross-edges)
- **internal/contracts +12 dirs** (2 cross-edges)
- **infra/config +49 dirs** (2 cross-edges)
- **infrastructure/adapters +39 dirs** (2 cross-edges)
- **. +12 dirs** (2 cross-edges)
- **infra/config +14 dirs** (2 cross-edges)
- **infra/observability +45 dirs** (1 cross-edges)
- **clients/resilience +8 dirs** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **features/event-versioning** (1 cross-edges)
- **v1/routers +10 dirs** (1 cross-edges)
- **features/cost-allocation · compliantInput** (1 cross-edges)
- **v1/handlers +4 dirs · NewConflictError** (1 cross-edges)
- **clients/backup +1 dirs** (1 cross-edges)
- **. +4 dirs · PruneApplied** (1 cross-edges)
- **engine/producers** (1 cross-edges)
- **infra/auth · NewVerifier** (1 cross-edges)
- **infra/database +15 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1293")
explore(operation:"context", task:"understand transactional-outbox/tests +40 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.reservation.adapter.go::PostgresProvisioningReservationAdapter.Reserve"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
