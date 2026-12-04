---
name: gortex-infra-observability-177-dirs
description: "Work in the infra/observability +177 dirs area — 3099 symbols across 230 files (56% cohesion)"
---

# infra/observability +177 dirs

3099 symbols | 230 files | 56% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/audit-trail/tests/rules_test.go`
- `distributed-transaction-engine/src/features/authentication-authorization/domain/rules/authentication-authorization.rules.go`
- `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/authentication-authorization/service/authentication-authorization.service.go`
- `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.types.go`
- `distributed-transaction-engine/src/features/compensation-retry/domain/machines/compensation-retry.machine.go`
- `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/compensation-retry/infrastructure/ports/compensation-retry.repository.port.go`
- `distributed-transaction-engine/src/features/compensation-retry/service/compensation-retry.service.go`
- `distributed-transaction-engine/src/features/compensation-retry/tests/compensation-retry.integration_test.go`
- `distributed-transaction-engine/src/features/crash-recovery/tests/crash-recovery.rules_test.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/fencing-tokens/tests/fencing-tokens.scenario_test.go`
- `distributed-transaction-engine/src/features/idempotency-keys/domain/rules/idempotency-keys.rules.go`
- `distributed-transaction-engine/src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/idempotency-keys/tests/idempotency-keys.rules_test.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/contracts/inbox-deduplication.types.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/domain/rules/inbox-deduplication.rules.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/index.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/ports/inbox-deduplication.repository.port.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/service/inbox-deduplication.service.go`
- `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/ports/operational-dashboard.repository.port.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go`
- `distributed-transaction-engine/src/features/parallel-execution/service/parallel-execution.service.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/retry-policies/contracts/retry-policies.types.go`
- `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/retry-policies/infrastructure/ports/retry-policies.repository.port.go`
- `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.types.go`
- `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/ports/saga-orchestration.repository.port.go`
- `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/sequential-execution/contracts/sequential-execution.types.go`
- `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/sequential-execution/infrastructure/ports/sequential-execution.repository.port.go`
- `distributed-transaction-engine/src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go`
- `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quota.service.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.schema.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.service.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.scenario_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.schema_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.schema.go`
- `distributed-transaction-engine/src/features/workflow-definitions/service/workflow-definitions.service.go`
- `distributed-transaction-engine/src/features/workflow-versioning/index.go`
- `distributed-transaction-engine/src/infra/auth/middleware.go`
- `distributed-transaction-engine/src/infra/chassis/chassis_hardening_test.go`
- `distributed-transaction-engine/src/infra/config/database_config.go`
- `distributed-transaction-engine/src/infra/database/checksums.go`
- `distributed-transaction-engine/src/infra/observability/layers.go`
- `distributed-transaction-engine/src/infra/observability/logger.go`
- `distributed-transaction-engine/src/infra/observability/middleware.go`
- `distributed-transaction-engine/src/infra/observability/redact.go`
- `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go`
- `distributed-transaction-engine/src/shared/errors/application.error.go`
- `event-driven-platform/messaging/engine/producers/kafka/kafka_producer_adapter.go`
- `event-driven-platform/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.memory.repository.adapter.go`
- `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.postgres.repository.adapter.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/mock_kafka_connect.adapter.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/testutil_test.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/ports/kafka_connect.port.go`
- `event-driven-platform/src/features/consumer-groups/index.go`
- `event-driven-platform/src/features/consumer-groups/infrastructure/adapters/consumer-groups.memory.repository.adapter.go`
- `event-driven-platform/src/features/consumer-groups/infrastructure/adapters/consumer-groups.postgres.repository.adapter.go`
- `event-driven-platform/src/features/cqrs/infrastructure/adapters/cqrs.postgres.repository.adapter.go`
- `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.schema.go`
- `event-driven-platform/src/features/dead-letter-handling/index.go`
- `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.memory.repository.adapter.go`
- `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.postgres.repository.adapter.go`
- `event-driven-platform/src/features/dead-letter-handling/infrastructure/ports/dead-letter-handling.repository.port.go`
- `event-driven-platform/src/features/dead-letter-handling/service/dead-letter-handling.service.go`
- `event-driven-platform/src/features/distributed-tracing/contracts/distributed-tracing.schema.go`
- `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.schema.go`
- `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.types.go`
- `event-driven-platform/src/features/domain-event-design/domain/rules/domain-event-design.rules.go`
- `event-driven-platform/src/features/domain-event-design/infrastructure/adapters/domain-event-design.postgres.repository.adapter.go`
- `event-driven-platform/src/features/domain-event-design/infrastructure/ports/domain-event-design.repository.port.go`
- `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_unit_test.go`
- `event-driven-platform/src/features/encryption/domain/rules/encryption.rules.go`
- `event-driven-platform/src/features/encryption/index.go`
- `event-driven-platform/src/features/encryption/service/encryption.service.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.schema.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go`
- `event-driven-platform/src/features/event-authorization/infrastructure/adapters/event-authorization.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-authorization/infrastructure/ports/event-authorization.repository.port.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.schema.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go`
- `event-driven-platform/src/features/event-operations-dashboard/infrastructure/adapters/event-operations-dashboard.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-ordering-protection/domain/rules/event-ordering-protection.rules.go`
- `event-driven-platform/src/features/event-ordering-protection/infrastructure/adapters/event-ordering-protection.memory.repository.adapter.go`
- `event-driven-platform/src/features/event-ordering-protection/infrastructure/adapters/event-ordering-protection.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-schema-registry/infrastructure/adapters/event-schema-registry.repository.adapter.go`
- `event-driven-platform/src/features/event-versioning/contracts/event-versioning.schema.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/service/eventual-consistency-monitoring.service.go`
- `event-driven-platform/src/features/idempotent-consumers/contracts/idempotent-consumers.types.go`
- `event-driven-platform/src/features/idempotent-consumers/domain/rules/idempotent-consumers.rules.go`
- `event-driven-platform/src/features/idempotent-consumers/infrastructure/adapters/idempotent-consumers.memory.repository.adapter.go`
- `event-driven-platform/src/features/idempotent-consumers/infrastructure/adapters/idempotent-consumers.postgres.repository.adapter.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go`
- `event-driven-platform/src/features/materialized-views/domain/rules/materialized-views.rules.go`
- `event-driven-platform/src/features/materialized-views/infrastructure/adapters/materialized-views.postgres.repository.adapter.go`
- `event-driven-platform/src/features/materialized-views/infrastructure/ports/materialized-views.repository.port.go`
- `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_query_unit_test.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/adapters/inmemory_crypto.adapter.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/ports/tenant.repository.port.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/service/multi_tenant.service.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_ingress_suspended_test.go`
- `event-driven-platform/src/features/offset-management/index.go`
- `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.memory.repository.adapter.go`
- `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.postgres.repository.adapter.go`
- `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go`
- `event-driven-platform/src/features/partitioning-strategy/infrastructure/adapters/partition_postgres.adapter.go`
- `event-driven-platform/src/features/replay-mechanism/domain/rules/replay.rules.go`
- `event-driven-platform/src/features/retry-topics/domain/rules/retry-topics.rules.go`
- `event-driven-platform/src/features/retry-topics/infrastructure/adapters/retry-topics.memory.repository.adapter.go`
- `event-driven-platform/src/features/retry-topics/infrastructure/adapters/retry-topics.postgres.repository.adapter.go`
- `event-driven-platform/src/features/schema-evolution/domain/rules/schema-compatibility.rules.go`
- `event-driven-platform/src/features/transactional-outbox/infrastructure/adapters/transactional-outbox.memory.repository.adapter.go`
- `event-driven-platform/src/features/transactional-outbox/infrastructure/adapters/transactional-outbox.postgres.repository.adapter.go`
- `event-driven-platform/src/features/transactional-outbox/infrastructure/ports/transactional-outbox.repository.port.go`
- `event-driven-platform/src/infra/observability/metrics/metrics.go`
- `event-driven-platform/src/shared/errors/application.error.go`
- `internal-developer-platform/src/app/bridges/bridges_test.go`
- `internal-developer-platform/src/app/bridges/workload__imagesecurity.bridge.go`
- `internal-developer-platform/src/features/cost-allocation/internal/domain/rules/cost-allocation.allocation.rules.go`
- `internal-developer-platform/src/features/cost-allocation/internal/infrastructure/adapters/cost-allocation.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_postgres_test.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/service/deployment-orchestrator.service.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/service/deployment-strategies.service.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/api/cli/v1/disaster-recovery.cli.handler.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.cloud.adapter.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.gcp.adapter.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.memory.repository.adapter.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.controlplane.http.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/service/environment-management.service.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/rules/gitops-reconciliation.rules.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/ports/gitops-reconciliation.repository.port.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_rollback_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go`
- `internal-developer-platform/src/features/identity-integration/internal/api/rest/v1/identity-integration.rest.handler.go`
- `internal-developer-platform/src/features/identity-integration/internal/domain/rules/identity-integration.rules.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.memory.repository.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/ports/identity-integration.ports.go`
- `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go`
- `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.scanner.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/index.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.k8s.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.kms.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.memory.repository.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/kubernetes-workload-provisioning.module.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_integration_test.go`
- `internal-developer-platform/src/features/platform-regime/internal/contracts/platform-regime.types.go`
- `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/adapters/policy.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/contracts/role-based-access-control.types.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/domain/machines/role-based-access-control.machine.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/domain/rules/role-based-access-control.rules.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.memory.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/ports/role-based-access-control.repository.port.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/queries/role-based-access-control.queries.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go`
- `internal-developer-platform/src/features/role-based-access-control/role-based-access-control.module.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/domain/rules/self-service-provisioning.rules.go`
- `internal-developer-platform/src/features/service-catalog/index.go`
- `internal-developer-platform/src/features/service-catalog/internal/service/service-catalog.service.go`
- `internal-developer-platform/src/features/service-catalog/service-catalog.module.go`
- `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go`
- `internal-developer-platform/src/infra/clients/kms/mock_kms.go`
- `internal-developer-platform/src/infra/middleware/idempotency.middleware.go`
- `internal-developer-platform/src/infra/observability/instrument/snapshot.go`
- `internal-developer-platform/src/shared/kernel/kernel.go`
- `knowledge-graph-platform/src/features/graph-data-modeling/infrastructure/adapters/graph-data-modeling.repository.adapter.go`
- `knowledge-graph-platform/src/features/graph-data-modeling/service/graph-data-modeling.service.go`
- `knowledge-graph-platform/src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | IsPrint, Read, byte, Sum256, rand, ... |
| `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go` | err, action, payload, occurredAt, keyID, ... |
| `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | item, ctx, IsAuditIDChained, tenantID, auditID |
| `distributed-transaction-engine/src/features/audit-trail/tests/rules_test.go` | hash1, hash2, key, err, t, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/domain/rules/authentication-authorization.rules.go` | HashAPIKeySecret, providerSecret, ValidateWebhookSignature, payload, sum, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | ctx, record, SaveAuthDecision, err |
| `distributed-transaction-engine/src/features/authentication-authorization/service/authentication-authorization.service.go` | want, containsString, value, values |
| `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go` | outcome, stepID, ok, sagaID, p, ... |
| `distributed-transaction-engine/src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go` | errorMessage, resBytes, resBytes, UpdateStepOutcome, stepID, ... |
| `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.types.go` | ErrorMessage, CompensationKey, DelayMillis, BusinessDeadline, RetryAfterHeader, ... |
| `distributed-transaction-engine/src/features/compensation-retry/domain/machines/compensation-retry.machine.go` | CompensationRetryMachine, NewCompensationRetryMachine |
| `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go` | pausedStepTypes, exists, tenantID, ResumeStepType, key, ... |
| `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go` | r, sagaID, UpdateStatus, rows, ctx, ... |
| `distributed-transaction-engine/src/features/compensation-retry/infrastructure/ports/compensation-retry.repository.port.go` | RepositoryPort |
| `distributed-transaction-engine/src/features/compensation-retry/service/compensation-retry.service.go` | ctx, Evaluate, ctx, deps, r, ... |
| `distributed-transaction-engine/src/features/compensation-retry/tests/compensation-retry.integration_test.go` | t, cases, deadline, tc, m, ... |
| `distributed-transaction-engine/src/features/crash-recovery/tests/crash-recovery.rules_test.go` | closure@39, tc, TestIncarnationIDGeneration, testCases, t |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go` | trimmed, sanitized, sanitized, SanitizeDiagnosticMessage, sanitized, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | DispositionType |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go` | tenantID, found, state, idempotencyKey, FindExecutionState |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | tenantID, actorID, exists, tenantID, secondApproverID, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go` | retReason, tenantID, retSecondApprover, id, retCorrKey, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | b, GenerateSpanID, b, GenerateTraceID, swallowedErr1, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | ctx, SaveDeepSession, record, err |
| `distributed-transaction-engine/src/features/distributed-tracing/service/distributed-tracing.service.go` | TenantID, input, closure@50, TraceparentHeader, valid, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | existing, key, epoch, existing, Release, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/tests/fencing-tokens.scenario_test.go` | err, resource, t, expireLease, tenant, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/domain/rules/idempotency-keys.rules.go` | DeriveDownstreamKey, combined, sum, stepID, rootKey |
| `distributed-transaction-engine/src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.memory.repository.adapter.go` | exists, rec, state, operationID, k, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/tests/idempotency-keys.rules_test.go` | TestRules_DeriveDownstreamKey, rootKey, key2, stepID, keyOtherStep, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/contracts/inbox-deduplication.types.go` | InboxMessageStatus |
| `distributed-transaction-engine/src/features/inbox-deduplication/domain/rules/inbox-deduplication.rules.go` | incomingHash, IsIntegrityMismatch, storedHash, incomingHash, IsSafeDuplicate, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/index.go` | db, PostgresAdapter, NewPostgresAdapter |
| `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go` | externalID, msg, copied, mu, MemoryInboxDeduplicationRepositoryAdapter, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go` | ctx, payloadBytes, rows, externalID, tenantID, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/ports/inbox-deduplication.repository.port.go` | InboxDeduplicationRepositoryPort |
| `distributed-transaction-engine/src/features/inbox-deduplication/service/inbox-deduplication.service.go` | span, GetRecord, closure@109, handlerName, handlerGen, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go` | VisualState, ActionStatus, ScopeType, ActionType, SessionStatus |
| `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | UpdateActionPreviewStatus, ctx, status, entry, ctx, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go` | GetActionPreview, db, ctx, CreateStreamSession, ctx, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/infrastructure/ports/operational-dashboard.repository.port.go` | DashboardRepositoryPort |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go` | tenantID, external, pubID, err, sagaID, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go` | itoa, value, encoded |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | branchID, key, UpdateBranchOutcome, expectedVersion, state, ... |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go` | res, UpdateGroupCAS, tx, outBytes, inBytes, ... |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go` | ParallelExecutionRepositoryPort |
| `distributed-transaction-engine/src/features/parallel-execution/service/parallel-execution.service.go` | ctx, executeCommand, tenantID, groupID, sagaID, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go` | k, nextStatus, tenantID, GetAnomalyBySaga, sagaID, ... |
| `distributed-transaction-engine/src/features/retry-policies/contracts/retry-policies.types.go` | BackoffAlgorithm |
| `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go` | tenantID, policyName, exists, GetPolicy, stepID, ... |
| `distributed-transaction-engine/src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go` | tenantID, p, retryAfter, errFp, row, ... |
| `distributed-transaction-engine/src/features/retry-policies/infrastructure/ports/retry-policies.repository.port.go` | RepositoryPort |
| `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.types.go` | err, ComputePayloadHash, payload, raw, hash |
| `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | DeriveForwardIdempotencyKey, stepID, sagaID |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go` | mu, storeByPubID, key, key, UpdateSagaState, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/ports/saga-orchestration.repository.port.go` | SagaRepositoryPort |
| `distributed-transaction-engine/src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go` | key, exists, GetScheduleByID, id, ctx, ... |
| `distributed-transaction-engine/src/features/sequential-execution/contracts/sequential-execution.types.go` | hash, bytes, ComputePayloadHash, err, payload |
| `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | MemorySequentialExecutionRepositoryAdapter, sagaID, exists, output, key, ... |
| `distributed-transaction-engine/src/features/sequential-execution/infrastructure/ports/sequential-execution.repository.port.go` | SequentialExecutionRepositoryPort |
| `distributed-transaction-engine/src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | principalTenantID, verifiedMemberships, membership, memberships, buildMembershipSet |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go` | prefix, NewPublicID, err, random |
| `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quota.service.go` | err, tenantID, tenant, err, decision, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.schema.go` | firstMatch, rest, matched |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go` | ExportLink, ExpiresAt, MaskRule, Token |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | SanitizeErrorMessage, runes, closure@46, state, raw, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go` | digest, injected, tqlVersion, registryVersion, HashTimelineQuery, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | marshalCanonical, encoded, node |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | publicID, ctx, ctx, sq, key, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go` | replacer, text, escapeLikePrefix |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go` | Digest, encoded, random, err, text, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.service.go` | CreateExportLink, transactionID, ctx, principal, token, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go` | expectedVersion, currentState, createdAt, auditPublicID, updatedAt, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go` | clone, sagaID, GetState, key, exists, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | valBytes, partitionKey, valBytes, topic, msg, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go` | cpy, ctx, ConfirmPublishedBatch, tenantID, e, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.scenario_test.go` | ctx, headers, key, payload, PublishMessage, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.schema_test.go` | sagaID, validOutboxInput, key |
| `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.schema.go` | canonicalData, steps, ComputeSpecHash, hash, name, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/service/workflow-definitions.service.go` | i, old, s, res, res, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/index.go` | proposerID, ValidateMakerChecker, approverID |
| `distributed-transaction-engine/src/infra/auth/middleware.go` | value, want, jsonStringEquals, raw |
| `distributed-transaction-engine/src/infra/chassis/chassis_hardening_test.go` | key, t, err, signedToken, encoded, ... |
| `distributed-transaction-engine/src/infra/config/database_config.go` | escaped, value, quoteDSNValue |
| `distributed-transaction-engine/src/infra/database/checksums.go` | content, digest, FileChecksum |
| `distributed-transaction-engine/src/infra/observability/layers.go` | spans, isLookupLayer, span, code, layer, ... |
| `distributed-transaction-engine/src/infra/observability/logger.go` | val, Any, key |
| `distributed-transaction-engine/src/infra/observability/middleware.go` | generateRandomHex, b, envelope, extractErrorEnvelope, byteLen, ... |
| `distributed-transaction-engine/src/infra/observability/redact.go` | raw, SanitizeText, rule, runes, cleaned, ... |
| `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go` | t, TestLayerFromPath, tc, cases, location |
| `distributed-transaction-engine/src/shared/errors/application.error.go` | NewTenantRejectedError, canonicalCode, RetryAfterSeconds, Retryable, message, ... |
| `event-driven-platform/messaging/engine/producers/kafka/kafka_producer_adapter.go` | key, topic, ctx, headers, err, ... |
| `event-driven-platform/src/features/audit-trail/domain/rules/audit-trail.rules.go` | computed, err, raw, SignCheckpointAnchor, canonicalPayload, ... |
| `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.memory.repository.adapter.go` | tenantID, ok, GetBackpressureRecord, tenantID, ctx, ... |
| `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.postgres.repository.adapter.go` | createdAt, err, ctx, span, ctx, ... |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter.go` | PauseConnector, path, baseURL, body, name, ... |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/mock_kafka_connect.adapter.go` | PauseConnector, connectors, MockKafkaConnectAdapter, connectorName, RestartConnector, ... |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/testutil_test.go` | writeFile, p, c |
| `event-driven-platform/src/features/cdc-integration/infrastructure/ports/kafka_connect.port.go` | KafkaConnectPort |
| `event-driven-platform/src/features/consumer-groups/index.go` | groupID, ctx, tenantID, ListMembers |
| `event-driven-platform/src/features/consumer-groups/infrastructure/adapters/consumer-groups.memory.repository.adapter.go` | Heartbeat, groupID, ctx, exists, members, ... |
| `event-driven-platform/src/features/consumer-groups/infrastructure/adapters/consumer-groups.postgres.repository.adapter.go` | err, partitions, generationID, ctx, groupID, ... |
| `event-driven-platform/src/features/cqrs/infrastructure/adapters/cqrs.postgres.repository.adapter.go` | id, ctx, status, span, token, ... |
| `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.schema.go` | errorCode, ComputeErrorFingerprint, failureReason, raw, sum |
| `event-driven-platform/src/features/dead-letter-handling/index.go` | reason, Feature, aggregateType, svc, ctx, ... |
| `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.memory.repository.adapter.go` | IsKeyParked, exists, consumerGroup, rec, key, ... |
| `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.postgres.repository.adapter.go` | consumerGroup, IsKeyParked, handlerID, aggregateID, ctx, ... |
| `event-driven-platform/src/features/dead-letter-handling/infrastructure/ports/dead-letter-handling.repository.port.go` | DeadLetterRepositoryPort |
| `event-driven-platform/src/features/dead-letter-handling/service/dead-letter-handling.service.go` | aggregateID, stateMachine, DiscardEvent, handlerID, record, ... |
| `event-driven-platform/src/features/distributed-tracing/contracts/distributed-tracing.schema.go` | ExtractTraceContextCommand, AttachAsChild, prefix, Carrier, b, ... |
| `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go` | attachAsChild, cmd, rawHeader, ctx, spanBytes, ... |
| `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.schema.go` | b, prefix, GeneratePublicID |
| `event-driven-platform/src/features/domain-event-design/contracts/domain-event-design.types.go` | CurrentVersion, AggregateID, AggregateRootVersion, IsTerminal, SourceService, ... |
| `event-driven-platform/src/features/domain-event-design/domain/rules/domain-event-design.rules.go` | raw, causationID, ComputeCausalPathHash, eventID, depth, ... |
| `event-driven-platform/src/features/domain-event-design/infrastructure/adapters/domain-event-design.postgres.repository.adapter.go` | ctx, entry, now, ctx, err, ... |
| `event-driven-platform/src/features/domain-event-design/infrastructure/ports/domain-event-design.repository.port.go` | DomainEventRepositoryPort |
| `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_unit_test.go` | key, aggID, aggType, ok, GetAggregateVersion, ... |
| `event-driven-platform/src/features/encryption/domain/rules/encryption.rules.go` | sealed, ComputeBlindIndex, aad, gcm, tagBytes, ... |
| `event-driven-platform/src/features/encryption/index.go` | db, EncryptionService, repo, NewEncryptionService, masterSecret, ... |
| `event-driven-platform/src/features/encryption/service/encryption.service.go` | sec, repo, sec, masterSecret, hash, ... |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.schema.go` | b, prefix, ValidateAuditPublicID, GeneratePublicID, publicID, ... |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go` | EventAuthorizationRepository |
| `event-driven-platform/src/features/event-authorization/infrastructure/adapters/event-authorization.postgres.repository.adapter.go` | tenantID, a, p, SavePolicy, err, ... |
| `event-driven-platform/src/features/event-authorization/infrastructure/ports/event-authorization.repository.port.go` | EventAuthorizationRepositoryPort |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.schema.go` | GeneratePublicID, publicID, prefix, b, err, ... |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go` | IncidentSeverity |
| `event-driven-platform/src/features/event-operations-dashboard/infrastructure/adapters/event-operations-dashboard.postgres.repository.adapter.go` | SaveHopTelemetry, t, err, GetTriageLogByPublicID, ctx, ... |
| `event-driven-platform/src/features/event-ordering-protection/domain/rules/event-ordering-protection.rules.go` | sum, payload, ComputePayloadHash |
| `event-driven-platform/src/features/event-ordering-protection/infrastructure/adapters/event-ordering-protection.memory.repository.adapter.go` | r, aggID, handler, list, group, ... |
| `event-driven-platform/src/features/event-ordering-protection/infrastructure/adapters/event-ordering-protection.postgres.repository.adapter.go` | aggType, err, aggID, ctx, handler, ... |
| `event-driven-platform/src/features/event-schema-registry/infrastructure/adapters/event-schema-registry.repository.adapter.go` | id, tenantID, schema, key, ctx, ... |
| `event-driven-platform/src/features/event-versioning/contracts/event-versioning.schema.go` | s, NormalizeString |
| `event-driven-platform/src/features/eventual-consistency-monitoring/service/eventual-consistency-monitoring.service.go` | GetActiveIncidents, viewName, tenantID, ctx |
| `event-driven-platform/src/features/idempotent-consumers/contracts/idempotent-consumers.types.go` | AggregateID, IsParked, AggregateProjectionState, LastPayloadHash, AggregateType, ... |
| `event-driven-platform/src/features/idempotent-consumers/domain/rules/idempotent-consumers.rules.go` | IsContentHashConsistent, newHash, existingHash |
| `event-driven-platform/src/features/idempotent-consumers/infrastructure/adapters/idempotent-consumers.memory.repository.adapter.go` | GetProjection, aggregateType, key, offset, tenantID, ... |
| `event-driven-platform/src/features/idempotent-consumers/infrastructure/adapters/idempotent-consumers.postgres.repository.adapter.go` | ctx, GetProjection, aggregateID, handlerID, ctx, ... |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go` | PeriodStatus |
| `event-driven-platform/src/features/materialized-views/domain/rules/materialized-views.rules.go` | viewName, seq, FormatConsistencyToken |
| `event-driven-platform/src/features/materialized-views/infrastructure/adapters/materialized-views.postgres.repository.adapter.go` | ctx, ctx, res, GetRebuildLog, aggID, ... |
| `event-driven-platform/src/features/materialized-views/infrastructure/ports/materialized-views.repository.port.go` | ViewRepositoryPort |
| `event-driven-platform/src/features/materialized-views/service/materialized-views.service.go` | viewName, ctx, total, ctx, ReconcileAggregateContributions, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_query_unit_test.go` | ViewRepositoryPort, missingViewRepo, GetViewByName |
| `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/adapters/inmemory_crypto.adapter.go` | ciphertext, raw, deriveKey, h |
| `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/ports/tenant.repository.port.go` | TenantRepositoryPort |
| `event-driven-platform/src/features/multi-tenant-event-isolation/service/multi_tenant.service.go` | EncryptSubjectField, ctx, ctx, periodKey, subjectID, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_ingress_suspended_test.go` | RegisterTenant, GetTenant, UpdateQuotaBudget, tenant, AppendAuditLog, ... |
| `event-driven-platform/src/features/offset-management/index.go` | topic, ctx, groupID, EvaluateLag, rate, ... |
| `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.memory.repository.adapter.go` | partition, rec, mu, exists, MemoryOffsetManagementAdapter, ... |
| `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.postgres.repository.adapter.go` | list, PostgresOffsetManagementAdapter, db, err, log, ... |
| `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go` | TopicClass |
| `event-driven-platform/src/features/partitioning-strategy/infrastructure/adapters/partition_postgres.adapter.go` | tenantID, ctx, migrationID, err, row, ... |
| `event-driven-platform/src/features/replay-mechanism/domain/rules/replay.rules.go` | timestamp, GenerateReplayConsumerGroup, targetProjection |
| `event-driven-platform/src/features/retry-topics/domain/rules/retry-topics.rules.go` | effectName, raw, hash, DeriveDeterministicIdempotencyKey, eventID, ... |
| `event-driven-platform/src/features/retry-topics/infrastructure/adapters/retry-topics.memory.repository.adapter.go` | UpdateRetryStatus, rec, status, ctx, id, ... |
| `event-driven-platform/src/features/retry-topics/infrastructure/adapters/retry-topics.postgres.repository.adapter.go` | id, status, UpdateRetryStatus, row, ctx, ... |
| `event-driven-platform/src/features/schema-evolution/domain/rules/schema-compatibility.rules.go` | b, err, raw, v, canonicalJSON |
| `event-driven-platform/src/features/transactional-outbox/infrastructure/adapters/transactional-outbox.memory.repository.adapter.go` | idempotencyKey, rec, key, errMessage, existingID, ... |
| `event-driven-platform/src/features/transactional-outbox/infrastructure/adapters/transactional-outbox.postgres.repository.adapter.go` | ctx, processedAt, err, err, err, ... |
| `event-driven-platform/src/features/transactional-outbox/infrastructure/ports/transactional-outbox.repository.port.go` | OutboxRepositoryPort |
| `event-driven-platform/src/infra/observability/metrics/metrics.go` | s, escapeHelp |
| `event-driven-platform/src/shared/errors/application.error.go` | ApplicationError, Retryable, NewTimeoutError, Message, message, ... |
| `internal-developer-platform/src/app/bridges/bridges_test.go` | reason, sessionID, GetServiceOwner, ForceRevokeIdentitySession, tenantID, ... |
| `internal-developer-platform/src/app/bridges/workload__imagesecurity.bridge.go` | res, CheckImageAdmission, tenantID, digest, repo, ... |
| `internal-developer-platform/src/features/cost-allocation/internal/domain/rules/cost-allocation.allocation.rules.go` | values, mapToLineKey, wanted, value, EvaluateInputsHash, ... |
| `internal-developer-platform/src/features/cost-allocation/internal/infrastructure/adapters/cost-allocation.postgres.repository.adapter.go` | err, raw, mapToPublicID |
| `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_postgres_test.go` | randomSuffix, repo, prefix, db, TestPortConformance_PostgresAdapter, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/service/deployment-orchestrator.service.go` | buf, generateRunID |
| `internal-developer-platform/src/features/deployment-strategies/internal/service/deployment-strategies.service.go` | tenantID, ctx, planID, GetPlan |
| `internal-developer-platform/src/features/disaster-recovery/internal/api/cli/v1/disaster-recovery.cli.handler.go` | NewDisasterRecoveryCLIHandler, baseURL, token, tenantID, NewDisasterRecoveryCLIHandlerWithConfig |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.cloud.adapter.go` | primaryRegion, ctx, drRegion, dbInstance, InitiateFailbackSwitchover, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.gcp.adapter.go` | planName, topology, ctx, LockRoutingPolicy, planName, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.memory.repository.adapter.go` | GetRestoreOpByID, op, p, planID, ctx, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.postgres.repository.adapter.go` | err, SavePlan, plan, ctx |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go` | matchesProtectedLiteral, lit, allowed, val, literals |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.controlplane.http.adapter.go` | ctx, branchName, resp, err, req, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.adapter.go` | LinkedBilling, expectedBilling, projectID, tenantID, audience, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go` | tenantRef, projectID, closure@245, GetPreviewByKey, err, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.repository.adapter.go` | rec, generatePublicID, fromStatus, closure@79, reason, ... |
| `internal-developer-platform/src/features/environment-management/internal/service/environment-management.service.go` | prefix, newID, b |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go` | CanAutoSync, DetailedDriftReport, Items, IgnoredCount, HasDrift, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/rules/gitops-reconciliation.rules.go` | signatureHeader, payload, mac, VerifyWebhookHMAC, sigBytes, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.postgres.repository.adapter.go` | record, closure@31, record, ctx, Update, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/ports/gitops-reconciliation.repository.port.go` | ArgoCDClientPort |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go` | closure@157, reconciliationID, InspectDrift, ctx, tenantID |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_rollback_test.go` | manifests, ctx, dryRun, appName, ctx, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go` | RefreshAppsForRepo, t, DiffManifests, apps, revision, ... |
| `internal-developer-platform/src/features/identity-integration/internal/api/rest/v1/identity-integration.rest.handler.go` | prefix, b, newCorrelationFallback |
| `internal-developer-platform/src/features/identity-integration/internal/domain/rules/identity-integration.rules.go` | verifier, ComputePKCES256Challenge, sum |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go` | form, code, ExchangeCode, issuerURL, pkceVerifier, ... |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.memory.repository.adapter.go` | GetIssuerByURL, ok, tenantID, GetRevocationMarker, it, ... |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.postgres.repository.adapter.go` | b, newPGID, prefix |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/ports/identity-integration.ports.go` | IdentityRepositoryPort |
| `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go` | pkceVerifier, claims, CompleteOIDCCallback, tenantID, ctx, ... |
| `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go` | RuleID, FilePath, SecretType, EmbeddedSecretFinding, Description |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.postgres.repository.adapter.go` | tenantID, reason, ctx, closure@380, found, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.scanner.adapter.go` | reason, repository, secrets, imageDigest, imageDigest, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/index.go` | ActivePolicyException, PublicID, ApproverID |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go` | project, repo, fallback, namespace, reason, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.k8s.adapter.go` | quota, SetNamespaceQuota, namespace |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.kms.adapter.go` | EncryptSecret, ctx, plaintext, err, additionalData, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.memory.repository.adapter.go` | ctx, key, primaryKey, GetByIdempotencyKey, tenantID, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.postgres.repository.adapter.go` | record, tier, policy, source, resolveStrategy, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go` | clean, derivePublicID, clean, fallbackID, explicitID |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/kubernetes-workload-provisioning.module.go` | namespace, err, exc, tenantID, GetActiveExceptionForWorkload, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_integration_test.go` | GetActiveExceptionForWorkload, ctx, namespace, workloadName, tenantID |
| `internal-developer-platform/src/features/platform-regime/internal/contracts/platform-regime.types.go` | digest, clean, rawID, hasher, ComputeRegimePolicyPublicID |
| `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/adapters/policy.postgres.repository.adapter.go` | ctx, err, SavePolicy, err, span, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/contracts/role-based-access-control.types.go` | FederationHandshake, SourceTenantID, ExpiresAtUnix, TargetTenantID, Signature |
| `internal-developer-platform/src/features/role-based-access-control/internal/domain/machines/role-based-access-control.machine.go` | TransitionGrantStatus, event, current, GrantTransitionEvent |
| `internal-developer-platform/src/features/role-based-access-control/internal/domain/rules/role-based-access-control.rules.go` | provided, hs, expected, err, now, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go` | event, jiraToken, jiraEndpoint, EnqueueAuditEvent, NewHTTPBreakGlassTicketAdapter, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.memory.repository.adapter.go` | subjectID, GetUserRoles, closure@176, ctx, tenantID |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.postgres.repository.adapter.go` | ctx, role, tenantID, ctx, ctx, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/ports/role-based-access-control.repository.port.go` | OIDCIntrospectorPort |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/queries/role-based-access-control.queries.go` | key, BuildSetexCommand, BuildExistsCommand, value, key, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go` | i, r, tenantID, provided, fn, ... |
| `internal-developer-platform/src/features/role-based-access-control/role-based-access-control.module.go` | ctx, reason, sessionID, ForceRevokeIdentitySession, subjectID, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/domain/rules/self-service-provisioning.rules.go` | SelectAlternateZoneOrFamily, userID, allowedZones, requestID, failedZone, ... |
| `internal-developer-platform/src/features/service-catalog/index.go` | Name, ID, Status, Owner, CatalogServiceSummary |
| `internal-developer-platform/src/features/service-catalog/internal/service/service-catalog.service.go` | ctx, closure@60, tenantID, id, GetService |
| `internal-developer-platform/src/features/service-catalog/service-catalog.module.go` | tenantID, ctx, GetServiceOwner, serviceID, desc, ... |
| `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go` | stringsReplaceAll, old, replacement, res, res, ... |
| `internal-developer-platform/src/infra/clients/kms/mock_kms.go` | key, keyURI, RegisterKey |
| `internal-developer-platform/src/infra/middleware/idempotency.middleware.go` | buildIdempotencyKey, key, r, principal, tenant |
| `internal-developer-platform/src/infra/observability/instrument/snapshot.go` | mac, DataClass, val, class, redactValue, ... |
| `internal-developer-platform/src/shared/kernel/kernel.go` | Error |
| `knowledge-graph-platform/src/features/graph-data-modeling/infrastructure/adapters/graph-data-modeling.repository.adapter.go` | node, id, tenantID, ctx, GetNodeByID, ... |
| `knowledge-graph-platform/src/features/graph-data-modeling/service/graph-data-modeling.service.go` | id, ctx, tenantID, GetNode |
| `knowledge-graph-platform/src/shared/errors/application.error.go` | message, NewNotFoundError |

## Connected Communities

- **v1/handlers +101 dirs** (121 cross-edges)
- **infrastructure/adapters +68 dirs** (100 cross-edges)
- **workflow-definitions/tests +53 dirs** (73 cross-edges)
- **infra/observability +45 dirs** (51 cross-edges)
- **infra/observability +86 dirs** (38 cross-edges)
- **. +41 dirs** (37 cross-edges)
- **domain/rules +73 dirs** (36 cross-edges)
- **infrastructure/adapters +23 dirs** (26 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (23 cross-edges)
- **infrastructure/adapters +64 dirs** (21 cross-edges)
- **v1/handlers +59 dirs** (20 cross-edges)
- **infra/observability +25 dirs · SetStatus** (16 cross-edges)
- **dead-letter-queue/tests +68 dirs** (16 cross-edges)
- **transactional-outbox/tests +40 dirs** (14 cross-edges)
- **clients/certificates +32 dirs** (12 cross-edges)
- **infrastructure/adapters +10 dirs** (12 cross-edges)
- **internal/contracts +12 dirs** (12 cross-edges)
- **infrastructure/adapters +26 dirs** (10 cross-edges)
- **clients/gateway +22 dirs** (8 cross-edges)
- **internal/contracts +14 dirs** (7 cross-edges)
- **clients/kms +13 dirs** (5 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (5 cross-edges)
- **. +4 dirs · PruneApplied** (4 cross-edges)
- **internal/infrastructure** (4 cross-edges)
- **infrastructure/adapters +37 dirs** (4 cross-edges)
- **infrastructure/adapters +8 dirs** (4 cross-edges)
- **infrastructure/adapters +39 dirs** (4 cross-edges)
- **infrastructure/adapters +28 dirs** (4 cross-edges)
- **infrastructure/adapters · ListProjects** (3 cross-edges)
- **infrastructure/adapters +11 dirs** (3 cross-edges)
- **v1/handlers +47 dirs** (3 cross-edges)
- **v1/handlers +4 dirs · NewConflictError** (3 cross-edges)
- **domain/machines +2 dirs** (3 cross-edges)
- **features/cost-allocation · compliantInput** (2 cross-edges)
- **rest/v1 +5 dirs** (2 cross-edges)
- **infra/config +14 dirs** (2 cross-edges)
- **rest/v1 +3 dirs** (2 cross-edges)
- **features/gitops-reconciliation · DiffManifests** (2 cross-edges)
- **infrastructure/adapters · withTenantTx** (2 cross-edges)
- **domain/rules +4 dirs** (1 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (1 cross-edges)
- **infra/observability +3 dirs** (1 cross-edges)
- **infra/database +15 dirs** (1 cross-edges)
- **infra/config +49 dirs** (1 cross-edges)
- **features/partitioning-strategy · TestPartitionMigrationMachine_V…** (1 cross-edges)
- **clients/resilience +8 dirs** (1 cross-edges)
- **infra/observability +1 dirs · LoadTracingSettings** (1 cross-edges)
- **environment-management/internal · call** (1 cross-edges)
- **. +2 dirs · writeError** (1 cross-edges)
- **infrastructure/adapters · ListExpiredPreviews** (1 cross-edges)
- **features/compensation-retry · DetermineEscalation** (1 cross-edges)
- **graph-data-modeling/contracts +2 dirs** (1 cross-edges)
- **features/cost-allocation · runRepositoryConformance** (1 cross-edges)
- **infrastructure/adapters +7 dirs** (1 cross-edges)
- **app/bridges +41 dirs** (1 cross-edges)
- **features/cost-allocation · BuildModule** (1 cross-edges)
- **features/materialized-views · GetViewByName** (1 cross-edges)
- **domain/rules +51 dirs** (1 cross-edges)
- **features/distributed-tracing · ParseW3CTraceparent** (1 cross-edges)
- **infrastructure/adapters +2 dirs · runStateConformance** (1 cross-edges)
- **features/encryption** (1 cross-edges)
- **infra/config +27 dirs** (1 cross-edges)
- **cmd/idp +4 dirs** (1 cross-edges)
- **. +3 dirs · ParseRetryAfter** (1 cross-edges)
- **features/tenant-isolation · TestEvaluateAdmissionTableIsExh…** (1 cross-edges)
- **role-based-access-control/tests +5 dirs** (1 cross-edges)
- **identity-integration/internal · CompleteOIDCCallbackWithToken** (1 cross-edges)
- **shared/middleware +10 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-372")
explore(operation:"context", task:"understand infra/observability +177 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
