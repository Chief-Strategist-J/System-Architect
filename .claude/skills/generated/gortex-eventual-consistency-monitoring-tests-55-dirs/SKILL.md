---
name: gortex-eventual-consistency-monitoring-tests-55-dirs
description: "Work in the eventual-consistency-monitoring/tests +55 dirs area — 1970 symbols across 75 files (81% cohesion)"
---

# eventual-consistency-monitoring/tests +55 dirs

1970 symbols | 75 files | 81% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go`
- `distributed-transaction-engine/src/features/tenant-isolation/index.go`
- `event-driven-platform/src/features/audit-trail/contracts/audit-trail.types.go`
- `event-driven-platform/src/features/audit-trail/domain/machines/audit-trail.machine.go`
- `event-driven-platform/src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `event-driven-platform/src/features/audit-trail/service/audit-trail.service.go`
- `event-driven-platform/src/features/audit-trail/tests/audit_trail_integration_test.go`
- `event-driven-platform/src/features/audit-trail/tests/audit_trail_unit_test.go`
- `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go`
- `event-driven-platform/src/features/cqrs/domain/machines/cqrs.machine.go`
- `event-driven-platform/src/features/cqrs/domain/rules/cqrs.rules.go`
- `event-driven-platform/src/features/cqrs/service/cqrs.service.go`
- `event-driven-platform/src/features/cqrs/tests/cqrs_integration_test.go`
- `event-driven-platform/src/features/cqrs/tests/cqrs_unit_test.go`
- `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_integration_test.go`
- `event-driven-platform/src/features/encryption/contracts/encryption.types.go`
- `event-driven-platform/src/features/encryption/domain/machines/encryption.machine.go`
- `event-driven-platform/src/features/encryption/domain/rules/encryption.rules.go`
- `event-driven-platform/src/features/encryption/tests/encryption_integration_test.go`
- `event-driven-platform/src/features/encryption/tests/encryption_unit_test.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.schema.go`
- `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go`
- `event-driven-platform/src/features/event-authorization/domain/machines/event-authorization.machine.go`
- `event-driven-platform/src/features/event-authorization/domain/rules/event-authorization.rules.go`
- `event-driven-platform/src/features/event-authorization/tests/event_authorization_integration_test.go`
- `event-driven-platform/src/features/event-authorization/tests/event_authorization_unit_test.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.schema.go`
- `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go`
- `event-driven-platform/src/features/event-operations-dashboard/domain/machines/event-operations-dashboard.machine.go`
- `event-driven-platform/src/features/event-operations-dashboard/tests/event_operations_dashboard_integration_test.go`
- `event-driven-platform/src/features/event-operations-dashboard/tests/event_operations_dashboard_unit_test.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/domain/rules/eventual-consistency-monitoring.rules.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/index.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/infrastructure/adapters/eventual-consistency-monitoring.postgres.repository.adapter.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/service/eventual-consistency-monitoring.service.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_service_test.go`
- `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_unit_test.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.schema.go`
- `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go`
- `event-driven-platform/src/features/materialized-views/domain/machines/materialized-views.machine.go`
- `event-driven-platform/src/features/materialized-views/domain/rules/materialized-views.rules.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_machine_test.go`
- `event-driven-platform/src/features/materialized-views/tests/materialized_views_rules_test.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.schema.go`
- `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go`
- `event-driven-platform/src/features/schema-evolution/domain/machines/schema-evolution.machine.go`
- `event-driven-platform/src/features/schema-evolution/domain/rules/schema-evolution.rules.go`
- `event-driven-platform/src/features/schema-evolution/tests/schema_evolution_unit_test.go`
- `external-call::dep:github.com/stretchr/testify/assert`
- `external-call::dep:github.com/stretchr/testify/require`
- `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.types.go`
- `internal-developer-platform/src/features/environment-management/environment-management.module.go`
- `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/machines/environment-management.machine.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.terraform.go`
- `internal-developer-platform/src/features/environment-management/internal/domain/workflows/environment-management.lifecycle.workflow.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.controlplane.http.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.registry.adapter.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/lifecycle/environment-management.reaper.lifecycle.go`
- `internal-developer-platform/src/features/environment-management/internal/infrastructure/ports/environment-management.registry.ports.go`
- `internal-developer-platform/src/features/environment-management/internal/service/environment-management.registry.service.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_management_port_conformance_test.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_management_rules_machine_test.go`
- `internal-developer-platform/src/features/environment-management/tests/environment_registry_test.go`
- `internal-developer-platform/src/features/policy-as-code/internal/contracts/policy.contracts.go`
- `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/adapters/policy.memory.repository.adapter.go`
- `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/ports/policy.repository.port.go`
- `internal-developer-platform/src/features/policy-as-code/tests/policy_repository_test.go`
- `internal-developer-platform/src/infra/clients/rollouts/rollout_test.go`
- `internal-developer-platform/src/infra/clients/rollouts/types.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Match |
| `distributed-transaction-engine/src/features/audit-trail/contracts/audit-trail.types.go` | VerificationStatus |
| `distributed-transaction-engine/src/features/tenant-isolation/index.go` | IDGeneratorPort |
| `event-driven-platform/src/features/audit-trail/contracts/audit-trail.types.go` | ComplianceClass, TargetType, TenantID, ShardID, ActorType, ... |
| `event-driven-platform/src/features/audit-trail/domain/machines/audit-trail.machine.go` | expectedSeq, next, current, ClassifyVerificationOutcome, anchoredHead, ... |
| `event-driven-platform/src/features/audit-trail/domain/rules/audit-trail.rules.go` | sub, raw, ContainsForbiddenSecrets, lower |
| `event-driven-platform/src/features/audit-trail/service/audit-trail.service.go` | ctx, EmitAuditRecord, payload, ingestIn, span, ... |
| `event-driven-platform/src/features/audit-trail/tests/audit_trail_integration_test.go` | verifyOut, shardID, svc, repo, ctx, ... |
| `event-driven-platform/src/features/audit-trail/tests/audit_trail_unit_test.go` | prev, secret, TestCheckpointSignAndVerify, err, TestNormalizeIngestAuditRecordInput, ... |
| `event-driven-platform/src/features/cqrs/contracts/cqrs.types.go` | AggregateID, Data, ConsistencyResolution, MinVersion, ConsistencyStatus, ... |
| `event-driven-platform/src/features/cqrs/domain/machines/cqrs.machine.go` | existing, current, DetermineReplayOutcome, target, CanTransitionCommand, ... |
| `event-driven-platform/src/features/cqrs/domain/rules/cqrs.rules.go` | EvaluateConsistencyResolution, mac, ComputeRequestFingerprint, loadedVersion, encoded, ... |
| `event-driven-platform/src/features/cqrs/service/cqrs.service.go` | norm, span, err, token, keyErr, ... |
| `event-driven-platform/src/features/cqrs/tests/cqrs_integration_test.go` | queryInput, keyInput, cmd1, authRes, TestCQRS_PostgresLifecycleAndIdempotency, ... |
| `event-driven-platform/src/features/cqrs/tests/cqrs_unit_test.go` | now, valid, status1, t, fp2, ... |
| `event-driven-platform/src/features/domain-event-design/tests/domain_event_design_integration_test.go` | tenantID, eventType, TestDomainEvent_PostgresLifecycle, regCmd, repo, ... |
| `event-driven-platform/src/features/encryption/contracts/encryption.types.go` | AuthorizedRole, EncryptPayloadInput, CreateKEKInput, SensitiveFields, TenantID, ... |
| `event-driven-platform/src/features/encryption/domain/machines/encryption.machine.go` | current, next, decryptErr, isEntitled, dekState, ... |
| `event-driven-platform/src/features/encryption/domain/rules/encryption.rules.go` | GenerateNonce, err, nonce |
| `event-driven-platform/src/features/encryption/tests/encryption_integration_test.go` | decMap, shredAudit, svc, db, shreddedMap, ... |
| `event-driven-platform/src/features/encryption/tests/encryption_unit_test.go` | aadTampered, key, TestGenerateNonce_Length, aadValid, tHex, ... |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.schema.go` | ValidatePolicyPublicID, publicID |
| `event-driven-platform/src/features/event-authorization/contracts/event-authorization.types.go` | SourceService, PolicyName, Operation, TenantID, Effect, ... |
| `event-driven-platform/src/features/event-authorization/domain/machines/event-authorization.machine.go` | CanTransitionPolicyState, allowed, exists |
| `event-driven-platform/src/features/event-authorization/domain/rules/event-authorization.rules.go` | policies, EvaluatePolicies, resourceName, pattern, pattern, ... |
| `event-driven-platform/src/features/event-authorization/tests/event_authorization_integration_test.go` | err, servicePrincipal, ctx, db, closure@173, ... |
| `event-driven-platform/src/features/event-authorization/tests/event_authorization_unit_test.go` | err, policies, TestEventAuthorizationRules_PolicyEvaluation, TestEventAuthorizationMachine_Transitions, dec, ... |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.schema.go` | ValidateHopPublicID, publicID |
| `event-driven-platform/src/features/event-operations-dashboard/contracts/event-operations-dashboard.types.go` | ReportHopTelemetryInput, TenantID, OldestHeldAgeSeconds, Status, CorrelationID, ... |
| `event-driven-platform/src/features/event-operations-dashboard/domain/machines/event-operations-dashboard.machine.go` | current, CanTransitionHopStatus, allowed, next, exists |
| `event-driven-platform/src/features/event-operations-dashboard/tests/event_operations_dashboard_integration_test.go` | repo, ctx, db, TestEventOpsDashboard_PhysicalCheckConstraints, svc, ... |
| `event-driven-platform/src/features/event-operations-dashboard/tests/event_operations_dashboard_unit_test.go` | TestEventOpsDashboard_StateTransitions, t, t, err, sev, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/contracts/eventual-consistency-monitoring.types.go` | AggregateType, ViewVersion, SourceVersion, ViewName, EvaluateRecordInput, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/domain/rules/eventual-consistency-monitoring.rules.go` | sloMs, in, healAttempts, EvaluateRepeatHeal, freshnessLagMs, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/index.go` | NewConsistencyService, db, NewPostgresConsistencyRepositoryAdapter, NewService, ConsistencyRepositoryPort, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/infrastructure/adapters/eventual-consistency-monitoring.postgres.repository.adapter.go` | NewPostgresConsistencyRepositoryAdapter, db |
| `event-driven-platform/src/features/eventual-consistency-monitoring/service/eventual-consistency-monitoring.service.go` | AttemptHealing, ctx, tenantID, attempts, maxAttempts, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_integration_test.go` | ctx, incidents, viewName, healed, watermarks, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_service_test.go` | healed, svc, TestAttemptHealing_UsesPersistedAttempts, t, out, ... |
| `event-driven-platform/src/features/eventual-consistency-monitoring/tests/eventual_consistency_monitoring_unit_test.go` | t, in, t, t, t, ... |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.schema.go` | in |
| `event-driven-platform/src/features/materialized-views/contracts/materialized-views.types.go` | ViewName, EventID, Decision, TenantID, AggregateID, ... |
| `event-driven-platform/src/features/materialized-views/domain/machines/materialized-views.machine.go` | exists, Transition, allowed, current, validTransitions, ... |
| `event-driven-platform/src/features/materialized-views/domain/rules/materialized-views.rules.go` | CalculateFreshnessLag, EvaluatePeriodEventApplication, now, lastHash, materializedAt, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_machine_test.go` | sm, next, err, TestViewRebuildStateMachine_InvalidTransitions, err, ... |
| `event-driven-platform/src/features/materialized-views/tests/materialized_views_rules_test.go` | input, err, err, TestFormatConsistencyToken, t, ... |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.schema.go` | NormalizeCheckConsumerReadinessInput, in |
| `event-driven-platform/src/features/schema-evolution/contracts/schema-evolution.types.go` | TotalActiveConsumers, TargetVersion, SubjectName, ConsumerReadinessOutput, IncidentClass, ... |
| `event-driven-platform/src/features/schema-evolution/domain/machines/schema-evolution.machine.go` | target, CanTransitionDualPublish, current |
| `event-driven-platform/src/features/schema-evolution/domain/rules/schema-evolution.rules.go` | existingLineage, ComputeSchemaFingerprint, definition, activeCount, c, ... |
| `event-driven-platform/src/features/schema-evolution/tests/schema_evolution_unit_test.go` | TestCanTransitionDualPublish, lineage, err, consumers, in, ... |
| `external-call::dep:github.com/stretchr/testify/assert` | github.com/stretchr/testify/assert |
| `external-call::dep:github.com/stretchr/testify/require` | github.com/stretchr/testify/require |
| `internal-developer-platform/src/features/autoscaling/internal/contracts/autoscaling.types.go` | Environment |
| `internal-developer-platform/src/features/environment-management/environment-management.module.go` | Name |
| `internal-developer-platform/src/features/environment-management/internal/contracts/environment-management.registry.types.go` | RetireEnvironmentRequest, AggregateID, UpdateEnvironmentRequest, Methods, PerimeterID, ... |
| `internal-developer-platform/src/features/environment-management/internal/domain/machines/environment-management.machine.go` | next, from, next, from, to, ... |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.rules.go` | req, GenerateOpaqueProjectID, otherEnvLiterals, targetType, src, ... |
| `internal-developer-platform/src/features/environment-management/internal/domain/rules/environment-management.terraform.go` | res, class, err, pid, owned, ... |
| `internal-developer-platform/src/features/environment-management/internal/domain/workflows/environment-management.lifecycle.workflow.go` | BuildStaticProvisionWorkflowSteps, CompensationStep, Step, mode, BuildOrderedRetireWorkflowSteps, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.controlplane.http.adapter.go` | NewControlPlaneHTTPAdapter, timeout, cfg, Timeout, OrgPolicyBaseURL, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.adapter.go` | UUIDGenerator, Now, NewID, VerifyPosture |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/adapters/environment-management.memory.registry.adapter.go` | t, a, p, ListEnvTypes, appRef, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/lifecycle/environment-management.reaper.lifecycle.go` | svc, Name, interval, interval, NewPreviewReaperLifecycle, ... |
| `internal-developer-platform/src/features/environment-management/internal/infrastructure/ports/environment-management.registry.ports.go` | IDGeneratorPort, EnvironmentRegistryRepositoryPort |
| `internal-developer-platform/src/features/environment-management/internal/service/environment-management.registry.service.go` | now, err, cutoff, err, closure@500, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_management_port_conformance_test.go` | closure@156, suffix, gotPr, err, err, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_management_rules_machine_test.go` | drift, ttl, cls, err, next, ... |
| `internal-developer-platform/src/features/environment-management/tests/environment_registry_test.go` | ctx, err, grant, retireRec, foundPlan, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/contracts/policy.contracts.go` | Version, ExpiresAt, PolicyExceptionRecord, CorrelationID, PolicyID, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/adapters/policy.memory.repository.adapter.go` | id, exc, violationID, limit, policyID, ... |
| `internal-developer-platform/src/features/policy-as-code/internal/infrastructure/ports/policy.repository.port.go` | PolicyRepositoryPort |
| `internal-developer-platform/src/features/policy-as-code/tests/policy_repository_test.go` | err, err, pInvalidSeverity, repo, foundPub, ... |
| `internal-developer-platform/src/infra/clients/rollouts/rollout_test.go` | steps, emptyVirtualSvc, err, validTestConfig, rollout, ... |
| `internal-developer-platform/src/infra/clients/rollouts/types.go` | Validate |

## Connected Communities

- **dead-letter-queue/tests +68 dirs** (54 cross-edges)
- **multi-tenant-event-isolation/tests +100 dirs** (50 cross-edges)
- **v1/handlers +101 dirs** (50 cross-edges)
- **v1/handlers +59 dirs** (48 cross-edges)
- **infra/observability +177 dirs** (40 cross-edges)
- **clients/certificates +32 dirs** (38 cross-edges)
- **infra/observability +86 dirs** (31 cross-edges)
- **infrastructure/adapters +39 dirs** (28 cross-edges)
- **infrastructure/adapters +37 dirs** (27 cross-edges)
- **domain/rules +73 dirs** (24 cross-edges)
- **infrastructure/adapters +64 dirs** (22 cross-edges)
- **workflow-definitions/tests +53 dirs** (21 cross-edges)
- **internal/contracts +14 dirs** (15 cross-edges)
- **clients/rollouts +1 dirs** (13 cross-edges)
- **infra/observability +45 dirs** (12 cross-edges)
- **infra/observability +25 dirs · go.opentelemetry.io/otel/sdk/tr…** (11 cross-edges)
- **infrastructure/adapters +11 dirs** (10 cross-edges)
- **infra/config +49 dirs** (10 cross-edges)
- **transactional-outbox/tests +40 dirs** (8 cross-edges)
- **infrastructure/adapters +26 dirs** (5 cross-edges)
- **clients/rollouts +5 dirs** (4 cross-edges)
- **features/domain-event-design · BuildCanonicalEnvelope** (4 cross-edges)
- **infra/observability +25 dirs · SetStatus** (4 cross-edges)
- **. +12 dirs** (3 cross-edges)
- **infra/config +27 dirs** (2 cross-edges)
- **features/encryption** (2 cross-edges)
- **environment-management/internal · Promotion** (2 cross-edges)
- **features/cqrs** (2 cross-edges)
- **clients/kms +13 dirs** (2 cross-edges)
- **clients/gateway +22 dirs** (2 cross-edges)
- **environment-management/internal · EphemeralPreview** (2 cross-edges)
- **event-versioning/tests +4 dirs** (2 cross-edges)
- **environment-management/internal · TerraformRenderedConfig** (2 cross-edges)
- **features/audit-trail · NewAuditTrailService** (2 cross-edges)
- **v1/handlers +5 dirs** (2 cross-edges)
- **shared/middleware +10 dirs** (2 cross-edges)
- **infrastructure/lifecycle · PreviewReaperLifecycle** (2 cross-edges)
- **rest/v1 +5 dirs** (1 cross-edges)
- **environment-management/internal · AccessRequest** (1 cross-edges)
- **clients/resilience +2 dirs** (1 cross-edges)
- **app/bridges +41 dirs** (1 cross-edges)
- **. +2 dirs · TestPrometheusAdapter_FailureIn…** (1 cross-edges)
- **rest/v1 +20 dirs** (1 cross-edges)
- **infra/observability +1 dirs · TestTrace_RejectedRequestExplai…** (1 cross-edges)
- **rest/v1 +4 dirs** (1 cross-edges)
- **v1/handlers +2 dirs · RegisterEventAuthorizationRoutes** (1 cross-edges)
- **environment-management/internal · call** (1 cross-edges)
- **v1/handlers +2 dirs · writeError · eventual-consistency-monitoring.handler** (1 cross-edges)
- **infra/config +14 dirs** (1 cross-edges)
- **features/eventual-consistency-monitoring · EvaluateIncidentLifecycle** (1 cross-edges)
- **domain/rules +51 dirs** (1 cross-edges)
- **environment-management/internal · ClassifyTerraformDrift** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-782")
explore(operation:"context", task:"understand eventual-consistency-monitoring/tests +55 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
