---
name: gortex-infra-observability-86-dirs
description: "Work in the infra/observability +86 dirs area — 1532 symbols across 107 files (61% cohesion)"
---

# infra/observability +86 dirs

1532 symbols | 107 files | 61% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/audit-trail/tests/integration_test.go`
- `distributed-transaction-engine/src/features/audit-trail/tests/rules_test.go`
- `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/authentication-authorization/tests/authentication-authorization.edgecases_test.go`
- `distributed-transaction-engine/src/features/compensation-engine/tests/compensation.rules_test.go`
- `distributed-transaction-engine/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `distributed-transaction-engine/src/features/distributed-tracing/tests/rules_test.go`
- `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/fencing-tokens/tests/fencing-tokens.scenario_test.go`
- `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.schema.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/index.go`
- `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.edgecases_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.scenario_test.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/tests/reconciliation-engine.integration_test.go`
- `distributed-transaction-engine/src/features/retry-policies/domain/rules/retry-policies.rules.go`
- `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_rules_test.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_service_test.go`
- `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.machine_test.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/workflows/transaction-query-api.search.workflow.go`
- `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.integration_test.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go`
- `distributed-transaction-engine/src/features/transactional-outbox/index.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/ports/outbox.repository.port.go`
- `distributed-transaction-engine/src/features/transactional-outbox/service/outbox.service.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.kafka.integration_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.scenario_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.types.go`
- `distributed-transaction-engine/src/features/workflow-definitions/domain/rules/workflow-definitions.rules.go`
- `distributed-transaction-engine/src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.performance_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.rules_test.go`
- `distributed-transaction-engine/src/infra/auth/middleware.go`
- `distributed-transaction-engine/src/infra/auth/trusted.go`
- `distributed-transaction-engine/src/infra/observability/goroutine.go`
- `distributed-transaction-engine/src/infra/observability/instrumentation_coverage_test.go`
- `distributed-transaction-engine/src/infra/observability/layers.go`
- `distributed-transaction-engine/src/infra/observability/middleware.go`
- `distributed-transaction-engine/src/infra/observability/sqltrace.go`
- `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go`
- `distributed-transaction-engine/src/shared/errors/application.error.go`
- `event-driven-platform/messaging/engine/client/envelope_validator.go`
- `event-driven-platform/messaging/engine/producers/kafka/kafka_producer_adapter.go`
- `event-driven-platform/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `event-driven-platform/src/features/audit-trail/tests/audit_trail_unit_test.go`
- `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.memory.repository.adapter.go`
- `event-driven-platform/src/features/encryption/infrastructure/adapters/encryption.postgres.repository.adapter.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go`
- `event-driven-platform/src/features/event-ordering-protection/infrastructure/adapters/event-ordering-protection.memory.repository.adapter.go`
- `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.postgres.repository.adapter.go`
- `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go`
- `event-driven-platform/src/features/partitioning-strategy/domain/rules/partition.rules.go`
- `event-driven-platform/src/features/partitioning-strategy/tests/partition_rules_test.go`
- `event-driven-platform/src/features/transactional-outbox/tests/outbox_machine_test.go`
- `event-driven-platform/src/infra/chassis/config.go`
- `event-driven-platform/src/infra/config/config.go`
- `event-driven-platform/src/infra/config/tests/config_test.go`
- `internal-developer-platform/src/features/cost-allocation/internal/domain/rules/cost-allocation.rules.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.registry.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/rules/gitops-reconciliation.rules.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/workflows/gitops-reconciliation.workflow.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.argocd.adapter.go`
- `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_fleet_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_performance_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_rollback_test.go`
- `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_rules_test.go`
- `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.gcp.scanner.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/api/rest/v1/kubernetes-workload-provisioning.rest.handler.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.memory.repository.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_workflow_test.go`
- `internal-developer-platform/src/features/platform-regime/tests/platform_regime_test.go`
- `internal-developer-platform/src/features/policy-as-code/internal/api/rest/v1/policy-as-code.rest.handler.go`
- `internal-developer-platform/src/features/policy-as-code/internal/domain/workflows/audit-scan.workflow.go`
- `internal-developer-platform/src/features/policy-as-code/internal/domain/workflows/policy-evaluation.workflow.go`
- `internal-developer-platform/src/features/policy-as-code/internal/service/policy-as-code.service.go`
- `internal-developer-platform/src/features/policy-as-code/tests/policy_service_workflow_test.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/api/rest/v1/role-based-access-control.rest.handler.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/contracts/role-based-access-control.types.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/domain/rules/role-based-access-control.rules.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.postgres.repository.adapter.go`
- `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go`
- `internal-developer-platform/src/features/role-based-access-control/tests/role-based-access-control_phase3_test.go`
- `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go`
- `internal-developer-platform/src/infra/clients/cloudresource/types.go`
- `internal-developer-platform/src/infra/clients/gitops/gitops_test.go`
- `internal-developer-platform/src/infra/clients/resilience/bulkhead.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | uint64, Float64s, copy, len, sort, ... |
| `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go` | lowerKey, nestedMap, k, MaskSensitivePayload, payload, ... |
| `distributed-transaction-engine/src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | results, i, tenantID, ctx, ctx, ... |
| `distributed-transaction-engine/src/features/audit-trail/tests/integration_test.go` | repo, ctx, TestAuditTrail_QuarantinesMissingAttribution, svc, err, ... |
| `distributed-transaction-engine/src/features/audit-trail/tests/rules_test.go` | TestMaskSensitivePayload, masked, input, nested, t, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.types.go` | AllowedCIDRs, ExpiresAt, TenantID, Scopes, RegisterAPIKeyCommand, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | i, tenantID, GetDecisionsByPrincipal, principalID, results, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/tests/authentication-authorization.edgecases_test.go` | ctx, stored, name, closure@202, TestEdgeCases_APIKeysAreStoredOnlyAsHashesAndShownOnce, ... |
| `distributed-transaction-engine/src/features/compensation-engine/tests/compensation.rules_test.go` | plan, forwardSteps, err, t, TestBuildCompensationPlan_Reversal |
| `distributed-transaction-engine/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | FormatTraceparent, err, tc, err, trimmed, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/tests/rules_test.go` | invalids, t, tc, TestParseTraceparent_Valid, t, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | result, ctx, tenantID, limit, GetAudits, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.postgres.repository.adapter.go` | NewPostgresFencingRepositoryAdapter, db, DBExecutor |
| `distributed-transaction-engine/src/features/fencing-tokens/tests/fencing-tokens.scenario_test.go` | stale, closure@27, closure@43, tenant, db, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.schema.go` | compareUTF16, index, right, left, rightUnits, ... |
| `distributed-transaction-engine/src/features/inbox-deduplication/index.go` | Message |
| `distributed-transaction-engine/src/features/manual-intervention/tests/manual-intervention.edgecases_test.go` | err, svc, TestEdgeCases_AuditRecordsVerifiedOperator, t, recorder, ... |
| `distributed-transaction-engine/src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | cp, branches, CreateGroupAtomic, key, exists, ... |
| `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.scenario_test.go` | repo, input, TestScenario_RequiredBranchDispatchFailureCancelsSiblingsAndWaitsForThem, dispatcher, tc, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go` | ctx, tenantID, rec, result, result, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/tests/reconciliation-engine.integration_test.go` | repo, ctx, TestReconciliationServiceIntegration, tenantID, status, ... |
| `distributed-transaction-engine/src/features/retry-policies/domain/rules/retry-policies.rules.go` | currentFingerprint, i, IsDeterministicError, fingerprintHistory, consecutive |
| `distributed-transaction-engine/src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | i, compensationChain, steps, compensationChain, stepID, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go` | ctx, copiedSteps, isAvailable, workerID, isActionable, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_rules_test.go` | compSet, t, eligible, TestRules_FindInitialExecutableSteps, steps, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_service_test.go` | sagaRepo, err, ctx, TestSagaService_DistinctIdempotencyKeysAndOutputPropagation, err, ... |
| `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | sagaID, GetContextEntries, res, key, tenantID, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.machine_test.go` | index, second, t, first, TestListTenantStatusTransitionsIsDeterministic |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | formatted, exponent, formatted, negative, minor, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go` | seen, member, duplicate, child, flattened, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | current, previous, column, row, previous, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/workflows/transaction-query-api.search.workflow.go` | done, steps, OrderSteps, exists, DependsOn, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.integration_test.go` | err, err, now, detail, sq, ... |
| `distributed-transaction-engine/src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go` | exists, records, sagaID, key, tenantID, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go` | PublishRequest, PartitionKey, Payload, Topic, Headers |
| `distributed-transaction-engine/src/features/transactional-outbox/index.go` | brokerAddress, NewService, NewMemoryPublisher, ServiceDeps, options, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | writer, index, ctx, topic, Transport, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/ports/outbox.repository.port.go` | KafkaPublisherPort |
| `distributed-transaction-engine/src/features/transactional-outbox/service/outbox.service.go` | Tracer, workerID, publishable, leaseDuration, deps, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.kafka.integration_test.go` | address, address, key, err, t, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.scenario_test.go` | unpublished, published, count, outcomes, started, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.types.go` | StepDefinition, When, StepID, IsPivot, MaxRetries, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/domain/rules/workflow-definitions.rules.go` | queue, topologicalOrder, components, stepMap, undirectedAdj, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go` | ctx, ok, end, offset, limit, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.performance_test.go` | steps, res, i, BenchmarkDAGTopologyValidation_SmallDAG, b |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.rules_test.go` | result, result, t, steps, TestWorkflowRules_InvalidGraphsReturn400, ... |
| `distributed-transaction-engine/src/infra/auth/middleware.go` | tenantID, index, segments, pathTenantMismatch, path |
| `distributed-transaction-engine/src/infra/auth/trusted.go` | pathTenant, path, segments, index |
| `distributed-transaction-engine/src/infra/observability/goroutine.go` | stack, index, stack, currentWrapper, id, ... |
| `distributed-transaction-engine/src/infra/observability/instrumentation_coverage_test.go` | ok, violations, results, reportViolations, function, ... |
| `distributed-transaction-engine/src/infra/observability/layers.go` | mutex, releaseTracked, id, goid, id, ... |
| `distributed-transaction-engine/src/infra/observability/middleware.go` | parts, tenantID, index, part, resolveTenant, ... |
| `distributed-transaction-engine/src/infra/observability/sqltrace.go` | IsValid, fields, validator, statement, call, ... |
| `distributed-transaction-engine/src/infra/observability/tracing_layers_test.go` | t, input, long, want, TestSanitizeTextRedactsSensitiveValues, ... |
| `distributed-transaction-engine/src/shared/errors/application.error.go` | Error |
| `event-driven-platform/messaging/engine/client/envelope_validator.go` | parsedTime, Validate, env, err, err, ... |
| `event-driven-platform/messaging/engine/producers/kafka/kafka_producer_adapter.go` | k, out, headers, out, keys, ... |
| `event-driven-platform/src/features/audit-trail/domain/rules/audit-trail.rules.go` | current, nextLevel, nextLevel, ComputeMerkleRoot, i, ... |
| `event-driven-platform/src/features/audit-trail/tests/audit_trail_unit_test.go` | root, t, TestComputeMerkleRoot, h1, hashes |
| `event-driven-platform/src/features/dead-letter-handling/infrastructure/adapters/dead-letter-handling.memory.repository.adapter.go` | tenantID, rec, results, end, status, ... |
| `event-driven-platform/src/features/encryption/infrastructure/adapters/encryption.postgres.repository.adapter.go` | key, NewSimulatedKMSClient, SimulatedKMSClient, key, MasterKey |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go` | params, UpdateStepState, steps |
| `event-driven-platform/src/features/event-ordering-protection/infrastructure/adapters/event-ordering-protection.memory.repository.adapter.go` | limit, end, res, rec, tenantID, ... |
| `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.postgres.repository.adapter.go` | err, updated, ctx, updated, metadata, ... |
| `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go` | LagRecords, TopicName, ThroughputEPS, IsAlertBreached, PartitionID, ... |
| `event-driven-platform/src/features/partitioning-strategy/domain/rules/partition.rules.go` | topicName, remediation, CalculateSkewMetrics, medianRate, medianRate, ... |
| `event-driven-platform/src/features/partitioning-strategy/tests/partition_rules_test.go` | TestPartitionRules_CalculateSkewMetrics, t, closure@89, closure@109 |
| `event-driven-platform/src/features/transactional-outbox/tests/outbox_machine_test.go` | input, TestValidateOutboxInputRejectsEmptyFields, t, err |
| `event-driven-platform/src/infra/chassis/config.go` | closure@58, content, expandEnv |
| `event-driven-platform/src/infra/config/config.go` | trimmed, brokers, parts, p, list, ... |
| `event-driven-platform/src/infra/config/tests/config_test.go` | brokers, TestGetBrokerList, t |
| `internal-developer-platform/src/features/cost-allocation/internal/domain/rules/cost-allocation.rules.go` | gapDays, EvaluateExportGaps |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.registry.adapter.go` | out, ListOutbox |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/contracts/gitops-reconciliation.types.go` | FieldPath, LiveValue, ClusterName, TargetRevision, FleetRolloutResult, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/rules/gitops-reconciliation.rules.go` | currentWave, GroupManifestsBySyncWave, currentBatch, ordered, Annotations, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/domain/workflows/gitops-reconciliation.workflow.go` | ReconciliationStep, sorted, PlanWaveBatches, steps, manifests, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/infrastructure/adapters/gitops-reconciliation.argocd.adapter.go` | ctx, GetDetailedDrift, revision, repoURL, ctx, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/internal/service/gitops-reconciliation.service.go` | ctx, cmd, closure@669, ExecuteFleetRingRollout |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_fleet_test.go` | TestFleetRingRolloutSuccess, cmd, err, t, svc, ... |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_performance_test.go` | i, manifests, b, BenchmarkSortBySyncWave |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_rollback_test.go` | batches, t, manifests, TestSyncWaveGroupingRule |
| `internal-developer-platform/src/features/gitops-reconciliation/tests/gitops_reconciliation_rules_test.go` | t, sorted, manifests, TestSortBySyncWave |
| `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go` | VulnerabilitySeverity |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.gcp.scanner.adapter.go` | vulns, ctx, repository, occ, ScanImage, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/api/rest/v1/kubernetes-workload-provisioning.rest.handler.go` | extractWorkloadID, parts, id, urlPath, trimmed |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go` | res, resources, ValidateKubernetesAPIVersions, depAPI, deprecatedAPIs, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.memory.repository.adapter.go` | tenantID, ctx, matched, end, ev, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go` | cmd, res, ctx, validatePlatformRegime, err |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go` | TestValidateKubernetesAPIVersions, ok, validResources, okDep, violations, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_workflow_test.go` | cmd, err, expectedSteps, t, TestExecuteDecommissionDAG_ExecutesAllSteps, ... |
| `internal-developer-platform/src/features/platform-regime/tests/platform_regime_test.go` | t, violations, TestValidateWorkloadAgainstRegime, cmd, ok, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/api/rest/v1/policy-as-code.rest.handler.go` | id, parts, urlPath, trimmed, urlPath, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/domain/workflows/audit-scan.workflow.go` | trimmedWorkload, ExecuteAuditScan, hasException, report, Findings, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/domain/workflows/policy-evaluation.workflow.go` | ResourceJSON, Exceptions, Namespace, Violations, Policies, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/service/policy-as-code.service.go` | err, tenantID, repo, GetActiveExceptionForWorkload, closure@186, ... |
| `internal-developer-platform/src/features/policy-as-code/tests/policy_service_workflow_test.go` | err, err, viols, err, err, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/api/rest/v1/role-based-access-control.rest.handler.go` | parts, r, trimmed, subjectID, extractGrantIDFromRequest, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/contracts/role-based-access-control.types.go` | Action, Permission, Permission, Findings, Reason, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/domain/rules/role-based-access-control.rules.go` | visited, AnalyzeLeastPrivilege, p, seeds, findings, ... |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.audit.adapter.go` | copied, ListEvents |
| `internal-developer-platform/src/features/role-based-access-control/internal/infrastructure/adapters/role-based-access-control.postgres.repository.adapter.go` | closure@380, ctx, LoadRolePermissions |
| `internal-developer-platform/src/features/role-based-access-control/internal/service/role-based-access-control.service.go` | r, merged, ctx, pruned, roleFindings, ... |
| `internal-developer-platform/src/features/role-based-access-control/tests/role-based-access-control_phase3_test.go` | pruned, TestAnalyzeLeastPrivilegeAndPrune, roles, report, now, ... |
| `internal-developer-platform/src/infra/clients/cloudresource/cloud_resource_client.go` | id, stringsTrimSuffix, suffix, s, ctx, ... |
| `internal-developer-platform/src/infra/clients/cloudresource/types.go` | ActiveCount, OrphanedCount, TotalManaged, LedgerReconciliationReport, OrphanedResourceIDs |
| `internal-developer-platform/src/infra/clients/gitops/gitops_test.go` | files, err, TestGitManifestCommitterSuccess, ctx, res, ... |
| `internal-developer-platform/src/infra/clients/resilience/bulkhead.go` | InFlight |

## Connected Communities

- **domain/rules +73 dirs** (76 cross-edges)
- **infrastructure/adapters +64 dirs** (71 cross-edges)
- **v1/handlers +101 dirs** (46 cross-edges)
- **infrastructure/adapters +37 dirs** (32 cross-edges)
- **infrastructure/adapters +28 dirs** (30 cross-edges)
- **infrastructure/adapters +68 dirs** (25 cross-edges)
- **infra/observability +177 dirs** (23 cross-edges)
- **workflow-definitions/tests +53 dirs** (21 cross-edges)
- **dead-letter-queue/tests +68 dirs** (21 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (18 cross-edges)
- **cmd/idp +4 dirs** (13 cross-edges)
- **. +41 dirs** (11 cross-edges)
- **infra/config +14 dirs** (10 cross-edges)
- **clients/gateway +22 dirs** (7 cross-edges)
- **v1/handlers +59 dirs** (7 cross-edges)
- **infra/config +49 dirs** (6 cross-edges)
- **infra/observability +45 dirs** (6 cross-edges)
- **clients/certificates +32 dirs** (6 cross-edges)
- **domain/rules +51 dirs** (5 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (5 cross-edges)
- **v1/handlers +47 dirs** (5 cross-edges)
- **infrastructure/adapters +26 dirs** (4 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (4 cross-edges)
- **internal/contracts +12 dirs** (4 cross-edges)
- **transactional-outbox/tests +40 dirs** (4 cross-edges)
- **. +1 dirs · relay** (4 cross-edges)
- **infrastructure/adapters +8 dirs** (4 cross-edges)
- **features/manual-intervention · TestEdgeCases_UnauthenticatedMo…** (3 cross-edges)
- **shared/middleware +10 dirs** (3 cross-edges)
- **clients/kms +13 dirs** (2 cross-edges)
- **gitops-reconciliation/tests +11 dirs** (2 cross-edges)
- **internal/infrastructure** (2 cross-edges)
- **features/transactional-outbox · NewOutboxStateMachine** (1 cross-edges)
- **. +4 dirs · PruneApplied** (1 cross-edges)
- **internal/contracts +14 dirs** (1 cross-edges)
- **features/reconciliation-engine · EvaluateReconciliationInput** (1 cross-edges)
- **infrastructure/adapters +10 dirs** (1 cross-edges)
- **features/policy-as-code · TestPolicyViolationPersistenceA…** (1 cross-edges)
- **domain/rules · NormalizeNode** (1 cross-edges)
- **infra/chassis +3 dirs** (1 cross-edges)
- **features/compensation-engine · BuildCompensationPlan** (1 cross-edges)
- **rest/v1 +5 dirs** (1 cross-edges)
- **. +12 dirs** (1 cross-edges)
- **features/transaction-query-api · Node** (1 cross-edges)
- **features · mapToViolation** (1 cross-edges)
- **rest/v1 +8 dirs** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **clients/resilience +8 dirs** (1 cross-edges)
- **features/reconciliation-engine · MemoryReconciliationRepositoryA…** (1 cross-edges)
- **role-based-access-control/tests +5 dirs** (1 cross-edges)
- **infrastructure/adapters +39 dirs** (1 cross-edges)
- **features/reconciliation-engine · TestReconciliationMachineValidT…** (1 cross-edges)
- **infra/messaging · ReconcileSecure** (1 cross-edges)
- **parallel-execution/tests** (1 cross-edges)
- **features/policy-as-code · TestPolicyRules_NonExceptableCa…** (1 cross-edges)
- **infra/observability +3 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-721")
explore(operation:"context", task:"understand infra/observability +86 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
