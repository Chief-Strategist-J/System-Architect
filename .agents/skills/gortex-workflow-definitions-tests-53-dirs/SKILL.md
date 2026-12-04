---
name: gortex-workflow-definitions-tests-53-dirs
description: "Work in the workflow-definitions/tests +53 dirs area — 1675 symbols across 63 files (67% cohesion)"
---

# workflow-definitions/tests +53 dirs

1675 symbols | 63 files | 67% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/authentication-authorization/domain/rules/authentication-authorization.rules.go`
- `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/tests/transaction-state-machine.performance_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/index.go`
- `distributed-transaction-engine/src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.integration_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.performance_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.scenario_test.go`
- `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go`
- `event-driven-platform/src/features/backpressure/tests/backpressure_integration_test.go`
- `event-driven-platform/src/features/cdc-integration/contracts/cdc.types.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/cdc_postgres.adapter.go`
- `event-driven-platform/src/features/dead-letter-handling/tests/dead_letter_handling_real_integration_test.go`
- `event-driven-platform/src/features/encryption/service/encryption.service.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go`
- `event-driven-platform/src/features/event-operations-dashboard/domain/rules/event-operations-dashboard.rules.go`
- `event-driven-platform/src/features/event-versioning/infrastructure/adapters/event-versioning.memory.repository.adapter.go`
- `event-driven-platform/src/features/event-versioning/infrastructure/ports/event-versioning.repository.port.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/contracts/tenant.types.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/adapters/inmemory_crypto.adapter.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/adapters/tenant_postgres.adapter.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_ingress_suspended_test.go`
- `event-driven-platform/src/features/partitioning-strategy/infrastructure/adapters/partition_postgres.adapter.go`
- `event-driven-platform/src/features/retry-topics/infrastructure/adapters/retry-topics.memory.repository.adapter.go`
- `event-driven-platform/src/features/schema-evolution/domain/rules/schema-compatibility.rules.go`
- `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go`
- `event-driven-platform/src/shared/errors/application.error.go`
- `external-call::dep:k8s.io/apimachinery/pkg/util/intstr`
- `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.types.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/domain/machines/deployment-strategies.machine.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/domain/workflows/deployment-strategies.workflow.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/prometheus_analysis.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/service/deployment-strategies.service.go`
- `internal-developer-platform/src/features/deployment-strategies/tests/deployment_strategies_test.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/api/cli/v1/disaster-recovery.cli.handler.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/contracts/disaster-recovery.types.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/domain/workflows/disaster-recovery.workflow.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.cloud.adapter.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.gcp.adapter.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/ports/disaster-recovery.repository.port.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go`
- `internal-developer-platform/src/features/image-security/internal/domain/rules/image-security.rules.go`
- `internal-developer-platform/src/features/image-security/tests/image_security_rules_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/contracts/kubernetes-workload-provisioning.types.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/machines/kubernetes-workload-provisioning.machine.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/workflows/kubernetes-workload-provisioning.workflow.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.gitops.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.k8s.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_integration_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_machine_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go`
- `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go`
- `internal-developer-platform/src/infra/clients/cloudresource/manifest_generator.go`
- `internal-developer-platform/src/infra/clients/cloudresource/types.go`
- `internal-developer-platform/src/infra/clients/gitops/types.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | CommandContext, Sprintf, NewTimer |
| `distributed-transaction-engine/src/features/authentication-authorization/domain/rules/authentication-authorization.rules.go` | ComputeWebhookSignature, msg, nonce, timestamp, payload, ... |
| `distributed-transaction-engine/src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go` | extID, pubID, err, ctx, PauseStepType, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | pauseKey, incKey, incident, ctx, pause, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | rawUUID, AcquireOrTakeover, tenantID, pubID, exists, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go` | msg, key, copied, ctx, InsertInboxRecord, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/tests/transaction-state-machine.performance_test.go` | ctx, totalOps, wg, start, workerID, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/index.go` | repo, NewService, RepositoryPort, Service, MemoryAdapter, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go` | mu, key, item, ctx, hash, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.integration_test.go` | svc, successCount, input, ctx, err, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.performance_test.go` | name, svc, deps, deps, i, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.scenario_test.go` | t, deps, deps, ctx, ctx, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go` | key, bundle, ctx, b, InsertBundle, ... |
| `event-driven-platform/src/features/backpressure/tests/backpressure_integration_test.go` | closure@256, err, repo, i, TestBackpressure_Integration_ConcurrentSaturationContention, ... |
| `event-driven-platform/src/features/cdc-integration/contracts/cdc.types.go` | CDCMode |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/cdc_postgres.adapter.go` | err, err, UpdateWALLag, modeStr, version, ... |
| `event-driven-platform/src/features/dead-letter-handling/tests/dead_letter_handling_real_integration_test.go` | TestDeadLetterHandling_Integration_PostgresQuarantineAndRedrive, result, redriveErr, ctx, err, ... |
| `event-driven-platform/src/features/encryption/service/encryption.service.go` | newKEK, err, pubID, EnsureKEK, ctx, ... |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go` | PauseReason, Status, ExternalID, OldestHeldAgeSeconds, ID, ... |
| `event-driven-platform/src/features/event-operations-dashboard/domain/rules/event-operations-dashboard.rules.go` | now, action, action, action, hops, ... |
| `event-driven-platform/src/features/event-versioning/infrastructure/adapters/event-versioning.memory.repository.adapter.go` | GetSchemaVersion, streamName, streamName, k, GetLatestSchemaVersion, ... |
| `event-driven-platform/src/features/event-versioning/infrastructure/ports/event-versioning.repository.port.go` | EventVersioningRepositoryPort |
| `event-driven-platform/src/features/multi-tenant-event-isolation/contracts/tenant.types.go` | ViolationReason, QuotaCheckResult, MaxQuarantineLimit, QuarantineCount, TenancyTier, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/adapters/inmemory_crypto.adapter.go` | subjectID, gcm, nonce, periodKey, err, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/infrastructure/adapters/tenant_postgres.adapter.go` | tenant, err, res, PostgresTenantRepositoryAdapter, GetTenant, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_ingress_suspended_test.go` | GetQuotaBudget |
| `event-driven-platform/src/features/partitioning-strategy/infrastructure/adapters/partition_postgres.adapter.go` | tenantID, targetPhase, err, err, migrationID, ... |
| `event-driven-platform/src/features/retry-topics/infrastructure/adapters/retry-topics.memory.repository.adapter.go` | uniqueKey, checkKey, now, RecordRetryAttempt, rec, ... |
| `event-driven-platform/src/features/schema-evolution/domain/rules/schema-compatibility.rules.go` | nf, out, out, out, backwardViolations, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/transactional_outbox_integration_test.go` | db, recordID, wg, i, idempotencyKey, ... |
| `event-driven-platform/src/shared/errors/application.error.go` | message, NewInternalError |
| `external-call::dep:k8s.io/apimachinery/pkg/util/intstr` | k8s.io/apimachinery/pkg/util/intstr |
| `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.types.go` | TenantID, ID, Metrics, Query, CorrelationID, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/domain/machines/deployment-strategies.machine.go` | to, from, ToState, ValidateTransition, Error, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/domain/workflows/deployment-strategies.workflow.go` | policy, workloadID, waitForZeroCanaryRPS, exec, nextIndex, ... |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/prometheus_analysis.adapter.go` | mapPrometheusHTTPStatus, statusCode |
| `internal-developer-platform/src/features/deployment-strategies/internal/service/deployment-strategies.service.go` | tenantID, ctx, err, ctx, plan, ... |
| `internal-developer-platform/src/features/deployment-strategies/tests/deployment_strategies_test.go` | tt, tests, closure@53, t, TestRolloutStateMachine_Transitions |
| `internal-developer-platform/src/features/disaster-recovery/internal/api/cli/v1/disaster-recovery.cli.handler.go` | secretSource, standbyRegion, targetRTO, token, primaryCluster, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/contracts/disaster-recovery.types.go` | DRDataStoreType, DRSecretSyncSource |
| `internal-developer-platform/src/features/disaster-recovery/internal/domain/workflows/disaster-recovery.workflow.go` | ctx, err, ExecuteFailover, err, op, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.cloud.adapter.go` | latency, ctx, CheckGitOpsHealth, writable, ctx, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/adapters/disaster-recovery.gcp.adapter.go` | reqURL, reqURL, drRegion, FenceOldPrimary, latency, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/infrastructure/ports/disaster-recovery.repository.port.go` | SecretReplicationPort, DependencyProbePort, DatabaseFailoverPort, ClusterFailoverPort |
| `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go` | db, cluster |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go` | ResolveRepositoryID, ctx, resp, repoSlug, err, ... |
| `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go` | HighCVECount, HighestPriority, PrioUCount, Prio2Count, SlotViolations, ... |
| `internal-developer-platform/src/features/image-security/internal/domain/rules/image-security.rules.go` | vexMsg, p1, slotViolations, isProd, pUCount, ... |
| `internal-developer-platform/src/features/image-security/tests/image_security_rules_test.go` | cmd, t, verdict, TestEvaluateImageSecurityPolicy_RejectsCriticalCVEWithFix, verdict, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/contracts/kubernetes-workload-provisioning.types.go` | DisasterRecovery, SourceBackupPlan, RunbookURL, LoggingBucketYAML, MemoryLimit, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/machines/kubernetes-workload-provisioning.machine.go` | current, TransitionWorkloadState, event, WorkloadEvent |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go` | rolloutCfg, GenerateMeshAuthorizationPolicyYAML, surgePods, strategy, usedMem, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/workflows/kubernetes-workload-provisioning.workflow.go` | synthesizeWorkloadIdentity, cmd, buildRolloutConfig, cmd, ctx, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.gitops.adapter.go` | basePath, tenantID, reason, err, ctx, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.k8s.adapter.go` | sp, rt, cfg, mutations, closure@358, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go` | err, mutations, ctx, cmd, ctx, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_integration_test.go` | err, applied, t, err, client, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_machine_test.go` | TestTransitionWorkloadStateInvalid, err, s6, t, err, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go` | bucketYAML, TestGenerateLogSinkAndBucketYAML, cmd, t, sinkYAML |
| `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go` | ctx, manifest, GetResource, resourceID, ListResourcesByWorkload, ... |
| `internal-developer-platform/src/infra/clients/cloudresource/manifest_generator.go` | role, meta, ValidateIAMRole, rrdatas, Spec, ... |
| `internal-developer-platform/src/infra/clients/cloudresource/types.go` | GSAEmail, ResourceType, ZoneName, AppUser, Environment, ... |
| `internal-developer-platform/src/infra/clients/gitops/types.go` | ManifestFile, Content, Path |

## Connected Communities

- **v1/handlers +101 dirs** (112 cross-edges)
- **infra/observability +177 dirs** (30 cross-edges)
- **infra/observability +86 dirs** (24 cross-edges)
- **clients/certificates +32 dirs** (18 cross-edges)
- **infrastructure/adapters +64 dirs** (16 cross-edges)
- **dead-letter-queue/tests +68 dirs** (15 cross-edges)
- **clients/gateway +22 dirs** (13 cross-edges)
- **infrastructure/adapters +37 dirs** (12 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (12 cross-edges)
- **infrastructure/adapters +68 dirs** (11 cross-edges)
- **internal/contracts +12 dirs** (10 cross-edges)
- **domain/rules +73 dirs** (10 cross-edges)
- **infrastructure/adapters +28 dirs** (9 cross-edges)
- **transactional-outbox/tests +40 dirs** (9 cross-edges)
- **shared/middleware +10 dirs** (9 cross-edges)
- **infra/observability +45 dirs** (9 cross-edges)
- **v1/handlers +59 dirs** (8 cross-edges)
- **internal/contracts +14 dirs** (6 cross-edges)
- **infrastructure/adapters +11 dirs** (6 cross-edges)
- **infrastructure/adapters +39 dirs** (6 cross-edges)
- **infrastructure/adapters +10 dirs** (6 cross-edges)
- **clients/rollouts +5 dirs** (6 cross-edges)
- **clients/kms +13 dirs** (6 cross-edges)
- **v1/handlers +4 dirs · NewConflictError** (5 cross-edges)
- **. +10 dirs** (4 cross-edges)
- **infra/config +27 dirs** (3 cross-edges)
- **infra/config +49 dirs** (3 cross-edges)
- **v1/routers +10 dirs** (3 cross-edges)
- **clients/rollouts +1 dirs** (3 cross-edges)
- **domain/rules +51 dirs** (2 cross-edges)
- **features/transaction-state-machine · TestEndToEndLifecycleFromCreati…** (2 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (2 cross-edges)
- **. +41 dirs** (2 cross-edges)
- **features/dead-letter-handling · TestDeadLetterHandling_Quaranti…** (1 cross-edges)
- **. +3 dirs · TestTenantCryptoShredding_Integ…** (1 cross-edges)
- **clients/resilience +8 dirs** (1 cross-edges)
- **. +2 dirs · ToMinorUnits** (1 cross-edges)
- **features/image-security · TestValidateDigestVEX_D05** (1 cross-edges)
- **features/deployment-strategies · TestMetricAnalysis_Evaluation** (1 cross-edges)
- **cmd/idp +4 dirs** (1 cross-edges)
- **disaster-recovery/internal · DRPlanRecord** (1 cross-edges)
- **domain/rules +4 dirs** (1 cross-edges)
- **features/multi-tenant-event-isolation · Transition** (1 cross-edges)
- **infra/chassis +3 dirs** (1 cross-edges)
- **internal/service · buildInitialRecord** (1 cross-edges)
- **pkg/api +2 dirs** (1 cross-edges)
- **rest/v1 +8 dirs** (1 cross-edges)
- **clients/backup +1 dirs** (1 cross-edges)
- **features/dead-letter-handling · RedriveEvent** (1 cross-edges)
- **features/event-operations-dashboard · TestEventOpsDashboard_EvaluateH…** (1 cross-edges)
- **app/bridges +41 dirs** (1 cross-edges)
- **v1/handlers +4 dirs · RegisterBackpressureRoutes** (1 cross-edges)
- **features/cdc-integration · TestCDCConnectorMachine_ValidTr…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1294")
explore(operation:"context", task:"understand workflow-definitions/tests +53 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
