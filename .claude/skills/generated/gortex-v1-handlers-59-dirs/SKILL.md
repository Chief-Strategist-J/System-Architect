---
name: gortex-v1-handlers-59-dirs
description: "Work in the v1/handlers +59 dirs area — 1720 symbols across 98 files (73% cohesion)"
---

# v1/handlers +59 dirs

1720 symbols | 98 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/api/rest/v1/handlers/audit-trail.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/compensation-engine.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/crash-recovery.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/distributed-tracing.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/idempotency-keys.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/inbox-deduplication.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/manual-intervention.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/operational-dashboard.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/parallel-execution.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/retry-policies.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/scheduled-execution.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/sequential-execution.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/handlers/transactional-outbox.handler.go`
- `distributed-transaction-engine/src/api/rest/v1/routers/workflow-definitions.router.go`
- `distributed-transaction-engine/src/features/compensation-engine/tests/compensation.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/operational-dashboard/tests/operational-dashboard.tracing_test.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.conflict-response_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_e2e_test.go`
- `distributed-transaction-engine/src/features/transaction-query-api/index.go`
- `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.service.go`
- `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go`
- `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.tracing_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.e2e_test.go`
- `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/infra/auth/middleware.go`
- `distributed-transaction-engine/src/infra/auth/verifier.go`
- `distributed-transaction-engine/src/infra/chassis/auth.go`
- `distributed-transaction-engine/src/infra/chassis/chassis_hardening_test.go`
- `distributed-transaction-engine/src/infra/chassis/health.go`
- `distributed-transaction-engine/src/infra/chassis/middleware.go`
- `distributed-transaction-engine/src/infra/observability/observability_test.go`
- `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go`
- `distributed-transaction-engine/tests/chaos/harness_test.go`
- `event-driven-platform/src/api/rest/v1/handlers/default_tenant_removed_test.go`
- `event-driven-platform/src/api/rest/v1/handlers/tenant_scope_handler_test.go`
- `event-driven-platform/src/features/event-authorization/tests/event_authorization_unit_test.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_integration_test.go`
- `event-driven-platform/src/infra/observability/metrics/metrics.go`
- `event-driven-platform/src/infra/observability/metrics/metrics_test.go`
- `event-driven-platform/src/shared/middleware/body_limit.middleware.go`
- `event-driven-platform/src/shared/middleware/ingress.middleware.go`
- `event-driven-platform/src/shared/middleware/middleware_test.go`
- `internal-developer-platform/src/app/bridges/bridges_test.go`
- `internal-developer-platform/src/app/bridges/orchestrator__identity.bridge.go`
- `internal-developer-platform/src/app/bridges/workload__identity.bridge.go`
- `internal-developer-platform/src/cmd/idp/main.go`
- `internal-developer-platform/src/features/autoscaling/internal/api/rest/v1/autoscaling.rest.handler.go`
- `internal-developer-platform/src/features/autoscaling/tests/autoscaling_rest_test.go`
- `internal-developer-platform/src/features/cost-allocation/internal/api/rest/v1/cost-allocation.rest.handler.go`
- `internal-developer-platform/src/features/deployment-orchestrator/deployment-orchestrator.module.go`
- `internal-developer-platform/src/features/deployment-orchestrator/index.go`
- `internal-developer-platform/src/features/deployment-orchestrator/tests/deployment_orchestrator_test.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/api/rest/v1/disaster-recovery.rest.handler.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/api/rest/v1/disaster-recovery.router.go`
- `internal-developer-platform/src/features/disaster-recovery/tests/disaster_recovery_api_test.go`
- `internal-developer-platform/src/features/environment-management/environment-management.module.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_management_test.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_registry_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/api/rest/v1/gitops-reconciliation.rest.handler.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/api/rest/v1/gitops-reconciliation.router.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_e2e_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_scenario_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go`
- `internal-developer-platform/src/features/identity-integration/identity-integration.module.go`
- `internal-developer-platform/src/features/identity-integration/index.go`
- `internal-developer-platform/src/features/identity-integration/internal/api/rest/v1/identity-integration.rest.handler.go`
- `internal-developer-platform/src/features/identity-integration/internal/contracts/identity-integration.types.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go`
- `internal-developer-platform/src/features/identity-integration/tests/identity_integration_golden_spans_test.go`
- `internal-developer-platform/src/features/identity-integration/tests/identity_integration_test.go`
- `internal-developer-platform/src/features/image-security/image-security.module.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.scanner.adapter.go`
- `internal-developer-platform/src/features/image-security/tests/image_security_full_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/api/rest/v1/kubernetes_workload_handler_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/ports/kubernetes-workload-provisioning.governance.port.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/kubernetes-workload-provisioning.module.go`
- `internal-developer-platform/src/features/platform-regime/internal/api/rest/v1/platform-regime.rest.handler.go`
- `internal-developer-platform/src/features/policy-as-code/internal/api/rest/v1/policy-as-code.rest.handler.go`
- `internal-developer-platform/src/features/policy-as-code/internal/api/rest/v1/policy_as_code_handler_test.go`
- `internal-developer-platform/src/features/role-based-access-control/tests/role_based_access_control_e2e_test.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/api/rest/v1/self-service-provisioning.rest.handler.go`
- `internal-developer-platform/src/features/self-service-provisioning/tests/self_service_provisioning_api_test.go`
- `internal-developer-platform/src/infra/clients/argocd/client.go`
- `internal-developer-platform/src/infra/config/config.go`
- `internal-developer-platform/src/infra/middleware/idempotency.middleware.go`
- `internal-developer-platform/src/infra/middleware/idempotency_meta_test.go`
- `internal-developer-platform/src/infra/observability/instrument/depth.go`
- `internal-developer-platform/src/infra/observability/instrument/instrument_test.go`
- `internal-developer-platform/src/infra/observability/instrument/span.go`
- `internal-developer-platform/src/infra/observability/metrics.go`
- `internal-developer-platform/src/infra/observability/observability_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | MaxBytesReader, NewReader, NewServeMux, WithValue, NewRequest, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/audit-trail.handler.go` | tp, tid, r, reqID, w, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/compensation-engine.handler.go` | setStandardHeaders, corrID, r, w, reqID |
| `distributed-transaction-engine/src/api/rest/v1/handlers/crash-recovery.handler.go` | reqID, r, traceparent, w, corrID, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/distributed-tracing.handler.go` | reqID, corrID, w, r, setStandardHeaders, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/idempotency-keys.handler.go` | w, setStandardHeaders, r, reqID, corrID |
| `distributed-transaction-engine/src/api/rest/v1/handlers/inbox-deduplication.handler.go` | corrID, w, setStandardHeaders, reqID, r |
| `distributed-transaction-engine/src/api/rest/v1/handlers/manual-intervention.handler.go` | w, setStandardHeaders, traceID, traceID, r |
| `distributed-transaction-engine/src/api/rest/v1/handlers/operational-dashboard.handler.go` | r, tid, w, corrID, setStandardHeaders, ... |
| `distributed-transaction-engine/src/api/rest/v1/handlers/parallel-execution.handler.go` | w, setStandardHeaders, r, corrID, reqID |
| `distributed-transaction-engine/src/api/rest/v1/handlers/retry-policies.handler.go` | corrID, w, setStandardHeaders, r, reqID |
| `distributed-transaction-engine/src/api/rest/v1/handlers/scheduled-execution.handler.go` | setStandardHeaders, r, traceID, w, traceID |
| `distributed-transaction-engine/src/api/rest/v1/handlers/sequential-execution.handler.go` | setStandardHeaders, r, corrID, reqID, w |
| `distributed-transaction-engine/src/api/rest/v1/handlers/transactional-outbox.handler.go` | w, reqID, corrID, setStandardHeaders, r |
| `distributed-transaction-engine/src/api/rest/v1/routers/workflow-definitions.router.go` | RegisterRoutes, handler, closure@30, handler, mux, ... |
| `distributed-transaction-engine/src/features/compensation-engine/tests/compensation.postgres.integration_test.go` | steps, fetched, err, err, t, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/tests/operational-dashboard.tracing_test.go` | TestOperationalDashboard_TracingContextPropagation, t, rec, repo, svc, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.conflict-response_test.go` | handler, body, t, repo, svc, ... |
| `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go` | branches, err, adapter, tenantID, workflowDefID, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go` | input, err, AmbiguousStepError, k, bodyBytes, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_e2e_test.go` | sagaSvc, wfRepo, sagaPublicID, execResp, ok, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/index.go` | NewService, keys, TransactionQueryServiceDeps, NewMemoryAdapter, NewDefaultService, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.service.go` | ViewRepo, SavedQueryRepo, SearchRepo, BlindIndex, TransactionQueryServiceDeps, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go` | rec, body, rejected, limit, cases, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.tracing_test.go` | svc, req, gotTp, memRepo, h, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.e2e_test.go` | err, mux, w, wrappedMux, wrappedMux, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.postgres.repository.adapter.go` | payloadBytes, bundle, marshalBundleBlobs, err, capBytes, ... |
| `distributed-transaction-engine/src/infra/auth/middleware.go` | principal, r, bindPrincipal, clone |
| `distributed-transaction-engine/src/infra/auth/verifier.go` | principalKey, principal, ctx, WithPrincipal |
| `distributed-transaction-engine/src/infra/chassis/auth.go` | BuildAuthWrapper, environment, clock, verifier, cfg, ... |
| `distributed-transaction-engine/src/infra/chassis/chassis_hardening_test.go` | err, t, err, t, listener, ... |
| `distributed-transaction-engine/src/infra/chassis/health.go` | closure@67, NewHealthCoordinator, HealthCoordinator, closure@54, isReady, ... |
| `distributed-transaction-engine/src/infra/chassis/middleware.go` | status, sanitizingWriter, flusher, Flush, closure@140, ... |
| `distributed-transaction-engine/src/infra/observability/observability_test.go` | req, t, wrapped, rec, handler, ... |
| `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go` | mux, closure@190, t, recorder, response, ... |
| `distributed-transaction-engine/tests/chaos/harness_test.go` | e, response, tenant, register, execute, ... |
| `event-driven-platform/src/api/rest/v1/handlers/default_tenant_removed_test.go` | rec, TestHealAndReadinessRequireTenantID, heal, t, ready, ... |
| `event-driven-platform/src/api/rest/v1/handlers/tenant_scope_handler_test.go` | resolve, rec, closure@81, t, h, ... |
| `event-driven-platform/src/features/event-authorization/tests/event_authorization_unit_test.go` | t, err, TestEventAuthorizationRules_SanitizeInboundHeaders, req |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go` | closure@196, tp, repo, exporter, db, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_integration_test.go` | TestMaterializedViews_TracingCompliance, db, svc, ctx, closure@236, ... |
| `event-driven-platform/src/infra/observability/metrics/metrics.go` | v, ServeHTTP, w, Set |
| `event-driven-platform/src/infra/observability/metrics/metrics_test.go` | closure@49, p, rec, srv, out, ... |
| `event-driven-platform/src/shared/middleware/body_limit.middleware.go` | max, closure@25, BodyLimitMiddleware |
| `event-driven-platform/src/shared/middleware/ingress.middleware.go` | ctx, ctx, ok, next, ok, ... |
| `event-driven-platform/src/shared/middleware/middleware_test.go` | wrapped, panicHandler, t, rec, closure@98, ... |
| `internal-developer-platform/src/app/bridges/bridges_test.go` | kubeClient, delRec, ciRec, idMux, b2, ... |
| `internal-developer-platform/src/app/bridges/orchestrator__identity.bridge.go` | provider, SetDisabled, provider, disabled, OrchestratorIdentityBridge, ... |
| `internal-developer-platform/src/app/bridges/workload__identity.bridge.go` | hopTimeout, provider, SetDisabled, closure@50, NewWorkloadIdentityBridge, ... |
| `internal-developer-platform/src/cmd/idp/main.go` | closure@586, err, bodyBytes, ID, Wait, ... |
| `internal-developer-platform/src/features/autoscaling/internal/api/rest/v1/autoscaling.rest.handler.go` | writeEchoHeaders, w, meta |
| `internal-developer-platform/src/features/autoscaling/tests/autoscaling_rest_test.go` | body, body, req, TestRest_ValidationFailureMapsTo422, err, ... |
| `internal-developer-platform/src/features/cost-allocation/internal/api/rest/v1/cost-allocation.rest.handler.go` | meta, w, writeEchoHeaders |
| `internal-developer-platform/src/features/deployment-orchestrator/deployment-orchestrator.module.go` | mux, RegisterRoutes |
| `internal-developer-platform/src/features/deployment-orchestrator/index.go` | IdentityGateBridge, PolicyGateBridge |
| `internal-developer-platform/src/features/deployment-orchestrator/tests/deployment_orchestrator_test.go` | nReq, mod, dep, mux, bReq, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/api/rest/v1/disaster-recovery.rest.handler.go` | NewDisasterRecoveryHandler, s |
| `internal-developer-platform/src/features/disaster-recovery/internal/api/rest/v1/disaster-recovery.router.go` | handler, m, h, DisasterRecoveryRouter, NewDisasterRecoveryRouter, ... |
| `internal-developer-platform/src/features/disaster-recovery/tests/disaster_recovery_api_test.go` | wRPO, reqDrill, drillBody, drillCmd, cloud, ... |
| `internal-developer-platform/src/features/environment-management/environment-management.module.go` | mux, RegisterRoutes |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go` | token, buildJSONRequest, bodyReader, call, ctx, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go` | err, r, err, i, err, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_management_test.go` | listRec, prov, t, mux, TestEnvironmentManagementREST_CreateNewAndAttachExisting, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_registry_test.go` | postRec2, mod, postRec1, getRec, stub, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/api/rest/v1/gitops-reconciliation.rest.handler.go` | NewGitOpsReconciliationHandler, s |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/api/rest/v1/gitops-reconciliation.router.go` | handler, GitOpsReconciliationRouter, m, NewGitOpsReconciliationRouter, rbacMiddle, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_e2e_test.go` | traceparent, gotSpanID, parentSpanHex, rr, t, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_scenario_test.go` | tc, server, TestGitOpsReconciliationAdversarialEdgeCases, cleanup, t, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go` | svc, mux, data, router, store, ... |
| `internal-developer-platform/src/features/identity-integration/identity-integration.module.go` | svc, jwks, b, WIF, req, ... |
| `internal-developer-platform/src/features/identity-integration/index.go` | deps, TenantID, ServiceName, Bound, AgentID, ... |
| `internal-developer-platform/src/features/identity-integration/internal/api/rest/v1/identity-integration.rest.handler.go` | w, r, setResponseHeaders, meta, etagVersion, ... |
| `internal-developer-platform/src/features/identity-integration/internal/contracts/identity-integration.types.go` | Nonce, Audience, Subject, Alg, Source, ... |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.postgres.repository.adapter.go` | NewPostgresRepositoryAdapter, db |
| `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go` | revoker, SetDownstreamRevoker |
| `internal-developer-platform/src/features/identity-integration/tests/identity_integration_golden_spans_test.go` | fn, ok, TestIdentityGoldenSpanTree_ErrorOriginNoDuplicateExceptions, file, handlerSpan, ... |
| `internal-developer-platform/src/features/identity-integration/tests/identity_integration_test.go` | cbData, issRec, mapID, reconOK, scimCreate, ... |
| `internal-developer-platform/src/features/image-security/image-security.module.go` | ready, ctx, interval, runCtx, Lifecycles, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.scanner.adapter.go` | digest, SetImageSBOM, sbom |
| `internal-developer-platform/src/features/image-security/tests/image_security_full_test.go` | gcpRec, wRec, scanner, rawWaiver, rescanRec, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/api/rest/v1/kubernetes_workload_handler_test.go` | getRec, resp, cmd, err, TestGetWorkloadHttpSuccess, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/ports/kubernetes-workload-provisioning.governance.port.go` | IdentityGuardPort |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/kubernetes-workload-provisioning.module.go` | IdentityGuard |
| `internal-developer-platform/src/features/platform-regime/internal/api/rest/v1/platform-regime.rest.handler.go` | w, writeSuccessResponse, meta, status, data |
| `internal-developer-platform/src/features/policy-as-code/internal/api/rest/v1/policy-as-code.rest.handler.go` | NewPolicyAsCodeHandler, s |
| `internal-developer-platform/src/features/policy-as-code/internal/api/rest/v1/policy_as_code_handler_test.go` | rec, err, getReq, handler, afterResp, ... |
| `internal-developer-platform/src/features/role-based-access-control/tests/role_based_access_control_e2e_test.go` | ctx, spans, seen, cleanup, err, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/api/rest/v1/self-service-provisioning.rest.handler.go` | NewSelfServiceProvisioningHandler, svc |
| `internal-developer-platform/src/features/self-service-provisioning/tests/self_service_provisioning_api_test.go` | handler, provRec, resp, handler, TestSelfServiceProvisioning_ErrorPathsLedgerAndMultiSpanTracing, ... |
| `internal-developer-platform/src/infra/clients/argocd/client.go` | req, idempotencyKey, attachHeaders |
| `internal-developer-platform/src/infra/config/config.go` | JWKSMinRefreshSeconds, ClientTimeoutSeconds, SessionIdleSeconds, GitHostBaseURL, StepUpMaxAgeSeconds, ... |
| `internal-developer-platform/src/infra/middleware/idempotency.middleware.go` | NewIdempotencyMiddleware |
| `internal-developer-platform/src/infra/middleware/idempotency_meta_test.go` | env, err, TestWriteIdempotencyError_PopulatesMetaAndEchoHeaders, t, req, ... |
| `internal-developer-platform/src/infra/observability/instrument/depth.go` | String |
| `internal-developer-platform/src/infra/observability/instrument/instrument_test.go` | spans, sr, wg, TestLaunch_CarriesContextAndRecoversPanic, t, ... |
| `internal-developer-platform/src/infra/observability/instrument/span.go` | ctx, TraceID |
| `internal-developer-platform/src/infra/observability/metrics.go` | initializeBaselineMetrics, state, status, stepType, count, ... |
| `internal-developer-platform/src/infra/observability/observability_test.go` | handler, closure@87, t, req, rec, ... |

## Entry Points

- `internal-developer-platform/src/features/identity-integration/tests/identity_integration_test.go::TestIdentityJWKSPreSessionRevocationDelegationCookiesAndTerraform`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_webhook_drift_test.go::TestGitOpsDriftInspectionEndpoint`
- `event-driven-platform/src/infra/observability/metrics/metrics_test.go::TestDefaultMetricsAndMiddleware`
- `internal-developer-platform/src/features/disaster-recovery/tests/disaster_recovery_api_test.go::TestDisasterRecoveryAPIRoutes`

## Connected Communities

- **v1/handlers +101 dirs** (84 cross-edges)
- **infrastructure/adapters +37 dirs** (54 cross-edges)
- **dead-letter-queue/tests +68 dirs** (42 cross-edges)
- **clients/gateway +22 dirs** (36 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (28 cross-edges)
- **domain/rules +73 dirs** (27 cross-edges)
- **rest/v1 +20 dirs** (26 cross-edges)
- **infra/observability +86 dirs** (25 cross-edges)
- **infrastructure/adapters +26 dirs** (24 cross-edges)
- **infrastructure/adapters +28 dirs** (18 cross-edges)
- **workflow-definitions/tests +53 dirs** (18 cross-edges)
- **infra/observability +45 dirs** (18 cross-edges)
- **infra/observability +177 dirs** (18 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (12 cross-edges)
- **. +41 dirs** (12 cross-edges)
- **infra/config +49 dirs** (11 cross-edges)
- **v1/handlers +47 dirs** (10 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (8 cross-edges)
- **transactional-outbox/tests +40 dirs** (8 cross-edges)
- **. +2 dirs · writeError** (6 cross-edges)
- **observability/metrics +1 dirs** (5 cross-edges)
- **app/bridges +12 dirs** (5 cross-edges)
- **features/optimistic-concurrency-control · MutateWithOCC** (4 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (4 cross-edges)
- **clients/kubernetes +1 dirs** (4 cross-edges)
- **features/deployment-orchestrator** (4 cross-edges)
- **gitops-reconciliation/tests +11 dirs** (3 cross-edges)
- **features/image-security · BuildModule** (3 cross-edges)
- **. +2 dirs · TestPrometheusAdapter_FailureIn…** (3 cross-edges)
- **rest/v1 +1 dirs** (3 cross-edges)
- **. +1 dirs · TestRun_ServeRefusesProductionW…** (3 cross-edges)
- **domain/rules +51 dirs** (3 cross-edges)
- **rest/v1 +8 dirs** (3 cross-edges)
- **clients/certificates +32 dirs** (3 cross-edges)
- **rest/v1 · writeError · cqrs.handler** (3 cross-edges)
- **app/bridges +18 dirs** (3 cross-edges)
- **infrastructure/adapters · ListProjects** (3 cross-edges)
- **rest/v1 +4 dirs** (2 cross-edges)
- **infra/config +27 dirs** (2 cross-edges)
- **rest/v1 +3 dirs** (2 cross-edges)
- **v1/handlers +11 dirs** (2 cross-edges)
- **infrastructure/adapters +68 dirs** (2 cross-edges)
- **infrastructure/adapters +64 dirs** (2 cross-edges)
- **observability/instrument +6 dirs** (2 cross-edges)
- **features/operational-dashboard · TestOperationalDashboard_FullLi…** (2 cross-edges)
- **infra/config +14 dirs** (2 cross-edges)
- **rest/v1 +5 dirs** (2 cross-edges)
- **disaster-recovery/internal · NewDRFailoverWorkflow** (2 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (2 cross-edges)
- **infra/chassis +6 dirs** (2 cross-edges)
- **cmd/idp +4 dirs** (2 cross-edges)
- **infrastructure/adapters +7 dirs** (2 cross-edges)
- **rest/v1 · GetOverview** (2 cross-edges)
- **. +3 dirs · SubscribeInvalidation** (2 cross-edges)
- **infra/chassis · writeProblem** (2 cross-edges)
- **infrastructure/adapters +39 dirs** (2 cross-edges)
- **role-based-access-control/tests +5 dirs** (2 cross-edges)
- **shared/utils · DispatchIdentity** (1 cross-edges)
- **features/compensation-engine · NewPostgresAdapter** (1 cross-edges)
- **tests/chaos +3 dirs** (1 cross-edges)
- **app/bridges +41 dirs** (1 cross-edges)
- **infra/auth +4 dirs** (1 cross-edges)
- **infra/observability · TestTracedPostgresSpans** (1 cross-edges)
- **infra/chassis +3 dirs** (1 cross-edges)
- **features/autoscaling · TestSchema_RejectsMalformedInput** (1 cross-edges)
- **infra/chassis · rewriteErrorBody** (1 cross-edges)
- **features/parallel-execution · NewPostgresAdapter** (1 cross-edges)
- **infra/observability +1 dirs · TestTrace_RejectedRequestExplai…** (1 cross-edges)
- **v1/handlers +2 dirs · writeError · eventual-consistency-monitoring.handler** (1 cross-edges)
- **internal/contracts +12 dirs** (1 cross-edges)
- **features/materialized-views · NewPostgresViewRepositoryAdapter** (1 cross-edges)
- **features/materialized-views · NewService** (1 cross-edges)
- **clients/resilience +8 dirs** (1 cross-edges)
- **infrastructure/adapters · withTenantTx** (1 cross-edges)
- **rest/v1 · Mutate** (1 cross-edges)
- **features/cqrs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1120")
explore(operation:"context", task:"understand v1/handlers +59 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"internal-developer-platform/src/features/identity-integration/tests/identity_integration_test.go::TestIdentityJWKSPreSessionRevocationDelegationCookiesAndTerraform"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
