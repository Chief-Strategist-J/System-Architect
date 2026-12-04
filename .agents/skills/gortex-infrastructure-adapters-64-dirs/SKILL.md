---
name: gortex-infrastructure-adapters-64-dirs
description: "Work in the infrastructure/adapters +64 dirs area — 1688 symbols across 78 files (73% cohesion)"
---

# infrastructure/adapters +64 dirs

1688 symbols | 78 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/parallel-execution/domain/machines/parallel-execution.machine.go`
- `distributed-transaction-engine/src/features/parallel-execution/service/parallel-execution.service.go`
- `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.scenario_test.go`
- `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_service_test.go`
- `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.dispatcher.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.schema.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.history.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go`
- `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/queries/transaction-query-api.sql.queries.go`
- `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go`
- `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.schema_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/domain/rules/workflow-definitions.rules.go`
- `distributed-transaction-engine/src/infra/auth/verifier.go`
- `distributed-transaction-engine/src/infra/config/config_test.go`
- `distributed-transaction-engine/src/infra/config/database_config.go`
- `distributed-transaction-engine/src/infra/messaging/reconcile.go`
- `distributed-transaction-engine/src/shared/types/envelope.types.go`
- `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go`
- `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.memory.repository.adapter.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter_test.go`
- `event-driven-platform/src/features/consumer-groups/infrastructure/adapters/consumer-groups.memory.repository.adapter.go`
- `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.schema.go`
- `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.types.go`
- `event-driven-platform/src/features/dead-letter-handling/tests/dead_letter_handling_validation_test.go`
- `event-driven-platform/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_service_test.go`
- `event-driven-platform/src/features/idempotent-consumers/contracts/idempotent-consumers.schema.go`
- `event-driven-platform/src/features/idempotent-consumers/contracts/idempotent-consumers.types.go`
- `event-driven-platform/src/features/idempotent-consumers/tests/idempotent_consumers_validation_test.go`
- `event-driven-platform/src/features/offset-management/contracts/offset-management.types.go`
- `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.memory.repository.adapter.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.schema.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go`
- `event-driven-platform/src/features/schema-evolution/domain/rules/schema-evolution.rules.go`
- `event-driven-platform/src/features/schema-evolution/service/schema-evolution.service.go`
- `event-driven-platform/src/features/transactional-outbox/domain/rules/transactional-outbox.rules.go`
- `event-driven-platform/src/features/transactional-outbox/tests/outbox_machine_test.go`
- `external-call::dep:github.com/lib/pq`
- `internal-developer-platform/src/app/bridges/orchestrator__governance.bridge.go`
- `internal-developer-platform/src/features/autoscaling/autoscaling.module.go`
- `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.types.go`
- `internal-developer-platform/src/features/autoscaling/internal/domain/rules/autoscaling.rules.go`
- `internal-developer-platform/src/features/autoscaling/internal/domain/rules/autoscaling.serverless.rules.go`
- `internal-developer-platform/src/features/autoscaling/tests/autoscaling_fixtures_test.go`
- `internal-developer-platform/src/features/autoscaling/tests/autoscaling_test.go`
- `internal-developer-platform/src/features/cost-allocation/internal/domain/rules/cost-allocation.rules.go`
- `internal-developer-platform/src/features/deployment-orchestrator/deployment-orchestrator.module.go`
- `internal-developer-platform/src/features/deployment-orchestrator/index.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/contracts/deployment-orchestrator.types.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/infrastructure/adapters/gate_and_rollout.adapter.go`
- `internal-developer-platform/src/features/deployment-orchestrator/tests/deployment_orchestrator_test.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/memory_repository.adapter.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/prometheus_analysis.adapter.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/contracts/disaster-recovery.types.go`
- `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go`
- `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go`
- `internal-developer-platform/src/features/health-checks/health-checks.module.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.memory.repository.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.scanner.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/contracts/kubernetes-workload-provisioning.types.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.memory.repository.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go`
- `internal-developer-platform/src/features/platform-regime/internal/contracts/platform-regime.types.go`
- `internal-developer-platform/src/features/platform-regime/internal/domain/rules/platform-regime.rules.go`
- `internal-developer-platform/src/features/policy-as-code/internal/domain/workflows/policy-evaluation.workflow.go`
- `internal-developer-platform/src/infra/clients/cluster/cluster_client.go`
- `internal-developer-platform/src/infra/clients/cluster/posture_validator.go`
- `internal-developer-platform/src/infra/clients/cluster/types.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Join, Itoa, Fields, append, ParseFloat |
| `distributed-transaction-engine/src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | err, ctx, SaveAPIKey, record |
| `distributed-transaction-engine/src/features/parallel-execution/domain/machines/parallel-execution.machine.go` | b, cmds, cmds, cmds, BranchID, ... |
| `distributed-transaction-engine/src/features/parallel-execution/service/parallel-execution.service.go` | cmd, failures, running, groupID, tenantID, ... |
| `distributed-transaction-engine/src/features/parallel-execution/tests/parallel-execution.scenario_test.go` | branchID, CancelBranch, branchID, CompensateBranch |
| `distributed-transaction-engine/src/features/saga-orchestration/tests/saga_execution_service_test.go` | ctx, idempotencyKey, input, output, CompensateStep, ... |
| `distributed-transaction-engine/src/features/sequential-execution/infrastructure/adapters/sequential-execution.dispatcher.adapter.go` | CompensateStep, stepIndex, stepIndex, DispatchStep |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.schema.go` | NewLimitRangeError |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go` | KeysetPosition, TenantID, Keys, InjectedPredicates, Last, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | defaults, fields, ValidateProjection, registry, requested, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.history.repository.adapter.go` | args, compileTimelineQuery, statement, statement, tenantID, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go` | err, selectList, plan, order, names, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go` | err, rows, tenantID, ctx, selectList, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/infrastructure/queries/transaction-query-api.sql.queries.go` | Operand, Expression, Kind, ColumnSpec, ColumnKind |
| `distributed-transaction-engine/src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go` | err, state, stepEntitle, fields, uses |
| `distributed-transaction-engine/src/features/transaction-query-api/tests/transaction-query-api.schema_test.go` | TestSchema_LimitRangeErrorShape, t, want, err |
| `distributed-transaction-engine/src/features/workflow-definitions/domain/rules/workflow-definitions.rules.go` | deg, visited, cycleStart, path, path, ... |
| `distributed-transaction-engine/src/infra/auth/verifier.go` | seen, merged, merged, mergeScopes, parsed, ... |
| `distributed-transaction-engine/src/infra/config/config_test.go` | got, cfg, want, t, TestDatabaseDSN_QuotesEveryValueSoCredentialsCannotInjectParameters |
| `distributed-transaction-engine/src/infra/config/database_config.go` | pair, pairs, parts, DSN, pairs, ... |
| `distributed-transaction-engine/src/infra/messaging/reconcile.go` | brokers, ctx, dialer, topic, report, ... |
| `distributed-transaction-engine/src/shared/types/envelope.types.go` | Issue, RejectedValue, ResponseErrorDetail, Field, Rule |
| `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go` | Reason, CorrelationID, SourceService, HandlerID, ExternalID, ... |
| `event-driven-platform/src/features/backpressure/infrastructure/adapters/backpressure.memory.repository.adapter.go` | result, RecordAuditLog, result, tenantID, audits, ... |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter_test.go` | want, t, err, srv, closure@74, ... |
| `event-driven-platform/src/features/consumer-groups/infrastructure/adapters/consumer-groups.memory.repository.adapter.go` | RecordRebalance, ctx, l |
| `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.schema.go` | details, err, ValidateQuarantineInput, details, input, ... |
| `event-driven-platform/src/features/dead-letter-handling/contracts/dead-letter-handling.types.go` | AggregateType, EventType, FailureReason, AggregateVersion, HandlerID, ... |
| `event-driven-platform/src/features/dead-letter-handling/tests/dead_letter_handling_validation_test.go` | bad, err, validQuarantineInput, err, t, ... |
| `event-driven-platform/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | parts, sanitized, sanitized, SanitizeAttributes, attributes, ... |
| `event-driven-platform/src/features/event-driven-communication/tests/event_driven_communication_unit_test.go` | SaveOutboundCommand, cmd |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_service_test.go` | r, RecordCheckRun |
| `event-driven-platform/src/features/idempotent-consumers/contracts/idempotent-consumers.schema.go` | event, details, details, details, details, ... |
| `event-driven-platform/src/features/idempotent-consumers/contracts/idempotent-consumers.types.go` | SemanticClass |
| `event-driven-platform/src/features/idempotent-consumers/tests/idempotent_consumers_validation_test.go` | TestValidateInboundConsumerEvent_EventIDAndSemanticClass, ev, err, validInboundEvent, t, ... |
| `event-driven-platform/src/features/offset-management/contracts/offset-management.types.go` | Topic, Reason, PreviousOffset, OperationType, Partition, ... |
| `event-driven-platform/src/features/offset-management/infrastructure/adapters/offset-management.memory.repository.adapter.go` | RecordAuditLog, log, ctx |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.schema.go` | in, NormalizeEvaluateDecommissionInput |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go` | DecommissionCheckOutput, SubjectName, TelemetryReadCount, CanDecommission, ZeroLagDays, ... |
| `event-driven-platform/src/features/schema-evolution/domain/rules/schema-evolution.rules.go` | reasons, in, reasons, EvaluateDecommissionCheck, reasons, ... |
| `event-driven-platform/src/features/schema-evolution/service/schema-evolution.service.go` | out, ctx, err, EvaluateDecommission, in, ... |
| `event-driven-platform/src/features/transactional-outbox/domain/rules/transactional-outbox.rules.go` | err, details, details, IsPayloadSizeValid, details, ... |
| `event-driven-platform/src/features/transactional-outbox/tests/outbox_machine_test.go` | err, oversizedPayload, input, t, TestValidateOutboxInputRejectsOversizedPayload |
| `external-call::dep:github.com/lib/pq` | github.com/lib/pq |
| `internal-developer-platform/src/app/bridges/orchestrator__governance.bridge.go` | reports, req, Catalog, OrchestratorEcosystemBridge, ctx, ... |
| `internal-developer-platform/src/features/autoscaling/autoscaling.module.go` | tenantID, replicas, replicas, defaultEvaluatePlanInput, workloadName, ... |
| `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.types.go` | BehindInterceptor, DynamicStableScale, OperatorApprovalRecorded, Backbone, Vertical, ... |
| `internal-developer-platform/src/features/autoscaling/internal/domain/rules/autoscaling.rules.go` | canary, EvaluateAll, out, out, vpaMetric, ... |
| `internal-developer-platform/src/features/autoscaling/internal/domain/rules/autoscaling.serverless.rules.go` | out, out, plan, out, serverless, ... |
| `internal-developer-platform/src/features/autoscaling/tests/autoscaling_fixtures_test.go` | closure@119, closure@84, closure@173, closure@112, withKafkaConsumer, ... |
| `internal-developer-platform/src/features/autoscaling/tests/autoscaling_test.go` | v, hasCode, TestEvaluatePubSubConsumerFloor_CompliantConsumerAllowed, signal, t, ... |
| `internal-developer-platform/src/features/cost-allocation/internal/domain/rules/cost-allocation.rules.go` | found, violations, violations, violations, input, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/deployment-orchestrator.module.go` | status, out, r, status, status, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/index.go` | Environment, Module, TenantID, EcosystemStageReport, Namespace, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/contracts/deployment-orchestrator.types.go` | StageResult, Ref, Environment, ServiceName, Port, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/infrastructure/adapters/gate_and_rollout.adapter.go` | req, secErr, req, CheckImageAdmission, stages, ... |
| `internal-developer-platform/src/features/deployment-orchestrator/tests/deployment_orchestrator_test.go` | EvaluatePreDeployGovernance, EvaluatePostDeployGovernance, stubEcosystem |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/memory_repository.adapter.go` | RecordAnalysisRun, run |
| `internal-developer-platform/src/features/deployment-strategies/internal/infrastructure/adapters/prometheus_analysis.adapter.go` | v, parseErr, prometheusQueryRangeResponse, out, valStr, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/contracts/disaster-recovery.types.go` | OverallStatus, LatencyMs, Message, ReadinessCheckResult, PlanID, ... |
| `internal-developer-platform/src/features/disaster-recovery/internal/service/disaster-recovery.service.go` | tenantID, planID, boolToStatus, CheckReadiness, closure@156, ... |
| `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go` | AccessGrantState |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go` | expectedFolder, findings, violations, dst, item, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.postgres.registry.adapter.go` | rows, state, envUID, out, a, ... |
| `internal-developer-platform/src/features/health-checks/health-checks.module.go` | CheckReadiness, ctx |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.memory.repository.adapter.go` | RecordAuditEvent, ev |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.scanner.adapter.go` | tenantID, stmt, SaveVEXStatement, key |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/contracts/kubernetes-workload-provisioning.types.go` | EnableDataAccessLogs, DestinationBucket, Admitted, AdmissionReport, MountPath, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/domain/rules/kubernetes-workload-provisioning.rules.go` | violations, critical, crdOk, ValidateTenantCRDAndClusterScope, ValidateKMSKeyCustody, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/infrastructure/adapters/kubernetes-workload-provisioning.memory.repository.adapter.go` | event, RecordTimelineEvent, ctx |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/service/kubernetes-workload-provisioning.service.go` | closure@148, ctx, evaluateAdmission, mutations, cmd |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go` | sameProjectKey, TestValidateImageSupplyChain_BreakglassBypass, TestValidateCostAndChargebackLabels, violations, mounts, ... |
| `internal-developer-platform/src/features/platform-regime/internal/contracts/platform-regime.types.go` | Message, ComplianceViolation, Rule |
| `internal-developer-platform/src/features/platform-regime/internal/domain/rules/platform-regime.rules.go` | allowedReg, violations, regionAllowed, critical, violations, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/domain/workflows/policy-evaluation.workflow.go` | input, exc, isPlatformAdmin, violation, verdict, ... |
| `internal-developer-platform/src/infra/clients/cluster/cluster_client.go` | spec, record, ProvisionCluster, closure@31, ctx, ... |
| `internal-developer-platform/src/infra/clients/cluster/posture_validator.go` | checks, remediation, expectedPool, checks, spec, ... |
| `internal-developer-platform/src/infra/clients/cluster/types.go` | ShieldedNodes, GKEClusterSpec, ReleaseChannel, Description, Passed, ... |

## Entry Points

- `internal-developer-platform/src/app/bridges/orchestrator__governance.bridge.go::OrchestratorEcosystemBridge.EvaluatePostDeployGovernance`

## Connected Communities

- **infra/observability +86 dirs** (95 cross-edges)
- **domain/rules +73 dirs** (47 cross-edges)
- **workflow-definitions/tests +53 dirs** (46 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (39 cross-edges)
- **v1/handlers +101 dirs** (22 cross-edges)
- **infrastructure/adapters +68 dirs** (12 cross-edges)
- **transaction-query-api/contracts +4 dirs** (10 cross-edges)
- **clients/gateway +22 dirs** (9 cross-edges)
- **infra/observability +177 dirs** (7 cross-edges)
- **infrastructure/adapters +28 dirs** (7 cross-edges)
- **. +41 dirs** (6 cross-edges)
- **infrastructure/adapters +6 dirs** (6 cross-edges)
- **shared/middleware +10 dirs** (5 cross-edges)
- **infrastructure/adapters +39 dirs** (5 cross-edges)
- **features · mapToViolation** (5 cross-edges)
- **dead-letter-queue/tests +68 dirs** (4 cross-edges)
- **transactional-outbox/tests +40 dirs** (3 cross-edges)
- **domain/rules +51 dirs** (3 cross-edges)
- **clients/certificates +32 dirs** (3 cross-edges)
- **app/bridges +41 dirs** (2 cross-edges)
- **. +12 dirs** (2 cross-edges)
- **domain/rules +3 dirs · queryError** (2 cross-edges)
- **features/cost-allocation · SelectRuleSet** (1 cross-edges)
- **features/transaction-query-api · HasEntitlement** (1 cross-edges)
- **internal/contracts +12 dirs** (1 cross-edges)
- **v1/handlers +59 dirs** (1 cross-edges)
- **infra/chassis +6 dirs** (1 cross-edges)
- **features/kubernetes-workload-provisioning · TestValidateMeshCRDCompatibilit…** (1 cross-edges)
- **infrastructure/adapters · compileAggregateExpression** (1 cross-edges)
- **features/parallel-execution · ParallelBranchInstance** (1 cross-edges)
- **features/parallel-execution · EvaluateJoinPolicy** (1 cross-edges)
- **. +2 dirs · TestPrometheusAdapter_FailureIn…** (1 cross-edges)
- **rest/v1 +8 dirs** (1 cross-edges)
- **features/cost-allocation · mapToIdleLines** (1 cross-edges)
- **infrastructure/adapters +37 dirs** (1 cross-edges)
- **domain/rules · containsFloat** (1 cross-edges)
- **infrastructure/adapters · TestCreateRequestShape** (1 cross-edges)
- **rest/v1 +20 dirs** (1 cross-edges)
- **features/kubernetes-workload-provisioning · TestValidateMeshSecurity_Produc…** (1 cross-edges)
- **features/policy-as-code · TestPolicyRules_NonExceptableCa…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1000")
explore(operation:"context", task:"understand infrastructure/adapters +64 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"internal-developer-platform/src/app/bridges/orchestrator__governance.bridge.go::OrchestratorEcosystemBridge.EvaluatePostDeployGovernance"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
