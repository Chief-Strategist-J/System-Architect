---
name: gortex-infrastructure-adapters-28-dirs
description: "Work in the infrastructure/adapters +28 dirs area — 701 symbols across 40 files (69% cohesion)"
---

# infrastructure/adapters +28 dirs

701 symbols | 40 files | 69% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/lifecycle/environment-management.reaper.lifecycle.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/rules/gitops-reconciliation.rules.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.argocd.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.outbox.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/lifecycle/gitops-reconciliation.outbox-relay.lifecycle.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_scenario_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go`
- `internal-developer-platform/src/features/identity-integration/identity-integration.module.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.k8s.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go`
- `internal-developer-platform/src/features/platform-regime/internal/service/platform-regime.service.go`
- `internal-developer-platform/src/features/policy-as-code/internal/service/policy-as-code.service.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/domain/rules/role-based-access-control.rules.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.memory.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go`
- `internal-developer-platform/src/features/role-based-access-control/tests/role_based_access_control_policy_test.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/api/rest/v1/self-service-provisioning.rest.handler.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/contracts/self-service-provisioning.schema.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/contracts/self-service-provisioning.types.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/domain/rules/self-service-provisioning.rules.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.cnrm.cloudresource.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.gke.cluster.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.governance.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.ledger.adapter.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/lifecycle/self-service-provisioning.sweeper.lifecycle.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/ports/self-service-provisioning.clients.port.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/service/self-service-provisioning.service.go`
- `internal-developer-platform/src/infra/chassis/chassis.go`
- `internal-developer-platform/src/infra/chassis/chassis_test.go`
- `internal-developer-platform/src/infra/chassis/spec.go`
- `internal-developer-platform/src/infra/observability/instrument/launch.go`
- `internal-developer-platform/src/infra/observability/logger.go`
- `internal-developer-platform/src/infra/observability/middleware.go`
- `internal-developer-platform/src/infra/observability/observability_test.go`
- `internal-developer-platform/src/infra/observability/tracer.go`
- `internal-developer-platform/src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | recover, debug, Stack, TempDir, StatusText |
| `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go` | err, CreatePlan, closure@69, ctx, record, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/lifecycle/environment-management.reaper.lifecycle.go` | closure@65, ctx, runOnce, err |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go` | OutboxEventType |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/rules/gitops-reconciliation.rules.go` | kind, clusterScoped, blacklistedGuardrails, isTenantScope, ValidateTenantProjectGuardrails |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.argocd.adapter.go` | syncPhase, syncPhase, healthStatus, appName, revision, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.outbox.adapter.go` | ctx, FetchUnpublished, MarkPublished, ctx, closure@115, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/lifecycle/gitops-reconciliation.outbox-relay.lifecycle.go` | ctx, closure@89, err, relayOnce |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go` | closure@620, ev, eventCtx, limit, tenantID, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_scenario_test.go` | TestGitOpsReconciliationGuardrailBlocksClusterScopedResource, t, err |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go` | err, TestTenantGuardrailsPreventClusterScopedObjects, err, err, err, ... |
| `internal-developer-platform/src/features/identity-integration/identity-integration.module.go` | directoryReconciliationLifecycle, Start, cancel, Ready, ready, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.k8s.adapter.go` | q, defaultQuota, quota, ctx, exists, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go` | err, validateIdentityBinding, cmd, bound, detail, ... |
| `internal-developer-platform/src/features/platform-regime/internal/service/platform-regime.service.go` | closure@39, ctx, cmd, RegisterRegimePolicy |
| `internal-developer-platform/src/features/policy-as-code/internal/service/policy-as-code.service.go` | ctx, CreatePolicy, ctx, exc, p, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/domain/rules/role-based-access-control.rules.go` | EvaluateImpersonation, hasImpersonateGrant, EvaluateDelegationScope, targetTenantID, isTenantDelegation, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.memory.repository.adapter.go` | ListActiveGrants, closure@119, tenantID, ctx, subjectID |
| `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go` | tokenVerifier, ctx, closure@396, tenantID, ctx, ... |
| `internal-developer-platform/src/features/role-based-access-control/tests/role_based_access_control_policy_test.go` | verifier, memOutbox, res, err, err, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/api/rest/v1/self-service-provisioning.rest.handler.go` | closure@114, mapProvisionError, SelfServiceProvisioningHandler, w, GetCluster, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/contracts/self-service-provisioning.schema.go` | err, startedAt, traceparent, body, w, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/contracts/self-service-provisioning.types.go` | LedgerReconciliationReport, ClusterPostureReport, ResourceManifestResult, WorkloadIdentitySpec, ClusterRecord, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/domain/rules/self-service-provisioning.rules.go` | NormalizeResourceName, raw |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.cnrm.cloudresource.adapter.go` | closure@30, spec, ProvisionWorkloadIdentity, ReconcileLedger, closure@45, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.gke.cluster.adapter.go` | ValidatePosture, clusterID, closure@58, closure@44, GKEClusterClientAdapter, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.governance.adapter.go` | closure@80, ctx, dnsName, IsDNSInCooldown |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/adapters/self-service-provisioning.postgres.ledger.adapter.go` | ctx, RecordOutcome, attempt, outcomeID, intentID, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/lifecycle/self-service-provisioning.sweeper.lifecycle.go` | acquired, runCycleWithLease, logger, closure@112, err, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/infrastructure/ports/self-service-provisioning.clients.port.go` | ClusterProvisionerPort, CloudResourceProvisionerPort |
| `internal-developer-platform/src/features/self-service-provisioning/internal/service/self-service-provisioning.service.go` | ctx, ctx, approvalPort, ValidateClusterPosture, pin, ... |
| `internal-developer-platform/src/infra/chassis/chassis.go` | closure@233, adminServer, command, exitCode, services, ... |
| `internal-developer-platform/src/infra/chassis/chassis_test.go` | code, TestChassisPreflightInvalidFlag, t, bootCtx, args, ... |
| `internal-developer-platform/src/infra/chassis/spec.go` | RegisterAdminRoutes, ExecuteCommand, Contracts, RegisterApiRoutes, Needs, ... |
| `internal-developer-platform/src/infra/observability/instrument/launch.go` | ctx, level, fields, Launch, ctx, ... |
| `internal-developer-platform/src/infra/observability/logger.go` | val, ok, val, fields, Int, ... |
| `internal-developer-platform/src/infra/observability/middleware.go` | IngressTelemetryMiddleware, closure@31, next |
| `internal-developer-platform/src/infra/observability/observability_test.go` | err, TestTelemetryMiddlewareTraceContextPropagation, shutdown, err, TestStructuredLoggingFormat, ... |
| `internal-developer-platform/src/infra/observability/tracer.go` | val, attrs, span, spanName, err, ... |
| `internal-developer-platform/src/shared/errors/application.error.go` | message, NewForbiddenError |

## Connected Communities

- **v1/handlers +101 dirs** (121 cross-edges)
- **infra/observability +86 dirs** (21 cross-edges)
- **infra/observability +177 dirs** (21 cross-edges)
- **internal/contracts +12 dirs** (17 cross-edges)
- **v1/handlers +59 dirs** (15 cross-edges)
- **infrastructure/adapters +8 dirs** (11 cross-edges)
- **infrastructure/adapters +37 dirs** (11 cross-edges)
- **transactional-outbox/tests +40 dirs** (10 cross-edges)
- **dead-letter-queue/tests +68 dirs** (10 cross-edges)
- **role-based-access-control/tests +5 dirs** (7 cross-edges)
- **clients/certificates +32 dirs** (7 cross-edges)
- **infra/config +27 dirs** (7 cross-edges)
- **domain/rules +73 dirs** (7 cross-edges)
- **infrastructure/adapters +64 dirs** (5 cross-edges)
- **workflow-definitions/tests +53 dirs** (5 cross-edges)
- **domain/rules +4 dirs** (5 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (5 cross-edges)
- **infra/observability +25 dirs · SetStatus** (5 cross-edges)
- **rest/v1 +1 dirs** (5 cross-edges)
- **role-based-access-control/tests +4 dirs** (5 cross-edges)
- **features/role-based-access-control · TestRBACEdgeCases01_02_07_08_10** (4 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (4 cross-edges)
- **rest/v1 +3 dirs** (4 cross-edges)
- **infra/database +15 dirs** (3 cross-edges)
- **internal/contracts +14 dirs** (3 cross-edges)
- **infra/chassis +6 dirs** (2 cross-edges)
- **infra/config +49 dirs** (2 cross-edges)
- **clients/resilience +8 dirs** (2 cross-edges)
- **observability/instrument +6 dirs** (2 cross-edges)
- **rest/v1 +20 dirs** (2 cross-edges)
- **domain/rules +51 dirs** (2 cross-edges)
- **infrastructure/adapters +26 dirs** (1 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (1 cross-edges)
- **clients/gateway +22 dirs** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **rest/v1 +5 dirs** (1 cross-edges)
- **infrastructure/adapters +7 dirs** (1 cross-edges)
- **features/gitops-reconciliation · EvaluateSecretInGitOpsPath** (1 cross-edges)
- **clients/rollouts +5 dirs** (1 cross-edges)
- **. +12 dirs** (1 cross-edges)
- **clients/kms +13 dirs** (1 cross-edges)
- **features/role-based-access-control · ValidateRoleHierarchyDAG** (1 cross-edges)
- **features/policy-as-code · TestPolicyRules_ValidateExcepti…** (1 cross-edges)
- **. +3 dirs · SubscribeInvalidation** (1 cross-edges)
- **internal/contracts · DecodeReconcileLedgerRequest** (1 cross-edges)
- **infra/observability +45 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1126")
explore(operation:"context", task:"understand infrastructure/adapters +28 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
