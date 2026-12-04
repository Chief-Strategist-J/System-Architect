---
name: gortex-infrastructure-adapters-37-dirs
description: "Work in the infrastructure/adapters +37 dirs area — 1168 symbols across 62 files (68% cohesion)"
---

# infrastructure/adapters +37 dirs

1168 symbols | 62 files | 68% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.types.go`
- `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.scenario_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.schema.go`
- `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.types.go`
- `distributed-transaction-engine/src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go`
- `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.access.service.go`
- `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quarantine.service.go`
- `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quota.service.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.integration_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.rules_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.schema_test.go`
- `event-driven-platform/deploy/tests/integration/containers_test.go`
- `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go`
- `event-driven-platform/src/features/backpressure/tests/backpressure_test.go`
- `external-call::dep:github.com/testcontainers/testcontainers-go/modules/kafka`
- `external-call::dep:github.com/testcontainers/testcontainers-go/modules/postgres`
- `external-call::dep:github.com/testcontainers/testcontainers-go/wait`
- `internal-developer-platform/src/app/bridges/bridges_test.go`
- `internal-developer-platform/src/app/bridges/cost__catalog.bridge.go`
- `internal-developer-platform/src/app/bridges/deployment__dr.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__policy.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__rbac.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__regime.bridge.go`
- `internal-developer-platform/src/features/cost-allocation/index.go`
- `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_service_test.go`
- `internal-developer-platform/src/features/deployment-strategies/index.go`
- `internal-developer-platform/src/features/disaster-recovery/disaster-recovery.module.go`
- `internal-developer-platform/src/features/disaster-recovery/index.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_management_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.memory.repository.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_performance_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_scenario_test.go`
- `internal-developer-platform/src/features/role-based-access-control/tests/role-based-access-control_phase3_test.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/contracts/self-service-provisioning.types.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.cnrm.cloudresource.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.gke.cluster.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.approval.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.ledger.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.approval.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.governance.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.ledger.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/ports/self-service-provisioning.clients.port.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/service/self-service-provisioning.service.go`
- `internal-developer-platform/src/features/self-service-provisioning/self-service-provisioning.module.go`
- `internal-developer-platform/src/features/self-service-provisioning/tests/self_service_provisioning_api_test.go`
- `internal-developer-platform/src/infra/clients/argocd/argocd_test.go`
- `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go`
- `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_test.go`
- `internal-developer-platform/src/infra/clients/cluster/cluster_client.go`
- `internal-developer-platform/src/infra/clients/cluster/cluster_test.go`
- `internal-developer-platform/src/infra/clients/cluster/types.go`
- `internal-developer-platform/src/infra/clients/resilience/resilience_test.go`
- `internal-developer-platform/src/infra/clients/resilience/types.go`
- `internal-developer-platform/src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Background |
| `distributed-transaction-engine/src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go` | err, err, err, f, t, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go` | InputType |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go` | TestScenario_ConcurrentWorkersNeverLoseOrDuplicateATransition, wg, mu, conflicts, err, ... |
| `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.types.go` | Role, PublicID, QuorumCount, TenantID, Branches, ... |
| `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.scenario_test.go` | mu, index, TestScenario_ConcurrentDispatchFailuresSettleTheGroupExactlyOnce, current, repo, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.schema.go` | input, field, err, tenantID, membership, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.types.go` | ReasonCode, ResourceKind, AdmissionDecision, SourceTopic, CreateTenantInput, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | RejectionError, input, status, IsCrossTenantReference, ResolveTenant, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go` | ListSecurityEvents |
| `distributed-transaction-engine/src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go` | TenantAccessServicePort, MessageQuarantineServicePort, SagaQuotaServicePort |
| `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.access.service.go` | EvaluateTenantResolution, spanCtx, resolved, span, err, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quarantine.service.go` | ctx, clock, security, status, envelope, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/service/tenant-isolation.quota.service.go` | Registry, deps, registry, QuotaServiceDeps, GetSagaQuota, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.integration_test.go` | t, version, attempt, decision, err, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | count, admitted, fixture, worker, role, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.rules_test.go` | TestIsCrossTenantReference, t, t, err, TestRejectionErrorOnlyForRejectDecisions, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.schema_test.go` | t, TestValidateResolveTenantInputBounds, TestValidateMessageTenantEnvelopeAcceptsUntrustedTenantFields, err, closure@50, ... |
| `event-driven-platform/deploy/tests/integration/containers_test.go` | closure@32, closure@46, ctx, t, brokers, ... |
| `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go` | HandlerID, QueueingDelayMs, InFlight, DependencyID, ConcurrencyLimit, ... |
| `event-driven-platform/src/features/backpressure/tests/backpressure_test.go` | ctx, TestServiceReportSaturation_MemorySignal, satInput, ctx, ctx, ... |
| `external-call::dep:github.com/testcontainers/testcontainers-go/modules/kafka` | github.com/testcontainers/testcontainers-go/modules/kafka |
| `external-call::dep:github.com/testcontainers/testcontainers-go/modules/postgres` | github.com/testcontainers/testcontainers-go/modules/postgres |
| `external-call::dep:github.com/testcontainers/testcontainers-go/wait` | github.com/testcontainers/testcontainers-go/wait |
| `internal-developer-platform/src/app/bridges/bridges_test.go` | TestCostCatalogBridge_AndHardenedBridgesFailClosed, provider, label, EvaluateAsyncJobDrift, TestDeploymentDRBridge_FailsClosedOnNilProviderErrorsKillSwitchAndDeadline, ... |
| `internal-developer-platform/src/app/bridges/cost__catalog.bridge.go` | catalog, NewCostCatalogBridge, disabled, CostCatalogBridge, catalog, ... |
| `internal-developer-platform/src/app/bridges/deployment__dr.bridge.go` | hopTimeout, dr, NewDeploymentDRBridgeWithTimeout, disabled, DeploymentDRBridge, ... |
| `internal-developer-platform/src/app/bridges/workload__policy.bridge.go` | disabled, SetDisabled |
| `internal-developer-platform/src/app/bridges/workload__rbac.bridge.go` | WorkloadRBACBridge, disabled, hopTimeout, rbacProvider, NewWorkloadRBACBridge, ... |
| `internal-developer-platform/src/app/bridges/workload__regime.bridge.go` | NewWorkloadRegimeBridge, regime |
| `internal-developer-platform/src/features/cost-allocation/index.go` | CatalogLabelBridge |
| `internal-developer-platform/src/features/cost-allocation/tests/cost-allocation_service_test.go` | t, err, err, replay, err, ... |
| `internal-developer-platform/src/features/deployment-strategies/index.go` | DRGuardBridge |
| `internal-developer-platform/src/features/disaster-recovery/disaster-recovery.module.go` | drBridgeProviderImpl, svc |
| `internal-developer-platform/src/features/disaster-recovery/index.go` | DRBridgeProvider |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go` | ctx, CreateProject, body, projectID, projectID, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_management_test.go` | closure@101, closure@111, gcpSrv, TestEnvironmentManagementGCPHTTP_FailureInjectionAndKillSwitch, adapter, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.memory.repository.adapter.go` | ctx, record, Update, closure@127 |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_performance_test.go` | BenchmarkExecuteReconciliationPlan, ctx, i, manifests, b |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_scenario_test.go` | rec, err, now, TestGitOpsReconciliationAdversarialStaleCASConflict, t, ... |
| `internal-developer-platform/src/features/role-based-access-control/tests/role-based-access-control_phase3_test.go` | err, err, adapter, TestRBACServicePhase3Methods, t, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/contracts/self-service-provisioning.types.go` | ProvisioningIntent, ErrorMessage, ID, PublicID, ID, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.cnrm.cloudresource.adapter.go` | client, NewCloudResourceClientAdapter |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.gke.cluster.adapter.go` | client, NewGKEClusterClientAdapter |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.approval.adapter.go` | MemoryProvisioningApprovalAdapter, approvalID, VerifyAndConsumeApproval, approval, closure@55, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.memory.ledger.adapter.go` | closure@43, outcomeID, mu, ctx, ctx, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.approval.adapter.go` | NewPostgresProvisioningApprovalAdapter, db, PostgresProvisioningApprovalAdapter, db |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.governance.adapter.go` | NewPostgresProvisioningGovernanceAdapter, db |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.ledger.adapter.go` | db, db, PostgresProvisioningLedgerAdapter, NewPostgresProvisioningLedgerAdapter |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/ports/self-service-provisioning.clients.port.go` | ProvisioningLedgerPort, ProvisioningApprovalPort |
| `internal-developer-platform/src/features/self-service-provisioning/internal/service/self-service-provisioning.service.go` | SetLedgerPort, port, SetApprovalPort, maxPeriodBudget, plan, ... |
| `internal-developer-platform/src/features/self-service-provisioning/self-service-provisioning.module.go` | redisClient, cloudResourceClient, cloudResourceAdapter, lcs, clusterClient, ... |
| `internal-developer-platform/src/features/self-service-provisioning/tests/self_service_provisioning_api_test.go` | clAdapter, appAdapter, err, err, t, ... |
| `internal-developer-platform/src/infra/clients/argocd/argocd_test.go` | expiredCtx, server, err, t, client, ... |
| `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go` | resConfig, NewCloudResourceClient |
| `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_test.go` | t, t, TestDNSRecordManifestGeneration, t, spec, ... |
| `internal-developer-platform/src/infra/clients/cluster/cluster_client.go` | NewGKEClusterClient, resConfig |
| `internal-developer-platform/src/infra/clients/cluster/cluster_test.go` | client, err, err, resCfg, record, ... |
| `internal-developer-platform/src/infra/clients/cluster/types.go` | PrivateClusterConfig, Enabled, IntegrityMonitoring, State, EvaluationMode, ... |
| `internal-developer-platform/src/infra/clients/resilience/resilience_test.go` | closure@135, exec, closure@149, TestResilienceExecutorIntegration, t, ... |
| `internal-developer-platform/src/infra/clients/resilience/types.go` | DefaultResilienceConfig |
| `internal-developer-platform/src/shared/errors/application.error.go` | IsConflictError, err, appErr |

## Connected Communities

- **v1/handlers +101 dirs** (56 cross-edges)
- **infra/observability +86 dirs** (31 cross-edges)
- **dead-letter-queue/tests +68 dirs** (25 cross-edges)
- **infra/observability +45 dirs** (23 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (15 cross-edges)
- **infrastructure/adapters +68 dirs** (14 cross-edges)
- **domain/rules +73 dirs** (13 cross-edges)
- **clients/gateway +22 dirs** (11 cross-edges)
- **infrastructure/adapters +28 dirs** (11 cross-edges)
- **infra/observability +177 dirs** (10 cross-edges)
- **rest/v1 +20 dirs** (7 cross-edges)
- **tenant-isolation/tests** (6 cross-edges)
- **transactional-outbox/tests +40 dirs** (6 cross-edges)
- **infra/config +49 dirs** (6 cross-edges)
- **features · TestEvaluateMessageTenantPartit…** (6 cross-edges)
- **. +2 dirs · TestPrometheusAdapter_FailureIn…** (6 cross-edges)
- **internal/contracts +14 dirs** (5 cross-edges)
- **v1/handlers +59 dirs** (5 cross-edges)
- **infrastructure/adapters +64 dirs** (4 cross-edges)
- **v1/handlers +47 dirs** (4 cross-edges)
- **cost-allocation/internal · Allocation** (3 cross-edges)
- **. +41 dirs** (3 cross-edges)
- **workflow-definitions/tests +53 dirs** (3 cross-edges)
- **gitops-reconciliation/tests +11 dirs** (3 cross-edges)
- **clients/resilience +2 dirs** (3 cross-edges)
- **features/cost-allocation · RunAllocation** (2 cross-edges)
- **infrastructure/adapters +39 dirs** (2 cross-edges)
- **infrastructure/adapters +11 dirs** (2 cross-edges)
- **features/inbox-deduplication · PruneExpired** (2 cross-edges)
- **infrastructure/adapters +10 dirs** (2 cross-edges)
- **features/optimistic-concurrency-control · TestPostgresInputDedupeUsesTheI…** (2 cross-edges)
- **. +12 dirs** (1 cross-edges)
- **features/tenant-isolation · buildQuarantineRecord** (1 cross-edges)
- **. +2 dirs · TestImageSecurityHTTPScanner_Fa…** (1 cross-edges)
- **infrastructure/adapters +26 dirs** (1 cross-edges)
- **v1/handlers +4 dirs · RegisterBackpressureRoutes** (1 cross-edges)
- **features/cost-allocation · compliantInput** (1 cross-edges)
- **features/tenant-isolation · ServicesDeps** (1 cross-edges)
- **infra/config +14 dirs** (1 cross-edges)
- **v1/handlers +11 dirs** (1 cross-edges)
- **features/parallel-execution · ParallelExecutionServiceDeps** (1 cross-edges)
- **features/parallel-execution · TestParallelExecutionMachine_Jo…** (1 cross-edges)
- **clients/resilience +8 dirs** (1 cross-edges)
- **app/bridges +12 dirs** (1 cross-edges)
- **infra/database +15 dirs** (1 cross-edges)
- **internal/contracts +12 dirs** (1 cross-edges)
- **role-based-access-control/internal · SidecarPDPConfig** (1 cross-edges)
- **app/bridges +4 dirs** (1 cross-edges)
- **role-based-access-control/internal · EvaluateSidecar** (1 cross-edges)
- **clients/certificates +32 dirs** (1 cross-edges)
- **shared/middleware +10 dirs** (1 cross-edges)
- **infrastructure/adapters +7 dirs** (1 cross-edges)
- **features/role-based-access-control · EvaluateEBPFHookEnforcement** (1 cross-edges)
- **features/tenant-isolation · TestEvaluateAdmissionTableIsExh…** (1 cross-edges)
- **role-based-access-control/tests +4 dirs** (1 cross-edges)
- **features/tenant-isolation · SecurityEventRecord** (1 cross-edges)
- **cost-allocation/tests · TestService_UnknownRunIsNotFoun…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1289")
explore(operation:"context", task:"understand infrastructure/adapters +37 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
