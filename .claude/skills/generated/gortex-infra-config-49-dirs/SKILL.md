---
name: gortex-infra-config-49-dirs
description: "Work in the infra/config +49 dirs area — 978 symbols across 61 files (78% cohesion)"
---

# infra/config +49 dirs

978 symbols | 61 files | 78% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/compensation-engine/tests/compensation.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/compensation-retry/tests/compensation-retry.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go`
- `distributed-transaction-engine/src/features/fencing-tokens/tests/fencing-tokens.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/tests/inbox-deduplication.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/sequential-execution/tests/sequential-execution.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/sequential-execution/tests/sequential-execution.tracing_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.postgres.integration_test.go`
- `distributed-transaction-engine/src/infra/chassis/health.go`
- `distributed-transaction-engine/src/infra/config/auth_config.go`
- `distributed-transaction-engine/src/infra/config/config.go`
- `distributed-transaction-engine/src/infra/config/config_test.go`
- `distributed-transaction-engine/src/infra/config/database_config.go`
- `distributed-transaction-engine/src/infra/config/messaging_config.go`
- `distributed-transaction-engine/src/infra/config/parallel_config.go`
- `distributed-transaction-engine/src/infra/database/dsn_test.go`
- `distributed-transaction-engine/src/infra/database/migrator_test.go`
- `distributed-transaction-engine/src/infra/observability/sqltrace.go`
- `distributed-transaction-engine/tests/chaos/harness_test.go`
- `event-driven-platform/src/features/backpressure/tests/backpressure_integration_test.go`
- `event-driven-platform/src/features/cdc-integration/tests/cdc_integration_test.go`
- `event-driven-platform/src/features/consumer-groups/tests/consumer_groups_integration_test.go`
- `event-driven-platform/src/features/dead-letter-handling/tests/dead_letter_handling_real_integration_test.go`
- `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_integration_test.go`
- `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_integration_test.go`
- `event-driven-platform/src/features/encryption/tests/encryption_integration_test.go`
- `event-driven-platform/src/features/event-authorization/tests/event_authorization_integration_test.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_integration_test.go`
- `event-driven-platform/src/features/event-operations-dashboard/tests/event_operations_dashboard_integration_test.go`
- `event-driven-platform/src/features/event-ordering-protection/tests/event_ordering_protection_integration_test.go`
- `event-driven-platform/src/features/event-versioning/tests/event_versioning_integration_test.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go`
- `event-driven-platform/src/features/idempotent-consumers/tests/idempotent_consumers_integration_test.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_integration_test.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_isolation_integration_test.go`
- `event-driven-platform/src/features/offset-management/tests/offset_management_integration_test.go`
- `event-driven-platform/src/features/partitioning-strategy/tests/partition_integration_test.go`
- `event-driven-platform/src/features/replay-mechanism/tests/replay_integration_test.go`
- `event-driven-platform/src/features/retry-topics/tests/retry_policy_integration_test.go`
- `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go`
- `event-driven-platform/src/infra/chassis/config.go`
- `event-driven-platform/src/infra/chassis/runner.go`
- `event-driven-platform/src/infra/config/config.go`
- `event-driven-platform/src/infra/config/tests/config_test.go`
- `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_postgres_test.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_management_port_conformance_test.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_management_test.go`
- `internal-developer-platform/src/features/image-security/tests/image_security_full_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_integration_test.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go`
- `internal-developer-platform/src/infra/clients/resilience/resilience_test.go`
- `internal-developer-platform/src/infra/config/config.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Getenv, Parse, Open, WithTimeout, Atoi |
| `distributed-transaction-engine/src/features/compensation-engine/tests/compensation.postgres.integration_test.go` | getRealPostgresDB, dbname, cancel, host, password, ... |
| `distributed-transaction-engine/src/features/compensation-retry/tests/compensation-retry.postgres.integration_test.go` | connStr, db, adapter, TestPostgres_Integration, err, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go` | state, FindExecutionState, tenantID, ctx, NewPostgresIdempotencyLedgerAdapter, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go` | found, parsed, key, got, err, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/tests/fencing-tokens.postgres.integration_test.go` | dbname, dbname, err, tracer, user, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go` | db, NewPostgresInboxDeduplicationRepositoryAdapter |
| `distributed-transaction-engine/src/features/inbox-deduplication/tests/inbox-deduplication.postgres.integration_test.go` | msgID, err, host, dbname, ctx, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go` | file, err, parsed, err, admin, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.postgres.integration_test.go` | err, err, err, openScratchInbox, migration, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go` | base, err, closure@36, closure@40, base, ... |
| `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go` | password, password, ctx, err, dbname, ... |
| `distributed-transaction-engine/src/features/sequential-execution/tests/sequential-execution.postgres.integration_test.go` | dbname, port, host, db, host, ... |
| `distributed-transaction-engine/src/features/sequential-execution/tests/sequential-execution.tracing_test.go` | err, err, traceID, sagaID, ctx, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | parsed, closure@77, admin, err, err, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.postgres.integration_test.go` | password, err, openScratchOutboxDB, dbname, password, ... |
| `distributed-transaction-engine/src/infra/chassis/health.go` | cancel, probeCtx, err, dialer, connection, ... |
| `distributed-transaction-engine/src/infra/config/auth_config.go` | err, values, leeway, value, firstSet, ... |
| `distributed-transaction-engine/src/infra/config/config.go` | dbPassword, ServerConfig, PollerConfig, enabled, Name, ... |
| `distributed-transaction-engine/src/infra/config/config_test.go` | cfg, t, TestParallelConfig_DefaultsToThirtyTwoAndHonoursValidOverrides, cfg, cfg, ... |
| `distributed-transaction-engine/src/infra/config/database_config.go` | enforced, ApplyEnvironment, value, auto, root |
| `distributed-transaction-engine/src/infra/config/messaging_config.go` | RelayInterval, Manifest, file, err, tlsFlag, ... |
| `distributed-transaction-engine/src/infra/config/parallel_config.go` | ConcurrencyLimit |
| `distributed-transaction-engine/src/infra/database/dsn_test.go` | TestDSNConnectsWithAPasswordThatWouldBreakAnUnquotedConnectionString, role, err, t, base, ... |
| `distributed-transaction-engine/src/infra/database/migrator_test.go` | results, replica, err, runErr, parsed, ... |
| `distributed-transaction-engine/src/infra/observability/sqltrace.go` | ctx, Ping, pinger, ok |
| `distributed-transaction-engine/tests/chaos/harness_test.go` | base, name, db, err, parsed, ... |
| `event-driven-platform/src/features/backpressure/tests/backpressure_integration_test.go` | getBackpressureTestDB, dbURL, err, dbURL, err, ... |
| `event-driven-platform/src/features/cdc-integration/tests/cdc_integration_test.go` | pingErr, dsn, getCDCTestDB, err, t, ... |
| `event-driven-platform/src/features/consumer-groups/tests/consumer_groups_integration_test.go` | dbURL, getTestDatabase, err, err, t, ... |
| `event-driven-platform/src/features/dead-letter-handling/tests/dead_letter_handling_real_integration_test.go` | db, badID, ctx, TestDeadLetterHandling_Integration_PhysicalCheckConstraints, dbname, ... |
| `event-driven-platform/src/features/distributed-tracing/tests/distributed_tracing_integration_test.go` | dsn, t, getTestDB, dsn, err, ... |
| `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_integration_test.go` | db, dsn, ctx, dsn, dsn, ... |
| `event-driven-platform/src/features/encryption/tests/encryption_integration_test.go` | getTestDB, cancel, err, ctx, t, ... |
| `event-driven-platform/src/features/event-authorization/tests/event_authorization_integration_test.go` | t, dsn, ctx, err, dsn, ... |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_integration_test.go` | dsn, err, cancel, ctx, dsn, ... |
| `event-driven-platform/src/features/event-operations-dashboard/tests/event_operations_dashboard_integration_test.go` | db, cancel, t, dsn, err, ... |
| `event-driven-platform/src/features/event-ordering-protection/tests/event_ordering_protection_integration_test.go` | db, pass, testUUID, TestEventOrderingProtection_Integration_ImmutabilityTriggers, TestEventOrderingProtection_Integration_PhysicalCheckConstraints, ... |
| `event-driven-platform/src/features/event-versioning/tests/event_versioning_integration_test.go` | ctx, db, closure@85, t, pass, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go` | getECMTestDB, err, db, t, ctx, ... |
| `event-driven-platform/src/features/idempotent-consumers/tests/idempotent_consumers_integration_test.go` | dbURL, t, dbURL, err, err, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_integration_test.go` | dsn, cancel, err, t, getMVTestDB, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_isolation_integration_test.go` | db, pingErr, err, dsn, getTenantTestDB, ... |
| `event-driven-platform/src/features/offset-management/tests/offset_management_integration_test.go` | db, getOffsetTestDB, err, t, err, ... |
| `event-driven-platform/src/features/partitioning-strategy/tests/partition_integration_test.go` | dsn, err, ctx, db, cancel, ... |
| `event-driven-platform/src/features/replay-mechanism/tests/replay_integration_test.go` | db, t, dbURL, getReplayTestDB, dbURL, ... |
| `event-driven-platform/src/features/retry-topics/tests/retry_policy_integration_test.go` | db, err, ctx, pass, user, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go` | err, getOutboxTestDB, dbURL, dbURL, t, ... |
| `event-driven-platform/src/infra/chassis/config.go` | kafkaBrokers, cfg, serviceName, applyEnvOverrides, host, ... |
| `event-driven-platform/src/infra/chassis/runner.go` | DefaultConfig, ShutdownTimeout, adminHost, publicPort, PublicAddr, ... |
| `event-driven-platform/src/infra/config/config.go` | adminBindAddr, PropagationWaitSeconds, AdminBindAddress, err, URL, ... |
| `event-driven-platform/src/infra/config/tests/config_test.go` | cfg, TestLoadConfig_DefaultFallback, err, t |
| `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_postgres_test.go` | openDatabase, t, err, err, url, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.repository.adapter.go` | rec, tenantID, closure@113, ctx, GetProject, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_management_port_conformance_test.go` | closure@148, t, db, TestEnvironmentManagementPortConformance_MemoryAndPostgres, dbURL, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_management_test.go` | err, other, db, err, TestEnvironmentManagementPostgres_LiveSchemaAndRLS, ... |
| `internal-developer-platform/src/features/image-security/tests/image_security_full_test.go` | got, err, repo, err, err, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_integration_test.go` | dsn, t, dbname, pass, err, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go` | cursor, decodeCursor, val, err |
| `internal-developer-platform/src/infra/clients/resilience/resilience_test.go` | validCancel, TestDeadlineBudgetValidation, validCtx, err, cancel, ... |
| `internal-developer-platform/src/infra/config/config.go` | idWIF, cleaned, appEnv, trimmed, v, ... |

## Connected Communities

- **infrastructure/adapters +37 dirs** (36 cross-edges)
- **workflow-definitions/tests +53 dirs** (24 cross-edges)
- **v1/handlers +101 dirs** (24 cross-edges)
- **dead-letter-queue/tests +68 dirs** (22 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (20 cross-edges)
- **infra/database +15 dirs** (13 cross-edges)
- **infra/observability +177 dirs** (9 cross-edges)
- **v1/handlers +59 dirs** (7 cross-edges)
- **infra/observability +86 dirs** (6 cross-edges)
- **domain/rules +73 dirs** (5 cross-edges)
- **features/sequential-execution · HandleStepCompletion** (5 cross-edges)
- **v1/handlers +47 dirs** (4 cross-edges)
- **features/fencing-tokens · TestIntegration_FencingLeaseLif…** (4 cross-edges)
- **. +12 dirs** (4 cross-edges)
- **transactional-outbox/tests +40 dirs** (4 cross-edges)
- **features/inbox-deduplication · ProcessIncomingMessage** (4 cross-edges)
- **infra/config +27 dirs** (3 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (3 cross-edges)
- **infra/observability +45 dirs** (2 cross-edges)
- **features/environment-management · buildRepositories** (2 cross-edges)
- **infrastructure/adapters +64 dirs** (2 cross-edges)
- **shared/middleware +10 dirs** (2 cross-edges)
- **domain/rules +51 dirs** (2 cross-edges)
- **clients/certificates +32 dirs** (2 cross-edges)
- **clients/kms +13 dirs** (1 cross-edges)
- **features/image-security · BuildModule** (1 cross-edges)
- **features/compensation-retry · NewPostgresCompensationRetryRep…** (1 cross-edges)
- **infrastructure/adapters · ListProjects** (1 cross-edges)
- **infrastructure/adapters +8 dirs** (1 cross-edges)
- **infrastructure/adapters +68 dirs** (1 cross-edges)
- **rest/v1 +5 dirs** (1 cross-edges)
- **. +2 dirs · RelayPending** (1 cross-edges)
- **infrastructure/adapters +26 dirs** (1 cross-edges)
- **features/sequential-execution · EvaluateStepSuccess** (1 cross-edges)
- **cmd/idp +4 dirs** (1 cross-edges)
- **infra/observability +3 dirs** (1 cross-edges)
- **. +41 dirs** (1 cross-edges)
- **features/sequential-execution · TestPostgresSequentialExecution…** (1 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1301")
explore(operation:"context", task:"understand infra/config +49 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
