---
name: gortex-multi-tenant-event-isolation-tests-100-dirs
description: "Work in the multi-tenant-event-isolation/tests +100 dirs area — 1467 symbols across 134 files (73% cohesion)"
---

# multi-tenant-event-isolation/tests +100 dirs

1467 symbols | 134 files | 73% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.schema.go`
- `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `distributed-transaction-engine/src/features/audit-trail/tests/rules_test.go`
- `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.schema.go`
- `distributed-transaction-engine/src/features/compensation-engine/contracts/compensation.schema.go`
- `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.schema.go`
- `distributed-transaction-engine/src/features/crash-recovery/contracts/crash-recovery.schema.go`
- `distributed-transaction-engine/src/features/crash-recovery/domain/rules/crash-recovery.rules.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go`
- `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.schema.go`
- `distributed-transaction-engine/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `distributed-transaction-engine/src/features/distributed-tracing/tests/rules_test.go`
- `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.schema.go`
- `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.types.go`
- `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.schema.go`
- `distributed-transaction-engine/src/features/inbox-deduplication/contracts/inbox-deduplication.schema.go`
- `distributed-transaction-engine/src/features/manual-intervention/contracts/manual-intervention.schema.go`
- `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.schema.go`
- `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `distributed-transaction-engine/src/features/operational-dashboard/domain/rules/operational-dashboard.rules.go`
- `distributed-transaction-engine/src/features/operational-dashboard/tests/operational-dashboard.rules_test.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.schema.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/service/optimistic-concurrency-control.service.go`
- `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.integration_test.go`
- `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.schema.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/contracts/reconciliation-engine.schema.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/contracts/reconciliation-engine.types.go`
- `distributed-transaction-engine/src/features/reconciliation-engine/domain/rules/reconciliation-engine.rules.go`
- `distributed-transaction-engine/src/features/retry-policies/contracts/retry-policies.schema.go`
- `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.schema.go`
- `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.schema.go`
- `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.types.go`
- `distributed-transaction-engine/src/features/sequential-execution/contracts/sequential-execution.schema.go`
- `distributed-transaction-engine/src/features/sequential-execution/contracts/sequential-execution.types.go`
- `distributed-transaction-engine/src/features/sequential-execution/domain/rules/sequential-execution.rules.go`
- `distributed-transaction-engine/src/features/sequential-execution/tests/sequential-execution.rules_test.go`
- `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.schema.go`
- `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.types.go`
- `distributed-transaction-engine/src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.schema_test.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.schema.go`
- `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `distributed-transaction-engine/src/features/transaction-state-machine/contracts/transaction-state-machine.schema.go`
- `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.schema.go`
- `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go`
- `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.performance_test.go`
- `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.schema_test.go`
- `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.schema.go`
- `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.rules_test.go`
- `distributed-transaction-engine/src/features/workflow-versioning/contracts/workflow-versioning.schema.go`
- `distributed-transaction-engine/src/features/workflow-versioning/domain/rules/workflow-versioning.rules.go`
- `distributed-transaction-engine/src/features/workflow-versioning/tests/workflow-versioning.rules_test.go`
- `distributed-transaction-engine/src/infra/auth/middleware.go`
- `distributed-transaction-engine/src/infra/auth/trusted.go`
- `distributed-transaction-engine/src/infra/config/auth_config.go`
- `distributed-transaction-engine/src/infra/config/database_config.go`
- `distributed-transaction-engine/src/infra/config/messaging_config.go`
- `distributed-transaction-engine/src/infra/observability/tracing_config.go`
- `distributed-transaction-engine/src/shared/errors/application.error.go`
- `event-driven-platform/src/features/audit-trail/contracts/audit-trail.schema.go`
- `event-driven-platform/src/features/audit-trail/contracts/audit-trail.types.go`
- `event-driven-platform/src/features/audit-trail/tests/audit_trail_unit_test.go`
- `event-driven-platform/src/features/backpressure/contracts/backpressure.schema.go`
- `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go`
- `event-driven-platform/src/features/backpressure/tests/backpressure_test.go`
- `event-driven-platform/src/features/cdc-integration/contracts/cdc.schema.go`
- `event-driven-platform/src/features/cdc-integration/contracts/cdc.types.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter.go`
- `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter_test.go`
- `event-driven-platform/src/features/cqrs/contracts/cqrs.schema.go`
- `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go`
- `event-driven-platform/src/features/cqrs/service/cqrs.service.go`
- `event-driven-platform/src/features/dead-letter-handling/domain/rules/dead-letter-handling.rules.go`
- `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go`
- `event-driven-platform/src/features/encryption/contracts/encryption.schema.go`
- `event-driven-platform/src/features/encryption/contracts/encryption.types.go`
- `event-driven-platform/src/features/encryption/domain/rules/encryption.rules.go`
- `event-driven-platform/src/features/encryption/service/encryption.service.go`
- `event-driven-platform/src/features/encryption/tests/encryption_unit_test.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.schema.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.schema.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go`
- `event-driven-platform/src/features/event-ordering-protection/contracts/event-ordering-protection.schema.go`
- `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.schema.go`
- `event-driven-platform/src/features/event-versioning/domain/rules/event-versioning.rules.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.schema.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.schema.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go`
- `event-driven-platform/src/features/materialized-views/domain/rules/materialized-views.rules.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/contracts/tenant.schema.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/contracts/tenant.types.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/domain/rules/tenant.rules.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/service/multi_tenant.service.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_concurrency_interleaving_test.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_ingress_suspended_test.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_isolation_integration_test.go`
- `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_rules_test.go`
- `event-driven-platform/src/features/partitioning-strategy/contracts/partition.schema.go`
- `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go`
- `event-driven-platform/src/features/partitioning-strategy/domain/rules/partition.rules.go`
- `event-driven-platform/src/features/partitioning-strategy/tests/partition_rules_test.go`
- `event-driven-platform/src/features/replay-mechanism/contracts/replay.schema.go`
- `event-driven-platform/src/features/replay-mechanism/contracts/replay.types.go`
- `event-driven-platform/src/features/replay-mechanism/tests/replay_test.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.schema.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go`
- `event-driven-platform/src/shared/errors/application.error.go`
- `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.schema.go`
- `internal-developer-platform/src/features/deployment-orchestrator/internal/domain/rules/deployment-orchestrator.rules.go`
- `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.schema.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.terraform.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/api/rest/v1/identity-integration.rest.handler.go`
- `internal-developer-platform/src/features/identity-integration/internal/domain/rules/identity-integration.rules.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go`
- `internal-developer-platform/src/features/identity-integration/internal/infrastructure/ports/identity-integration.ports.go`
- `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go`
- `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go`
- `internal-developer-platform/src/features/image-security/internal/domain/rules/image-security.rules.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.gcp.scanner.adapter.go`
- `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.http.scanner.adapter.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/contracts/kubernetes-workload-provisioning.types.go`
- `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go`
- `internal-developer-platform/src/features/self-service-provisioning/internal/domain/rules/self-service-provisioning.rules.go`
- `internal-developer-platform/src/infra/clients/gateway/route_generator.go`
- `internal-developer-platform/src/infra/clients/gateway/types.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Sscanf, SplitN, Cut, SetCookie, TrimSpace, ... |
| `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.schema.go` | cmd, ValidateVerifyChain, query, cmd, cmd, ... |
| `distributed-transaction-engine/src/features/audit-trail/domain/rules/audit-trail.rules.go` | tenantID, ValidateAttribution, actorID, cleanActor, cleanTenant |
| `distributed-transaction-engine/src/features/audit-trail/tests/rules_test.go` | valid, valid, TestValidateAttribution_RejectsDefaultsAndEmpty, valid, valid, ... |
| `distributed-transaction-engine/src/features/authentication-authorization/contracts/authentication-authorization.schema.go` | ValidateAuthorizeRequest, ValidateAuthenticateWebhook, ValidateAuthenticateService, cmd, ValidateAuthenticateToken, ... |
| `distributed-transaction-engine/src/features/compensation-engine/contracts/compensation.schema.go` | input, ValidateTriggerCompensationInput, step, ValidateCompleteStepCompensationInput, input |
| `distributed-transaction-engine/src/features/compensation-retry/contracts/compensation-retry.schema.go` | input, err, firstTime, err, sagaUUID, ... |
| `distributed-transaction-engine/src/features/crash-recovery/contracts/crash-recovery.schema.go` | ValidateCrashRecoveryConfig, cfg |
| `distributed-transaction-engine/src/features/crash-recovery/domain/rules/crash-recovery.rules.go` | cleanPod, podName, cleanPod, bootUUID, cleanBoot, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go` | ValidateResolveEvidenceInput, ValidateRetryInput, input, validateIdempotencyOverride, ValidateWriteOffInput, ... |
| `distributed-transaction-engine/src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | TenantID, RecordID, NewIdempotencyKey, TriageInput, TenantID, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/contracts/distributed-tracing.schema.go` | ValidateRecordSpan, cmd, ValidateResolveAsyncLink, cmd, ValidateRegisterAsyncLink, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | v, header, items, item, allowList, ... |
| `distributed-transaction-engine/src/features/distributed-tracing/tests/rules_test.go` | header, exists, t, baggage, TestParseBaggage_AllowListing |
| `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.schema.go` | input, ValidateReleaseInput, ValidateRenewInput, ValidateBarrierInput, input, ... |
| `distributed-transaction-engine/src/features/fencing-tokens/contracts/fencing-tokens.types.go` | ReleaseLeaseInput, LeaseDurationMs, ResourceID, TenantID, Epoch, ... |
| `distributed-transaction-engine/src/features/idempotency-keys/contracts/idempotency-keys.schema.go` | corrID, id, err, err, ValidateIngestInput |
| `distributed-transaction-engine/src/features/inbox-deduplication/contracts/inbox-deduplication.schema.go` | input, ValidateIngestMessageInput |
| `distributed-transaction-engine/src/features/manual-intervention/contracts/manual-intervention.schema.go` | ValidateExecuteInterventionInput |
| `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.schema.go` | body, trimmed, ValidatePreviewActionRequest, req, err, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/contracts/operational-dashboard.types.go` | PrincipalID, RequestedTenant, ActionType, ConnectStreamRequest, ScopeType, ... |
| `distributed-transaction-engine/src/features/operational-dashboard/domain/rules/operational-dashboard.rules.go` | ResolveStreamScope, req, impersonationTenant, principalTenant, principalTenant |
| `distributed-transaction-engine/src/features/operational-dashboard/tests/operational-dashboard.rules_test.go` | t, req, req, t, scope, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.schema.go` | ValidateCASMutationInput, input, ValidateClientEditInput |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go` | Parameters, ClientEditInput, ExpectedVersion, ActorID, SagaID, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go` | sagaID, err, encoded, fencingHeaders, ownerEpoch |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/service/optimistic-concurrency-control.service.go` | ctx, state, span, err, input, ... |
| `distributed-transaction-engine/src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.integration_test.go` | t, svc, tenantID, err, ctx, ... |
| `distributed-transaction-engine/src/features/parallel-execution/contracts/parallel-execution.schema.go` | b, ValidateStartParallelGroupInput, seenBranches, input |
| `distributed-transaction-engine/src/features/reconciliation-engine/contracts/reconciliation-engine.schema.go` | ValidateEvaluateReconciliationInput, currency |
| `distributed-transaction-engine/src/features/reconciliation-engine/contracts/reconciliation-engine.types.go` | ReconciliationEvaluationResult, DiscrepancyReason, IsAnomaly, SuggestedAction, CanAutoRepair, ... |
| `distributed-transaction-engine/src/features/reconciliation-engine/domain/rules/reconciliation-engine.rules.go` | input, reason, drift, internal, external, ... |
| `distributed-transaction-engine/src/features/retry-policies/contracts/retry-policies.schema.go` | err, ValidateEvaluateInput, sagaUUID, firstTime, effectiveDeadline, ... |
| `distributed-transaction-engine/src/features/saga-orchestration/contracts/saga-orchestration.schema.go` | input, ValidateExecuteSagaInput |
| `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.schema.go` | err, input, ValidateCreateScheduleInput |
| `distributed-transaction-engine/src/features/scheduled-execution/contracts/scheduled-execution.types.go` | FrozenPayload, MaxLatenessSeconds, RequiredPermission, WorkflowID, OverlapPolicy, ... |
| `distributed-transaction-engine/src/features/sequential-execution/contracts/sequential-execution.schema.go` | ValidateStartSequentialSagaInput, input, input, ValidateResumeSequentialSagaInput |
| `distributed-transaction-engine/src/features/sequential-execution/contracts/sequential-execution.types.go` | ExpectedVersion, OwnerEpoch, TenantID, ResumeSequentialSagaInput |
| `distributed-transaction-engine/src/features/sequential-execution/domain/rules/sequential-execution.rules.go` | n, seenPivot, ValidateStepOrdering, natures, seenRetriable, ... |
| `distributed-transaction-engine/src/features/sequential-execution/tests/sequential-execution.rules_test.go` | err, TestValidateStepOrdering, invalid, err, valid, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.schema.go` | reason, validateSuspensionReasonPresent, ValidateUpdateTenantStatusInput, reason, err, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/contracts/tenant-isolation.types.go` | SuspensionReason |
| `distributed-transaction-engine/src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | err, lowered, parsed, parsed, address, ... |
| `distributed-transaction-engine/src/features/tenant-isolation/tests/tenant-isolation.schema_test.go` | TestValidateUpdateTenantStatusInputReasonPairing, err, cases, input, bogus, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.schema.go` | request, validatePurpose, ValidateSearchRequestShape, ValidateSavedQueryRequestShape, err, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/contracts/transaction-query-api.types.go` | TenantID, Params, AST, TimeBucket, Aggregates, ... |
| `distributed-transaction-engine/src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | record, ValidateProjectionRecord, terminal, business, mapped |
| `distributed-transaction-engine/src/features/transaction-state-machine/contracts/transaction-state-machine.schema.go` | input, ValidateInitializeStateInput, ValidateTransitionStateInput |
| `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.schema.go` | ValidateCreateOutboxEventInput, input, partitionKey, sagaID, err, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/contracts/outbox.types.go` | AggregateSequence, ID, TenantID, AggregateType, PublicID, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | headers, incarnationID, sagaID, sagaKey, present, ... |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.performance_test.go` | err, i, b, BenchmarkValidatePartitionKey |
| `distributed-transaction-engine/src/features/transactional-outbox/tests/outbox.schema_test.go` | t, TestSchema_PartitionKeyMustEqualSagaID, cases, closure@64, tc |
| `distributed-transaction-engine/src/features/workflow-definitions/contracts/workflow-definitions.schema.go` | u, validateEndpointSecurity, err, exists, ip, ... |
| `distributed-transaction-engine/src/features/workflow-definitions/tests/workflow-definitions.rules_test.go` | t, t, TestWorkflowRules_MultiplePivotsRejected, err, cases, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/contracts/workflow-versioning.schema.go` | cmd, ValidateResolveVersion, ValidateRegisterBundle, isValidPromotionAction, cmd, ... |
| `distributed-transaction-engine/src/features/workflow-versioning/domain/rules/workflow-versioning.rules.go` | proposerID, ValidateMakerChecker, trimmedApprover, trimmedProposer, approverID |
| `distributed-transaction-engine/src/features/workflow-versioning/tests/workflow-versioning.rules_test.go` | err, err, t, err, TestRules_MakerCheckerValidation |
| `distributed-transaction-engine/src/infra/auth/middleware.go` | token, scheme, bearerToken, token, r, ... |
| `distributed-transaction-engine/src/infra/auth/trusted.go` | r, bodyTenant, name, fields, header, ... |
| `distributed-transaction-engine/src/infra/config/auth_config.go` | IsSecureEnvironment, environment, mode, Validate, ResolvedMode, ... |
| `distributed-transaction-engine/src/infra/config/database_config.go` | MigrateOnStart, environment |
| `distributed-transaction-engine/src/infra/config/messaging_config.go` | environment, CreateTopicsOnStart |
| `distributed-transaction-engine/src/infra/observability/tracing_config.go` | pair, found, raw, key, parseHeaders, ... |
| `distributed-transaction-engine/src/shared/errors/application.error.go` | message, NewValidationError |
| `event-driven-platform/src/features/audit-trail/contracts/audit-trail.schema.go` | in, in, NormalizeIngestAuditRecordInput, NormalizeVerifyShardIntegrityInput, err, ... |
| `event-driven-platform/src/features/audit-trail/contracts/audit-trail.types.go` | OccurredAt, SigningSecret, CreateCheckpointInput, ShardID, AuditorID, ... |
| `event-driven-platform/src/features/audit-trail/tests/audit_trail_unit_test.go` | err, in, t, TestNormalizeCreateCheckpointInput_Validation |
| `event-driven-platform/src/features/backpressure/contracts/backpressure.schema.go` | ValidateReportSaturationInput, ValidateReportRecoveryInput, input, ValidateGetBackpressureStateInput, input, ... |
| `event-driven-platform/src/features/backpressure/contracts/backpressure.types.go` | TenantID, ReportRecoveryInput, HandlerID, DependencyID, TenantID, ... |
| `event-driven-platform/src/features/backpressure/tests/backpressure_test.go` | TestSchemaValidation_NormalizesWhitespace, TestSchemaValidation_MissingDependencyID, TestSchemaValidation_MissingTenantID, normalized, err, ... |
| `event-driven-platform/src/features/cdc-integration/contracts/cdc.schema.go` | externalID, correlationID, NormalizeDispatchSignalInput, pubName, sourceService, ... |
| `event-driven-platform/src/features/cdc-integration/contracts/cdc.types.go` | SlotName, Mode, SourceService, SourceService, CorrelationID, ... |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter.go` | envOr, err, Host, User, key, ... |
| `event-driven-platform/src/features/cdc-integration/infrastructure/adapters/kafka_connect_rest.adapter_test.go` | cfg, f, err, t, TestPasswordFileAndDefaults |
| `event-driven-platform/src/features/cqrs/contracts/cqrs.schema.go` | in, NormalizeResolveQueryInput, in, err, NormalizeAuthoritativeReadInput, ... |
| `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go` | AggregateID, SourceService, ExternalID, ExpectedVersion, ConsistencyTokenRaw, ... |
| `event-driven-platform/src/features/cqrs/service/cqrs.service.go` | AuthoritativeRead, err, norm, in, ctx |
| `event-driven-platform/src/features/dead-letter-handling/domain/rules/dead-letter-handling.rules.go` | IsMessageDefect, errorCode, code |
| `event-driven-platform/src/features/distributed-tracing/service/distributed-tracing.service.go` | validateCoverageCommand, name, cmd, v |
| `event-driven-platform/src/features/encryption/contracts/encryption.schema.go` | NormalizeDecryptFieldInput, in, in, NormalizeBlindIndexInput, NormalizeShredSubjectInput, ... |
| `event-driven-platform/src/features/encryption/contracts/encryption.types.go` | TenantID, AggregateID, BlindIndexInput, AggregateID, SchemaVersion, ... |
| `event-driven-platform/src/features/encryption/domain/rules/encryption.rules.go` | ctx, BuildAAD, formatted |
| `event-driven-platform/src/features/encryption/service/encryption.service.go` | GenerateBlindIndex, ctx, in, span, norm, ... |
| `event-driven-platform/src/features/encryption/tests/encryption_unit_test.go` | norm, ctx2, err, t, err, ... |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.schema.go` | corrID, corrID, NormalizeEvaluateAccessInput, tID, ext, ... |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go` | TenantID, ResourceType, ExternalID, ResourceName, PrincipalID, ... |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.schema.go` | ext, src, pubID, pReason, corrID, ... |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go` | TriageFlowInput, TenantID, ExternalID, FlowName, CorrelationID, ... |
| `event-driven-platform/src/features/event-ordering-protection/contracts/event-ordering-protection.schema.go` | ValidateIngestEventSequence, m, err, in |
| `event-driven-platform/src/features/event-schema-registry/contracts/event-schema-registry.schema.go` | ValidateRegisterSchemaInput |
| `event-driven-platform/src/features/event-versioning/domain/rules/event-versioning.rules.go` | ValidateRegisterSchemaInput, err, ValidateUpcasterDefinition, in, in, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.schema.go` | NormalizeRegisterSilenceInput, in, err, now |
| `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go` | CorrelationID, SourceService, OwnerID, Reason, RegisterSilenceInput, ... |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.schema.go` | err, err, in, in, err, ... |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go` | ExternalID, TenantID, TenantID, ViewClass, InitiateRebuildInput, ... |
| `event-driven-platform/src/features/materialized-views/domain/rules/materialized-views.rules.go` | ParseConsistencyToken, seq, parts, err, token, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/contracts/tenant.schema.go` | maxThroughput, sourceService, raw, NormalizeRegisterTenantInput, correlationID, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/contracts/tenant.types.go` | VerifyEnvelopeInput, RegisterTenantInput, PeriodKey, TargetState, WrappedDEK, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/domain/rules/tenant.rules.go` | currentRegion, ValidateEnvelopeConsistency, target, EvaluateLifecycleState, allowed, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/service/multi_tenant.service.go` | rec, ctx, updateErr, sID, now, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_concurrency_interleaving_test.go` | workerID, TestTenantConcurrency_InterleavedLanesZeroBleed, err, wg, errCh, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_ingress_suspended_test.go` | err, svc, c, repo, TestVerifyIngressEnvelope_LifecycleGate, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_isolation_integration_test.go` | uniqueID, corrID, db, t, closure@144, ... |
| `event-driven-platform/src/features/multi-tenant-event-isolation/tests/tenant_rules_test.go` | closure@37, closure@24, t, closure@61, closure@11, ... |
| `event-driven-platform/src/features/partitioning-strategy/contracts/partition.schema.go` | in, out, NormalizeCalculatePartitionInput, NormalizeEvaluateSkewInput, in, ... |
| `event-driven-platform/src/features/partitioning-strategy/contracts/partition.types.go` | PartitionCount, PartitionCount, CorrelationID, MigrationID, ExpectedPhase, ... |
| `event-driven-platform/src/features/partitioning-strategy/domain/rules/partition.rules.go` | ValidateTopicTopology, top |
| `event-driven-platform/src/features/partitioning-strategy/tests/partition_rules_test.go` | TestPartitionRules_ValidateTopicTopology, closure@37, closure@24, t, closure@50, ... |
| `event-driven-platform/src/features/replay-mechanism/contracts/replay.schema.go` | input, input, ValidateCreateReplayRunInput, runID, ValidateCompleteCutoverInput, ... |
| `event-driven-platform/src/features/replay-mechanism/contracts/replay.types.go` | SourceService, TenantID, CorrelationID, RunID, SourceService, ... |
| `event-driven-platform/src/features/replay-mechanism/tests/replay_test.go` | t, err, normalized, TestSchemaValidation_RejectsMissingFields, t, ... |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.schema.go` | NormalizeRecordIncidentInput, err, in, err, in, ... |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go` | CorrelationID, PayloadFingerprint, SchemaDefinition, RecordIncidentInput, CompatibilityMode, ... |
| `event-driven-platform/src/shared/errors/application.error.go` | NewValidationError, details, message |
| `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.schema.go` | input, workload, evaluateIdentity, plan |
| `internal-developer-platform/src/features/deployment-orchestrator/internal/domain/rules/deployment-orchestrator.rules.go` | NormalizeAndValidate, req |
| `internal-developer-platform/src/features/deployment-strategies/internal/contracts/deployment-strategies.schema.go` | ValidateStartRolloutInput |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.terraform.go` | roles, hasPrimitiveRole, r, lower |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.gcp.http.adapter.go` | timeout, suBase, bearerToken, cbBase, rmBase, ... |
| `internal-developer-platform/src/features/identity-integration/internal/api/rest/v1/identity-integration.rest.handler.go` | HandleOIDCAuthorize, PKCEVerifier, w, oidcCallbackRequest, TenantID, ... |
| `internal-developer-platform/src/features/identity-integration/internal/domain/rules/identity-integration.rules.go` | repoID, GenerateCITrustTerraformHCL, proj, trust, proj, ... |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/adapters/identity-integration.http.idp.adapter.go` | mu, HTTPIdentityClientsAdapter, pub, jwksURL, jwkSet, ... |
| `internal-developer-platform/src/features/identity-integration/internal/infrastructure/ports/identity-integration.ports.go` | GitHostResolverPort, GCPWIFClientPort, JWKSClientPort, OIDCProviderPort, DirectoryClientPort |
| `internal-developer-platform/src/features/identity-integration/internal/service/identity-integration.service.go` | gitHost, SetJWKSAndGitHost, jwks |
| `internal-developer-platform/src/features/image-security/internal/contracts/image-security.types.go` | WorkloadExposure |
| `internal-developer-platform/src/features/image-security/internal/domain/rules/image-security.rules.go` | exposure, v, ClassifyVulnerabilityPriority |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.gcp.scanner.adapter.go` | timeout, bearerToken, NewGCPArtifactAnalysisAdapter, projectID, timeout, ... |
| `internal-developer-platform/src/features/image-security/internal/infrastructure/adapters/image-security.http.scanner.adapter.go` | SetBearerToken, token |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/internal/contracts/kubernetes-workload-provisioning.types.go` | strategy, hasher, canonical, ComputeWorkloadSpecHash, cmd, ... |
| `internal-developer-platform/src/features/kubernetes-workload-provisioning/tests/kubernetes_workload_provisioning_rules_test.go` | hash2, cmd2, cmd1, t, TestComputeWorkloadSpecHashDeterministic, ... |
| `internal-developer-platform/src/features/self-service-provisioning/internal/domain/rules/self-service-provisioning.rules.go` | canonical, ComputePlanHash, plan, sum |
| `internal-developer-platform/src/infra/clients/gateway/route_generator.go` | pathValue, pathValue, pathType, pathType, matchDTO, ... |
| `internal-developer-platform/src/infra/clients/gateway/types.go` | PathValue, HTTPRouteMatch, Headers, PathType |

## Connected Communities

- **infrastructure/adapters +68 dirs** (73 cross-edges)
- **dead-letter-queue/tests +68 dirs** (52 cross-edges)
- **infra/observability +86 dirs** (46 cross-edges)
- **infra/observability +177 dirs** (30 cross-edges)
- **v1/handlers +101 dirs** (30 cross-edges)
- **workflow-definitions/tests +53 dirs** (29 cross-edges)
- **v1/handlers +59 dirs** (24 cross-edges)
- **transactional-outbox/tests +40 dirs** (13 cross-edges)
- **observability/instrument +6 dirs** (13 cross-edges)
- **clients/certificates +32 dirs** (10 cross-edges)
- **domain/rules +73 dirs** (10 cross-edges)
- **eventual-consistency-monitoring/tests +55 dirs** (8 cross-edges)
- **infra/observability +45 dirs** (6 cross-edges)
- **infrastructure/adapters +37 dirs** (6 cross-edges)
- **infra/config +49 dirs** (6 cross-edges)
- **infrastructure/adapters +64 dirs** (5 cross-edges)
- **transaction-query-api/contracts +4 dirs** (5 cross-edges)
- **infrastructure/adapters +26 dirs** (4 cross-edges)
- **features/multi-tenant-event-isolation · Transition** (4 cross-edges)
- **. +41 dirs** (4 cross-edges)
- **cmd/idp +4 dirs** (4 cross-edges)
- **features/optimistic-concurrency-control · MutateWithOCC** (4 cross-edges)
- **. +3 dirs · TestTenantCryptoShredding_Integ…** (3 cross-edges)
- **. +12 dirs** (3 cross-edges)
- **clients/gateway +22 dirs** (3 cross-edges)
- **shared/middleware +10 dirs** (2 cross-edges)
- **infrastructure/adapters +10 dirs** (2 cross-edges)
- **v1/handlers +4 dirs · NewConflictError** (2 cross-edges)
- **v1/handlers +11 dirs** (2 cross-edges)
- **infra/config +14 dirs** (2 cross-edges)
- **clients/resilience +2 dirs** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **. +2 dirs · writeError** (1 cross-edges)
- **domain/rules +3 dirs · queryError** (1 cross-edges)
- **authentication-authorization/contracts +3 dirs** (1 cross-edges)
- **infra/chassis +3 dirs** (1 cross-edges)
- **infra/messaging +2 dirs** (1 cross-edges)
- **identity-integration/internal · CompleteOIDCCallbackWithToken** (1 cross-edges)
- **transactional-outbox/tests · TestSchema_ValidatePartitionKey…** (1 cross-edges)
- **infrastructure/adapters +6 dirs** (1 cross-edges)
- **. +1 dirs · parseStrictAddress** (1 cross-edges)
- **features/tenant-isolation · TestTenantStatusMachineEveryPair** (1 cross-edges)
- **infra/database +15 dirs** (1 cross-edges)
- **. +1 dirs · bodyTenantMismatch** (1 cross-edges)
- **infrastructure/adapters +28 dirs** (1 cross-edges)
- **features/multi-tenant-event-isolation · NewMultiTenantFeature** (1 cross-edges)
- **domain/rules · projectMoney** (1 cross-edges)
- **features/transaction-query-api · DerivePrincipal** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1310")
explore(operation:"context", task:"understand multi-tenant-event-isolation/tests +100 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
