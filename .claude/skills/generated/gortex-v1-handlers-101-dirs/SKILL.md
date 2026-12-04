---
name: gortex-v1-handlers-101-dirs
description: "Work in the v1/handlers +101 dirs area — 4749 symbols across 187 files (74% cohesion)"
---

# v1/handlers +101 dirs

4749 symbols | 187 files | 74% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/api/rest/v1/handlers/inbox-deduplication.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/manual-intervention.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/reconciliation-engine.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/scheduled-execution.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/sequential-execution.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/transactional-outbox.handler.go`
- `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/operational-dashboard/service/operational-dashboard.service.go`
- `distributed-transaction-engine/src/features/scheduled-execution/tests/scheduled-execution.integration_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.kafka.integration_test.go`
- `distributed-transaction-engine/src/infra/messaging/reconcile.go`
- `distributed-transaction-engine/src/infra/observability/goroutine.go`
- `distributed-transaction-engine/src/infra/observability/layers.go`
- `distributed-transaction-engine/src/infra/observability/middleware.go`
- `distributed-transaction-engine/src/infra/observability/sqltrace.go`
- `distributed-transaction-engine/src/infra/observability/tracer.go`
- `distributed-transaction-engine/src/shared/types/envelope.types.go`
- `event-driven-platform/src/api/rest/v1/handlers/audit-trail.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/backpressure.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/cdc.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/consumer-groups.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/dead-letter-handling.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/distributed-tracing.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/domain-event-design.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/encryption.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/event-authorization.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/event-driven-communication.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/event-operations-dashboard.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/event-ordering-protection.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/event-schema-registry.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/event-versioning.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/eventual-consistency-monitoring.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/idempotent-consumers.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/materialized-views.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/multi_tenant.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/offset-management.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/partitioning.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/replay.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/retry-topics.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/schema-evolution.handler.go`
- `event-driven-platform/src/api/rest/v1/handlers/transactional-outbox.handler.go`
- `event-driven-platform/src/api/rest/v1/routers/audit-trail.router.go`
- `event-driven-platform/src/api/rest/v1/routers/cdc.router.go`
- `event-driven-platform/src/api/rest/v1/routers/consumer-groups.router.go`
- `event-driven-platform/src/api/rest/v1/routers/distributed-tracing.router.go`
- `event-driven-platform/src/api/rest/v1/routers/domain-event-design.router.go`
- `event-driven-platform/src/api/rest/v1/routers/encryption.router.go`
- `event-driven-platform/src/api/rest/v1/routers/event-driven-communication.router.go`
- `event-driven-platform/src/api/rest/v1/routers/materialized-views.router.go`
- `event-driven-platform/src/api/rest/v1/routers/multi_tenant.router.go`
- `event-driven-platform/src/api/rest/v1/routers/offset-management.router.go`
- `event-driven-platform/src/api/rest/v1/routers/partitioning.router.go`
- `event-driven-platform/src/api/rest/v1/routers/replay.router.go`
- `event-driven-platform/src/api/rest/v1/routers/schema-evolution.router.go`
- `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go`
- `event-driven-platform/src/features/backpressure/service/backpressure.service.go`
- `event-driven-platform/src/features/backpressure/tests/backpressure_integration_test.go`
- `event-driven-platform/src/features/backpressure/tests/backpressure_test.go`
- `event-driven-platform/src/features/cdc-integration/tests/cdc_canary_reconciliation_test.go`
- `event-driven-platform/src/features/consumer-groups/service/consumer-groups.service.go`
- `event-driven-platform/src/features/consumer-groups/tests/consumer_groups_integration_test.go`
- `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.types.go`
- `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.memory.repository.adapter.go`
- `event-driven-platform/src/features/dead-letter-handling/service/dead-letter-handling.service.go`
- `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go`
- `event-driven-platform/src/features/event-authorization/domain/rules/event-authorization.rules.go`
- `event-driven-platform/src/features/event-authorization/service/event-authorization.service.go`
- `event-driven-platform/src/features/event-driven-communication/service/event-driven-communication.service.go`
- `event-driven-platform/src/features/event-operations-dashboard/service/event-operations-dashboard.service.go`
- `event-driven-platform/src/features/event-schema-registry/service/event-schema-registry.service.go`
- `event-driven-platform/src/features/event-schema-registry/tests/event_schema_registry_apicurio_integration_test.go`
- `event-driven-platform/src/features/event-schema-registry/tests/event_schema_registry_rules_test.go`
- `event-driven-platform/src/features/event-versioning/tests/event_versioning_integration_test.go`
- `event-driven-platform/src/features/idempotent-consumers/tests/idempotent_consumers_integration_test.go`
- `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go`
- `event-driven-platform/src/features/offset-management/contracts/offset-management.types.go`
- `event-driven-platform/src/features/offset-management/index.go`
- `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.memory.repository.adapter.go`
- `event-driven-platform/src/features/offset-management/infrastructure/ports/offset-management.repository.port.go`
- `event-driven-platform/src/features/offset-management/service/offset-management.service.go`
- `event-driven-platform/src/features/offset-management/tests/offset_bounds_test.go`
- `event-driven-platform/src/features/offset-management/tests/offset_management_integration_test.go`
- `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go`
- `event-driven-platform/src/features/partitioning-strategy/infrastructure/adapters/partition_postgres.adapter.go`
- `event-driven-platform/src/features/partitioning-strategy/service/partitioning.service.go`
- `event-driven-platform/src/features/replay-mechanism/contracts/replay.schema.go`
- `event-driven-platform/src/features/replay-mechanism/contracts/replay.types.go`
- `event-driven-platform/src/features/replay-mechanism/domain/rules/replay.rules.go`
- `event-driven-platform/src/features/replay-mechanism/index.go`
- `event-driven-platform/src/features/replay-mechanism/infrastructure/adapters/replay.memory.repository.adapter.go`
- `event-driven-platform/src/features/replay-mechanism/infrastructure/adapters/replay.postgres.repository.adapter.go`
- `event-driven-platform/src/features/replay-mechanism/infrastructure/ports/replay.repository.port.go`
- `event-driven-platform/src/features/replay-mechanism/service/replay.service.go`
- `event-driven-platform/src/features/replay-mechanism/tests/replay_integration_test.go`
- `event-driven-platform/src/features/replay-mechanism/tests/replay_test.go`
- `event-driven-platform/src/features/retry-topics/service/retry-topics.service.go`
- `event-driven-platform/src/features/retry-topics/tests/retry_policy_integration_test.go`
- `event-driven-platform/src/features/retry-topics/tests/retry_topics_test.go`
- `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go`
- `event-driven-platform/src/infra/chassis/health.go`
- `event-driven-platform/src/infra/observability/telemetry.go`
- `event-driven-platform/src/shared/errors/application.error.go`
- `event-driven-platform/src/shared/middleware/ingress.middleware.go`
- `event-driven-platform/src/shared/utils/id.utils.go`
- `event-driven-platform/src/shared/utils/time.utils.go`
- `event-driven-platform/src/shared/utils/utils_test.go`
- `external-call::dep:go.opentelemetry.io/otel/attribute`
- `external-call::dep:go.opentelemetry.io/otel/trace`
- `internal-developer-platform/src/app/bridges/cost__catalog.bridge.go`
- `internal-developer-platform/src/app/bridges/deployment__dr.bridge.go`
- `internal-developer-platform/src/app/bridges/gitops__rbac.bridge.go`
- `internal-developer-platform/src/app/bridges/identity__rbac.bridge.go`
- `internal-developer-platform/src/app/bridges/orchestrator__identity.bridge.go`
- `internal-developer-platform/src/app/bridges/orchestrator__imagesecurity.bridge.go`
- `internal-developer-platform/src/app/bridges/orchestrator__policy.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__imagesecurity.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__policy.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__rbac.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__regime.bridge.go`
- `internal-developer-platform/src/features/autoscaling/internal/service/autoscaling.service.go`
- `internal-developer-platform/src/features/cost-allocation/index.go`
- `internal-developer-platform/src/features/cost-allocation/internal/api/rest/v1/cost-allocation.rest.handler.go`
- `internal-developer-platform/src/features/cost-allocation/internal/service/cost-allocation.service.go`
- `internal-developer-platform/src/features/deployment-orchestrator/index.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/contracts/deployment-orchestrator.types.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/domain/machines/deployment-orchestrator.machine.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/infrastructure/adapters/gate_and_rollout.adapter.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/infrastructure/adapters/postgres.repository.adapter.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/service/deployment-orchestrator.service.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.types.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/argo_rollouts.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fail_closed.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/mesh_traffic.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/postgres_repository.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/prometheus_analysis.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/service/deployment-strategies.service.go`
- `internal-developer-platform/src/features/deployment-strategies/tests/port_conformance_test.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.outbox.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go`
- `internal-developer-platform/src/features/health-checks/internal/api/rest/v1/health-checks.rest.handler.go`
- `internal-developer-platform/src/features/identity-integration/internal/contracts/identity-integration.types.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go`
- `internal-developer-platform/src/features/image-security/internal/api/rest/v1/image-security.rest.handler.go`
- `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go`
- `internal-developer-platform/src/features/image-security/internal/domain/workflows/image-security.workflow.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.gcp.scanner.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.http.scanner.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.k8s.inventory.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/service/image-security.service.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/index.go`
- `internal-developer-platform/src/features/platform-regime/internal/infrastructure/adapters/platform-regime.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/adapters/policy.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.jwt.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.governance.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.reservation.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.approval.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.governance.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.ledger.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.reservation.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/ports/self-service-provisioning.clients.port.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/service/self-service-provisioning.service.go`
- `internal-developer-platform/src/features/self-service-provisioning/tests/self_service_provisioning_api_test.go`
- `internal-developer-platform/src/features/service-catalog/internal/api/rest/v1/service-catalog.rest.handler.go`
- `internal-developer-platform/src/infra/clients/resilience/circuit_breaker.go`
- `internal-developer-platform/src/infra/clients/resilience/deadline.go`
- `internal-developer-platform/src/infra/clients/resilience/executor.go`
- `internal-developer-platform/src/infra/clients/resilience/resilience_test.go`
- `internal-developer-platform/src/infra/clients/resilience/types.go`
- `internal-developer-platform/src/infra/observability/instrument/errors.go`
- `internal-developer-platform/src/infra/observability/instrument/snapshot.go`
- `internal-developer-platform/src/infra/observability/instrument/span.go`
- `internal-developer-platform/src/infra/observability/metrics.go`
- `internal-developer-platform/src/infra/observability/tracer.go`
- `internal-developer-platform/src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | time, json, Is, After, QueryEscape, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/inbox-deduplication.handler.go` | w, statusCode, writeResponse, r, start, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/manual-intervention.handler.go` | r, data, w, start, envelope, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/reconciliation-engine.handler.go` | r, w, statusCode, envelope, start, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/scheduled-execution.handler.go` | writeSuccess, statusCode, start, w, r, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/sequential-execution.handler.go` | statusCode, r, w, data, writeResponse, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/transactional-outbox.handler.go` | data, r, start, writeResponse, statusCode, ... |
| `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go` | tenantID, planID, p, compensatedSteps, residuals, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/service/operational-dashboard.service.go` | resyncEvent, dropDelta, sessionID, tenantScope, client, ... |
| `distributed-transaction-engine/src/features/scheduled-execution/tests/scheduled-execution.integration_test.go` | doubleFireRes, input, err, repo, tenantID, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go` | Now |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go` | TQLVersion, Completeness, Warnings, AsOfSequence, ResponseMeta, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go` | Now |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go` | reason, ReleaseInFlightToPending, ok, tenantID, eventID, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.kafka.integration_test.go` | failure, failure, started, publishWhenTopicIsReady, publisher, ... |
| `distributed-transaction-engine/src/infra/messaging/reconcile.go` | deadline, partitions, conn, err, ctx, ... |
| `distributed-transaction-engine/src/infra/observability/goroutine.go` | current, ctx, adoptCurrent |
| `distributed-transaction-engine/src/infra/observability/layers.go` | End, layerSpanKey, hasFailed, recordExpectedMiss, options, ... |
| `distributed-transaction-engine/src/infra/observability/middleware.go` | ObservabilityMiddleware, logger, serviceName, closure@128, pattern, ... |
| `distributed-transaction-engine/src/infra/observability/sqltrace.go` | call, attributes, coded, err, span, ... |
| `distributed-transaction-engine/src/infra/observability/tracer.go` | ctx, ctx, ExtractTraceAndSpanIDs, wrapped, span, ... |
| `distributed-transaction-engine/src/shared/types/envelope.types.go` | Retryable, Error, Meta, StatusCode, Success, ... |
| `event-driven-platform/src/api/rest/v1/handlers/audit-trail.handler.go` | appErr, reqID, shardID, ctx, reqID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/backpressure.handler.go` | reqID, status, feat, corrID, input, ... |
| `event-driven-platform/src/api/rest/v1/handlers/cdc.handler.go` | w, corrID, corrID, r, corrID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/consumer-groups.handler.go` | w, w, resp, err, corrID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/dead-letter-handling.handler.go` | err, limit, span, payloadBytes, span, ... |
| `event-driven-platform/src/api/rest/v1/handlers/distributed-tracing.handler.go` | newUUID, newUUID, causationID, cmd, causationID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/domain-event-design.handler.go` | w, err, r, corrID, r, ... |
| `event-driven-platform/src/api/rest/v1/handlers/encryption.handler.go` | input, resp, r, w, out, ... |
| `event-driven-platform/src/api/rest/v1/handlers/event-authorization.handler.go` | reqID, causationID, ctx, reqID, writeError, ... |
| `event-driven-platform/src/api/rest/v1/handlers/event-driven-communication.handler.go` | writeResponse, causationID, ctx, corrID, r, ... |
| `event-driven-platform/src/api/rest/v1/handlers/event-operations-dashboard.handler.go` | code, corrID, status, canonical, causationID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/event-ordering-protection.handler.go` | err, corrID, r, resp, err, ... |
| `event-driven-platform/src/api/rest/v1/handlers/event-schema-registry.handler.go` | span, err, writeError, RegisterSchema, req, ... |
| `event-driven-platform/src/api/rest/v1/handlers/event-versioning.handler.go` | record, err, st, causationID, msg, ... |
| `event-driven-platform/src/api/rest/v1/handlers/eventual-consistency-monitoring.handler.go` | HandleObserveWatermark, st, w, corrID, cd, ... |
| `event-driven-platform/src/api/rest/v1/handlers/idempotent-consumers.handler.go` | causationID, start, corrID, writeError, statusCode, ... |
| `event-driven-platform/src/api/rest/v1/handlers/materialized-views.handler.go` | corrID, newUUID, start, corrID, w, ... |
| `event-driven-platform/src/api/rest/v1/handlers/multi_tenant.handler.go` | data, reqID, start, err, status, ... |
| `event-driven-platform/src/api/rest/v1/handlers/offset-management.handler.go` | err, causationID, err, res, start, ... |
| `event-driven-platform/src/api/rest/v1/handlers/partitioning.handler.go` | ctx, msg, newUUID, r, corrID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/replay.handler.go` | res, r, err, ctx, reqID, ... |
| `event-driven-platform/src/api/rest/v1/handlers/retry-topics.handler.go` | svc, tenantID, records, corrID, err, ... |
| `event-driven-platform/src/api/rest/v1/handlers/schema-evolution.handler.go` | reqID, NewSchemaEvolutionHandler, err, input, r, ... |
| `event-driven-platform/src/api/rest/v1/handlers/transactional-outbox.handler.go` | causationID, corrID, corrID, appErr, msg, ... |
| `event-driven-platform/src/api/rest/v1/routers/audit-trail.router.go` | h, svc, RegisterAuditTrailRoutes, db, mux |
| `event-driven-platform/src/api/rest/v1/routers/cdc.router.go` | RegisterCDCRoutes, feat, h, mux, db |
| `event-driven-platform/src/api/rest/v1/routers/consumer-groups.router.go` | mux, RegisterRoutes |
| `event-driven-platform/src/api/rest/v1/routers/distributed-tracing.router.go` | db, RegisterDistributedTracingRoutes, mux, svc, h |
| `event-driven-platform/src/api/rest/v1/routers/domain-event-design.router.go` | svc, mux, db, h, RegisterDomainEventRoutes |
| `event-driven-platform/src/api/rest/v1/routers/encryption.router.go` | mux, h, svc, db, RegisterEncryptionRoutes |
| `event-driven-platform/src/api/rest/v1/routers/event-driven-communication.router.go` | db, RegisterEventCommunicationRoutes, svc, h, mux |
| `event-driven-platform/src/api/rest/v1/routers/materialized-views.router.go` | RegisterMaterializedViewsRoutes, mux, h, db, svc |
| `event-driven-platform/src/api/rest/v1/routers/multi_tenant.router.go` | db, mux, feat, h, RegisterMultiTenantRoutes |
| `event-driven-platform/src/api/rest/v1/routers/offset-management.router.go` | RegisterOffsetManagementRoutes, mux, feat, h, repo |
| `event-driven-platform/src/api/rest/v1/routers/partitioning.router.go` | db, mux, RegisterPartitioningRoutes, h, svc |
| `event-driven-platform/src/api/rest/v1/routers/replay.router.go` | mux, RegisterReplayRoutes, repo, h, feat |
| `event-driven-platform/src/api/rest/v1/routers/schema-evolution.router.go` | db, h, svc, mux, RegisterSchemaEvolutionRoutes |
| `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go` | PausedAt, BackpressureStateResult, PauseDurationMs, HandlerID, DependencyID, ... |
| `event-driven-platform/src/features/backpressure/service/backpressure.service.go` | ConfirmRecovery, err, input, auditReason, rec, ... |
| `event-driven-platform/src/features/backpressure/tests/backpressure_integration_test.go` | handlerID, TestBackpressure_Integration_LifecycleAndAuditImmutability, satInput, tenantID, now, ... |
| `event-driven-platform/src/features/backpressure/tests/backpressure_test.go` | err, t, tenantID, TestServiceRecovery_FullLifecycle, satInput, ... |
| `event-driven-platform/src/features/cdc-integration/tests/cdc_canary_reconciliation_test.go` | input, RecordCanarySent |
| `event-driven-platform/src/features/consumer-groups/service/consumer-groups.service.go` | span, ctx, ProcessHeartbeat, groupID, logRec, ... |
| `event-driven-platform/src/features/consumer-groups/tests/consumer_groups_integration_test.go` | tenantID, closure@64, t, corrUUID, t, ... |
| `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.types.go` | QuarantineStatus |
| `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.memory.repository.adapter.go` | RecordAttempt, key, existing, exists, attempt |
| `event-driven-platform/src/features/dead-letter-handling/service/dead-letter-handling.service.go` | status, tenantID, park, publicID, handlerID, ... |
| `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go` | policy, ctx, err, RegisterSamplingPolicy |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go` | Decision, Reason, EvaluateAccessOutput, MatchedPolicyID, EvaluatedAt |
| `event-driven-platform/src/features/event-authorization/domain/rules/event-authorization.rules.go` | SanitizeInboundHeaders, headers, h |
| `event-driven-platform/src/features/event-authorization/service/event-authorization.service.go` | err, err, ctx, ctx, reason, ... |
| `event-driven-platform/src/features/event-driven-communication/service/event-driven-communication.service.go` | err, RegisterSagaDefinition, def, err, ctx |
| `event-driven-platform/src/features/event-operations-dashboard/service/event-operations-dashboard.service.go` | err, err, ctx, record, span, ... |
| `event-driven-platform/src/features/event-schema-registry/service/event-schema-registry.service.go` | ctx, ctx, format, repo, NewSchemaRegistryService, ... |
| `event-driven-platform/src/features/event-schema-registry/tests/event_schema_registry_apicurio_integration_test.go` | schemaID, schemaBody, svc, t, tenantID, ... |
| `event-driven-platform/src/features/event-schema-registry/tests/event_schema_registry_rules_test.go` | ctx, err, fetched, repo, svc, ... |
| `event-driven-platform/src/features/event-versioning/tests/event_versioning_integration_test.go` | eventType, upcastResult, repo, u2, v1DupInput, ... |
| `event-driven-platform/src/features/idempotent-consumers/tests/idempotent_consumers_integration_test.go` | TestIdempotentConsumers_Integration_PhysicalCheckConstraints, ctx, tenantID, closure@65, t, ... |
| `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go` | AdvanceRebuild, err, norm, err, err, ... |
| `event-driven-platform/src/features/offset-management/contracts/offset-management.types.go` | LogEndOffset, Topic, Metadata, Reason, ExternalID, ... |
| `event-driven-platform/src/features/offset-management/index.go` | CommitOffset, ctx, ctx, NewOffsetManagementFeature, input, ... |
| `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.memory.repository.adapter.go` | ctx, UpsertStoredOffset, existing, exists, record, ... |
| `event-driven-platform/src/features/offset-management/infrastructure/ports/offset-management.repository.port.go` | OffsetManagementRepositoryPort |
| `event-driven-platform/src/features/offset-management/service/offset-management.service.go` | err, topic, err, RewindOffset, err, ... |
| `event-driven-platform/src/features/offset-management/tests/offset_bounds_test.go` | ctx, err, got, err, err, ... |
| `event-driven-platform/src/features/offset-management/tests/offset_management_integration_test.go` | auditInsert, err, closure@64, db, topic, ... |
| `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go` | PartitionCount, NormalizedKey, CalculatePartitionOutput, Murmur2Hash, TopicName, ... |
| `event-driven-platform/src/features/partitioning-strategy/infrastructure/adapters/partition_postgres.adapter.go` | ctx, metrics, RecordSkewMetrics, err |
| `event-driven-platform/src/features/partitioning-strategy/service/partitioning.service.go` | formatted, record, ctx, migrationID, norm, ... |
| `event-driven-platform/src/features/replay-mechanism/contracts/replay.schema.go` | input |
| `event-driven-platform/src/features/replay-mechanism/contracts/replay.types.go` | ExternalID, SourceService, TenantID, FromState, CurrentOffset, ... |
| `event-driven-platform/src/features/replay-mechanism/domain/rules/replay.rules.go` | EvaluateEffectDecision, mode, CanAdvanceOffset, state |
| `event-driven-platform/src/features/replay-mechanism/index.go` | repo, ReplayFeature, NewReplayFeature, Service |
| `event-driven-platform/src/features/replay-mechanism/infrastructure/adapters/replay.memory.repository.adapter.go` | audit, RecordAuditLog, ctx |
| `event-driven-platform/src/features/replay-mechanism/infrastructure/adapters/replay.postgres.repository.adapter.go` | createdAt, RecordEffectLog, runID, err, state, ... |
| `event-driven-platform/src/features/replay-mechanism/infrastructure/ports/replay.repository.port.go` | ReplayRepositoryPort |
| `event-driven-platform/src/features/replay-mechanism/service/replay.service.go` | generated, ctx, span, input, err, ... |
| `event-driven-platform/src/features/replay-mechanism/tests/replay_integration_test.go` | i, TestReplay_Integration_PhysicalCheckConstraints, corrUUID, err, err, ... |
| `event-driven-platform/src/features/replay-mechanism/tests/replay_test.go` | ctx, ctx, input, mode, err, ... |
| `event-driven-platform/src/features/retry-topics/service/retry-topics.service.go` | id, limit, ctx, err, ctx, ... |
| `event-driven-platform/src/features/retry-topics/tests/retry_policy_integration_test.go` | tenantID, eventID, dueTime, handler, svc, ... |
| `event-driven-platform/src/features/retry-topics/tests/retry_topics_test.go` | closure@104, closure@226, closure@243, TestRetryTopicsEngine, closure@123, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go` | t, closure@75, closure@53, closure@97, closure@119, ... |
| `event-driven-platform/src/infra/chassis/health.go` | closure@32, closure@45, LiveHandler, ReadyHandler |
| `event-driven-platform/src/infra/observability/telemetry.go` | message, message, data, message, span, ... |
| `event-driven-platform/src/shared/errors/application.error.go` | message, Error, NewPreconditionFailedError |
| `event-driven-platform/src/shared/middleware/ingress.middleware.go` | corrID, causationID, err, reqID, w, ... |
| `event-driven-platform/src/shared/utils/id.utils.go` | GeneratePublicID, err, randomStr, GenerateUUIDv7, bytes, ... |
| `event-driven-platform/src/shared/utils/time.utils.go` | FormatRFC3339UTC, NowUTC, t |
| `event-driven-platform/src/shared/utils/utils_test.go` | t, now, formatted, TestNowUTCAndFormat |
| `external-call::dep:go.opentelemetry.io/otel/attribute` | go.opentelemetry.io/otel/attribute |
| `external-call::dep:go.opentelemetry.io/otel/trace` | go.opentelemetry.io/otel/trace |
| `internal-developer-platform/src/app/bridges/cost__catalog.bridge.go` | tenantID, err, ctx, serviceID, out, ... |
| `internal-developer-platform/src/app/bridges/deployment__dr.bridge.go` | tenantID, workloadID, IsWorkloadFenced, err, start, ... |
| `internal-developer-platform/src/app/bridges/gitops__rbac.bridge.go` | err, closure@53, out, start, EvaluateTaskLease, ... |
| `internal-developer-platform/src/app/bridges/identity__rbac.bridge.go` | start, reason, closure@49, subjectID, sessionID, ... |
| `internal-developer-platform/src/app/bridges/orchestrator__identity.bridge.go` | out, err, start, VerifyCallerAuthorization, req, ... |
| `internal-developer-platform/src/app/bridges/orchestrator__imagesecurity.bridge.go` | AssessWorkloadImage, closure@50, err, start, ctx, ... |
| `internal-developer-platform/src/app/bridges/orchestrator__policy.bridge.go` | err, closure@47, ctx, req, start, ... |
| `internal-developer-platform/src/app/bridges/workload__imagesecurity.bridge.go` | AssessWorkloadImage, ctx, req, closure@62, out, ... |
| `internal-developer-platform/src/app/bridges/workload__policy.bridge.go` | ctx, err, GetActiveExceptionForWorkload, tenantID, mapped, ... |
| `internal-developer-platform/src/app/bridges/workload__rbac.bridge.go` | start, req, closure@53, out, EvaluateAsyncJobDrift, ... |
| `internal-developer-platform/src/app/bridges/workload__regime.bridge.go` | EvaluateWorkloadRegime, closure@54, err, out, ctx, ... |
| `internal-developer-platform/src/features/autoscaling/internal/service/autoscaling.service.go` | annotateEvaluation, closure@40, violation, input, invariants, ... |
| `internal-developer-platform/src/features/cost-allocation/index.go` | CatalogServiceLabel, ID, Owner, Status, Name |
| `internal-developer-platform/src/features/cost-allocation/internal/api/rest/v1/cost-allocation.rest.handler.go` | r, w, status, status, T, ... |
| `internal-developer-platform/src/features/cost-allocation/internal/service/cost-allocation.service.go` | violation, allocation, ctx, annotateAllocation |
| `internal-developer-platform/src/features/deployment-orchestrator/index.go` | ScanStatus, Allowed, ExceptionID, IdentityGateResult, Allowed, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/contracts/deployment-orchestrator.types.go` | RunStatus |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/domain/machines/deployment-orchestrator.machine.go` | to, to, CanTransition, nextStates, run, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/infrastructure/adapters/gate_and_rollout.adapter.go` | closure@231, req, ProvisionAndDeploy, ctx |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/infrastructure/adapters/postgres.repository.adapter.go` | err, db, run, ctx, closure@107, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/service/deployment-orchestrator.service.go` | ctx, closure@50, rawReq, StartDeployment |
| `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.types.go` | StrategyType, RolloutStatus |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/argo_rollouts.adapter.go` | cond, closure@90, GetCanaryHealth, ctx, workloadID, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/fail_closed.adapter.go` | PromoteStableRevision, GetCanaryHealth, ScaleCanaryReplicas |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/mesh_traffic.adapter.go` | err, mapK8sTrafficError, disabled, closure@80, err, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/postgres_repository.adapter.go` | tenantID, stepIndex, closure@253, execution, err, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/prometheus_analysis.adapter.go` | window, workloadID, err, metricQuery, errKind, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/service/deployment-strategies.service.go` | err, StartRollout, err, active, err, ... |
| `internal-developer-platform/src/features/deployment-strategies/tests/port_conformance_test.go` | err, err, workloadID, ctx, err, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go` | closure@585, cmd, drillRec, ctx, RunDrill, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go` | doJSON, body, decodeBoundedResponse, dest, err, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go` | Accepted, RefreshedApps, Message, TriggeredSyncs, GitOpsWebhookResult |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.outbox.adapter.go` | closure@167, ctx, FetchUnpublished, closure@154, ctx, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go` | executeStatefulRollback, closure@125, restoreRevision, ctx, ctx, ... |
| `internal-developer-platform/src/features/health-checks/internal/api/rest/v1/health-checks.rest.handler.go` | HandleSystemHealth, w, closure@58, r |
| `internal-developer-platform/src/features/identity-integration/internal/contracts/identity-integration.types.go` | ActiveUsers, ReconciliationRoster, LastCount |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go` | dest, start, ctx, target, err, ... |
| `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go` | providedRoster, TriggerReconciliation, closure@476, tenantID, ctx |
| `internal-developer-platform/src/features/image-security/internal/api/rest/v1/image-security.rest.handler.go` | r, closure@286, r, w, HandleInventory, ... |
| `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go` | Slot, ApprovedBy, ExpiresAt, Namespace, WorkloadName, ... |
| `internal-developer-platform/src/features/image-security/internal/domain/workflows/image-security.workflow.go` | runSlotProvenanceStep, now, cmd, ExecuteImageSecurityWorkflow, now, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.gcp.scanner.adapter.go` | queryOccurrences, ctx, allow, start, op, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.http.scanner.adapter.go` | elapsed, reqBody, op, err, path, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.k8s.inventory.adapter.go` | pod, c, idx, out, out, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.postgres.repository.adapter.go` | closure@366, digest, tenantID, closure@87, tenantID, ... |
| `internal-developer-platform/src/features/image-security/internal/service/image-security.service.go` | closure@425, closure@377, cmd, tenantID, cmd, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/index.go` | Violations, Allowed, RegimeEvaluationResult |
| `internal-developer-platform/src/features/platform-regime/internal/infrastructure/adapters/platform-regime.postgres.repository.adapter.go` | Save, ctx, closure@31, record |
| `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/adapters/policy.postgres.repository.adapter.go` | err, v, ctx, span, SaveViolation, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go` | id, closure@140, ctx, MarkAuditEventPublished |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.jwt.repository.adapter.go` | IssueToken, closure@53, subject, ctx |
| `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go` | decision, ctx, req, emitBreakGlassSIEMAlert |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.governance.adapter.go` | ctx, intentID, dnsName, closure@43, closure@70, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.reservation.adapter.go` | Commit, ceilings, ctx, ctx, reservationID, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.approval.adapter.go` | RecordApproval, approval, closure@40, ctx |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.governance.adapter.go` | PostgresProvisioningGovernanceAdapter, dnsName, intentID, ctx, closure@94, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.ledger.adapter.go` | intent, limit, tenantID, ListIntents, ctx, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.reservation.adapter.go` | closure@123, PostgresProvisioningReservationAdapter, SetTenantCeiling, closure@113, db, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/ports/self-service-provisioning.clients.port.go` | ProvisioningReservationPort |
| `internal-developer-platform/src/features/self-service-provisioning/internal/service/self-service-provisioning.service.go` | port |
| `internal-developer-platform/src/features/self-service-provisioning/tests/self_service_provisioning_api_test.go` | RecordIntent |
| `internal-developer-platform/src/features/service-catalog/internal/api/rest/v1/service-catalog.rest.handler.go` | errCode, w, resp, writeError, w, ... |
| `internal-developer-platform/src/infra/clients/resilience/circuit_breaker.go` | halfOpenSuccessCount, State, CircuitBreaker, state, halfOpenAttempts, ... |
| `internal-developer-platform/src/infra/clients/resilience/deadline.go` | remaining, margin, ValidateDeadlineBudget, deadline, ok, ... |
| `internal-developer-platform/src/infra/clients/resilience/executor.go` | err, isRetryable, maxAttempts, release, attempt, ... |
| `internal-developer-platform/src/infra/clients/resilience/resilience_test.go` | cfg, cb, t, TestCircuitBreakerLifecycle |
| `internal-developer-platform/src/infra/clients/resilience/types.go` | CircuitState |
| `internal-developer-platform/src/infra/observability/instrument/errors.go` | Error |
| `internal-developer-platform/src/infra/observability/instrument/snapshot.go` | fields, point, ok, attrs, f, ... |
| `internal-developer-platform/src/infra/observability/instrument/span.go` | SpanResult, name, markError, span, ctx, ... |
| `internal-developer-platform/src/infra/observability/metrics.go` | GetSSPMetrics, outcome, RecordImageSecurityOpenVulns, IncImageSecurityQuarantined, duration, ... |
| `internal-developer-platform/src/infra/observability/tracer.go` | ctx, class, spanName, ctx, ctx, ... |
| `internal-developer-platform/src/shared/errors/application.error.go` | errMsg, NewInternalError, err, ApplicationError, cause, ... |

## Entry Points

- `event-driven-platform/src/api/rest/v1/handlers/backpressure.handler.go::BackpressureHandler.HandleReportSaturation`
- `event-driven-platform/src/api/rest/v1/handlers/offset-management.handler.go::OffsetManagementHandler.HandleCommitOffset`
- `event-driven-platform/src/api/rest/v1/handlers/backpressure.handler.go::BackpressureHandler.HandleReportRecovery`
- `event-driven-platform/src/api/rest/v1/handlers/offset-management.handler.go::OffsetManagementHandler.HandleFastForwardOffset`
- `event-driven-platform/src/api/rest/v1/handlers/offset-management.handler.go::OffsetManagementHandler.HandleRewindOffset`

## Connected Communities

- **v1/handlers +59 dirs** (138 cross-edges)
- **infra/observability +177 dirs** (129 cross-edges)
- **workflow-definitions/tests +53 dirs** (81 cross-edges)
- **infra/observability +86 dirs** (73 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (61 cross-edges)
- **transactional-outbox/tests +40 dirs** (49 cross-edges)
- **clients/certificates +32 dirs** (48 cross-edges)
- **infrastructure/adapters +28 dirs** (46 cross-edges)
- **infrastructure/adapters +37 dirs** (40 cross-edges)
- **dead-letter-queue/tests +68 dirs** (40 cross-edges)
- **infrastructure/adapters +64 dirs** (40 cross-edges)
- **infra/config +49 dirs** (36 cross-edges)
- **clients/gateway +22 dirs** (34 cross-edges)
- **infra/observability +25 dirs · SetStatus** (30 cross-edges)
- **infra/observability +45 dirs** (27 cross-edges)
- **domain/rules +73 dirs** (27 cross-edges)
- **observability/instrument +6 dirs** (21 cross-edges)
- **infrastructure/adapters +26 dirs** (15 cross-edges)
- **infrastructure/adapters +39 dirs** (14 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (14 cross-edges)
- **domain/rules +51 dirs** (13 cross-edges)
- **clients/rollouts +5 dirs** (13 cross-edges)
- **internal/contracts +14 dirs** (11 cross-edges)
- **v1/handlers +2 dirs · writeError · eventual-consistency-monitoring.handler** (10 cross-edges)
- **internal/contracts +12 dirs** (8 cross-edges)
- **infrastructure/adapters +68 dirs** (7 cross-edges)
- **. +41 dirs** (6 cross-edges)
- **infrastructure/adapters +8 dirs** (6 cross-edges)
- **. +2 dirs · writeError** (5 cross-edges)
- **features/replay-mechanism · TestMachineTransition_Lifecycle** (5 cross-edges)
- **observability/instrument · TestDepthGating_SkipsBelowMinDe…** (4 cross-edges)
- **infra/observability +3 dirs** (4 cross-edges)
- **v1/routers +10 dirs** (4 cross-edges)
- **event-versioning/tests +4 dirs** (4 cross-edges)
- **rest/v1 +20 dirs** (4 cross-edges)
- **clients/resilience +8 dirs** (4 cross-edges)
- **rest/v1 +3 dirs** (4 cross-edges)
- **features/domain-event-design · BuildCanonicalEnvelope** (3 cross-edges)
- **v1/handlers +47 dirs** (3 cross-edges)
- **features/backpressure · TransitionTo** (3 cross-edges)
- **cdc-integration/tests +6 dirs** (3 cross-edges)
- **features/image-security · TestImageSecurityStateMachine_T…** (3 cross-edges)
- **infra/config +27 dirs** (3 cross-edges)
- **infrastructure/adapters +11 dirs** (3 cross-edges)
- **domain/rules +4 dirs** (3 cross-edges)
- **app/bridges +41 dirs** (3 cross-edges)
- **v1/handlers +4 dirs · NewConflictError** (2 cross-edges)
- **features/offset-management** (2 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (2 cross-edges)
- **prometheus/client_golang +2 dirs** (2 cross-edges)
- **tests/chaos +3 dirs** (2 cross-edges)
- **clients/kms +13 dirs** (2 cross-edges)
- **clients/resilience · TestRetryBudgetThrottling** (2 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (2 cross-edges)
- **infrastructure/adapters +10 dirs** (2 cross-edges)
- **gitops-reconciliation/tests +11 dirs** (2 cross-edges)
- **features/consumer-groups · TestConsumerGroupsEngine** (2 cross-edges)
- **features/partitioning-strategy · MigrationRunbookRecord** (2 cross-edges)
- **infra/observability · TraceValue** (2 cross-edges)
- **infra/config +14 dirs** (2 cross-edges)
- **features/event-authorization · FindMatchingPolicies** (1 cross-edges)
- **consumer-groups/contracts · HeartbeatInput** (1 cross-edges)
- **v1/handlers +4 dirs · RegisterBackpressureRoutes** (1 cross-edges)
- **features/domain-event-design · TestCausalDepthValidation** (1 cross-edges)
- **features/distributed-tracing · Evaluate** (1 cross-edges)
- **health-checks/internal · EvaluateSystemHealth** (1 cross-edges)
- **features/replay-mechanism · ResolveEffectMode** (1 cross-edges)
- **. +1 dirs · relay** (1 cross-edges)
- **. +4 dirs · PruneApplied** (1 cross-edges)
- **rest/v1 +5 dirs** (1 cross-edges)
- **features/replay-mechanism · ValidateOffsetAdvance** (1 cross-edges)
- **features/scheduled-execution · TestScheduledExecutionMachineVa…** (1 cross-edges)
- **features/event-ordering-protection · EvaluateAndApply** (1 cross-edges)
- **features/partitioning-strategy · FormatAggregateKey** (1 cross-edges)
- **internal/service · BackendStatusReport** (1 cross-edges)
- **deployment-strategies/internal** (1 cross-edges)
- **features/consumer-groups · NewConsumerGroupsFeatureWithPos…** (1 cross-edges)
- **features/retry-topics · RetryAttemptLedgerRecord** (1 cross-edges)
- **features/image-security · TestValidatePodSlotsAdmission_D…** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **features/partitioning-strategy · TestPartitionMigrationMachine_V…** (1 cross-edges)
- **infrastructure/adapters +23 dirs** (1 cross-edges)
- **. +12 dirs** (1 cross-edges)
- **features/deployment-orchestrator** (1 cross-edges)
- **features/audit-trail · NewAuditTrailService** (1 cross-edges)
- **features/dead-letter-handling · RedriveEvent** (1 cross-edges)
- **environment-management/internal · call** (1 cross-edges)
- **features/event-driven-communication · TriggerCompensation** (1 cross-edges)
- **shared/middleware +10 dirs** (1 cross-edges)
- **clients/resilience · TestBulkheadSaturation** (1 cross-edges)
- **features/partitioning-strategy · NewService** (1 cross-edges)
- **clients/resilience +2 dirs** (1 cross-edges)
- **infra/observability · newLayerSpan** (1 cross-edges)
- **features/retry-topics · NewRetryTopicsFeatureWithPostgr…** (1 cross-edges)
- **retry-topics/contracts · EvaluateRetryInput** (1 cross-edges)
- **rest/v1 +1 dirs** (1 cross-edges)
- **features/image-security · TestValidateImageProvenance_B01…** (1 cross-edges)
- **features/idempotent-consumers** (1 cross-edges)
- **features/identity-integration** (1 cross-edges)
- **features/backpressure · EvaluateSaturation** (1 cross-edges)
- **features/materialized-views · NewService** (1 cross-edges)
- **features/multi-tenant-event-isolation · NewMultiTenantFeature** (1 cross-edges)
- **observability/metrics +1 dirs** (1 cross-edges)
- **features/scheduled-execution · TestScheduledExecutionRulesOver…** (1 cross-edges)
- **features/cost-allocation · RunAllocation** (1 cross-edges)
- **features/consumer-groups · RebalanceLogRecord** (1 cross-edges)
- **consumer-groups/contracts · RebalanceSyncInput** (1 cross-edges)
- **retry-topics/contracts · ScheduleRetryInput** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-783")
explore(operation:"context", task:"understand v1/handlers +101 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"event-driven-platform/src/api/rest/v1/handlers/backpressure.handler.go::BackpressureHandler.HandleReportSaturation"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
