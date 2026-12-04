---
name: gortex-115-dirs
description: "Work in the . +115 dirs area — 854 symbols across 155 files (93% cohesion)"
---

# . +115 dirs

854 symbols | 155 files | 93% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:aiokafka.AIOKafkaConsumer`
- `external-call::dep:aiokafka.AIOKafkaProducer`
- `external-call::dep:httpx.ASGITransport`
- `external-call::dep:httpx.AsyncClient`
- `external-call::dep:qdrant_client.QdrantClient`
- `external-call::dep:qdrant_client.http.models`
- `external-call::stdlib:httpx`
- `internal-developer-platform/typescript-modules/src/shared/client-kernel/index.ts`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/workflows/git_remote_inspector_workflow.py`
- `llm-obs-policies/policy-orchestrator/src/shared/errors/application_error.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/messaging/engine/client/connection_pool.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/messaging/engine/consumers/consumer_group.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/messaging/engine/producers/event_publisher.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/api/rest/v1/routers/authz_rewrite_router.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/api/rest/v1/routers/pipeline_router.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/contracts/authz_rewrite_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/contracts/authz_rewrite_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/domain/machines/authz_rewrite_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/domain/rules/authz_rewrite_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/domain/workflows/authz_rewrite_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/infrastructure/adapters/authz_rewrite_repository_adapter.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/infrastructure/ports/authz_rewrite_repository_port.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/service/authz_rewrite_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/tests/authz_rewrite_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/tests/authz_rewrite_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/contracts/change_feed_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/contracts/change_feed_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/domain/machines/change_feed_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/domain/rules/change_feed_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/domain/workflows/change_feed_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/infrastructure/adapters/change_feed_kafka_adapter.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/infrastructure/adapters/change_feed_memory_adapter.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/infrastructure/ports/change_feed_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/service/change_feed_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/tests/change_feed_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/tests/change_feed_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/contracts/chunk_dedup_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/contracts/chunk_dedup_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/domain/machines/chunk_dedup_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/domain/workflows/chunk_dedup_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/infrastructure/adapters/chunk_dedup_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/infrastructure/ports/chunk_dedup_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/tests/chunk_dedup_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/tests/chunk_dedup_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/domain/machines/data_integrity_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/domain/workflows/data_integrity_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/adapters/data_integrity_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/ports/data_integrity_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/service/data_integrity_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/tests/data_integrity_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/tests/data_integrity_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/contracts/embed_enrich_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/contracts/embed_enrich_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/machines/embed_enrich_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/rules/embed_enrich_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/workflows/embed_enrich_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/infrastructure/adapters/embed_enrich_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/infrastructure/ports/embed_enrich_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/service/embed_enrich_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/tests/embed_enrich_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/tests/embed_enrich_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/contracts/evals_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/contracts/evals_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/machines/evals_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/rules/evals_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/workflows/evals_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/infrastructure/adapters/evals_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/infrastructure/ports/evals_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/service/evals_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/tests/evals_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/tests/evals_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/contracts/generate_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/contracts/generate_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/domain/machines/generate_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/domain/rules/generate_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/domain/workflows/generate_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/infrastructure/adapters/generate_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/infrastructure/ports/generate_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/service/generate_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/tests/generate_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/tests/generate_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/contracts/index_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/contracts/index_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/domain/machines/index_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/domain/workflows/index_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/infrastructure/adapters/index_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/infrastructure/ports/index_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/service/index_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/tests/index_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/tests/index_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/contracts/observability_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/contracts/observability_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/domain/machines/observability_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/domain/workflows/observability_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/infrastructure/adapters/observability_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/infrastructure/ports/observability_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/service/observability_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/tests/observability_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/tests/observability_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/contracts/output_guard_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/contracts/output_guard_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/machines/output_guard_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/rules/output_guard_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/workflows/output_guard_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/infrastructure/adapters/output_guard_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/infrastructure/ports/output_guard_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/service/output_guard_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/tests/output_guard_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/tests/output_guard_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/contracts/parse_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/contracts/parse_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/domain/machines/parse_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/domain/workflows/parse_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/infrastructure/adapters/parse_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/service/parse_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/tests/parse_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/contracts/rerank_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/contracts/rerank_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/domain/machines/rerank_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/domain/workflows/rerank_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/infrastructure/adapters/rerank_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/infrastructure/ports/rerank_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/service/rerank_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/tests/rerank_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/tests/rerank_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/contracts/retrieve_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/contracts/retrieve_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/domain/machines/retrieve_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/domain/workflows/retrieve_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/infrastructure/adapters/retrieve_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/infrastructure/ports/retrieve_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/service/retrieve_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/tests/retrieve_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/tests/retrieve_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/contracts/security_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/contracts/security_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/domain/machines/security_machine.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/domain/rules/security_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/domain/workflows/security_workflow.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/infrastructure/adapters/security_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/infrastructure/ports/security_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/service/security_service.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/tests/security_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/tests/security_service_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/infra/clients/graphql_client.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/infra/clients/http_client.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/orchestrator.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/shared/errors/exceptions.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/shared/types/envelope.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/tests/e2e/test_full_rag_pipeline_e2e.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/tests/e2e/test_pipeline_rest_e2e.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/tests/e2e/test_production_authz_rewrite_e2e.py`

## Key Files

| File | Symbols |
|------|---------|
| `` | intersection |
| `external-call::dep:aiokafka.AIOKafkaConsumer` | aiokafka.AIOKafkaConsumer |
| `external-call::dep:aiokafka.AIOKafkaProducer` | aiokafka.AIOKafkaProducer |
| `external-call::dep:httpx.ASGITransport` | httpx.ASGITransport |
| `external-call::dep:httpx.AsyncClient` | httpx.AsyncClient |
| `external-call::dep:qdrant_client.QdrantClient` | qdrant_client.QdrantClient |
| `external-call::dep:qdrant_client.http.models` | qdrant_client.http.models |
| `external-call::stdlib:httpx` | httpx |
| `internal-developer-platform/typescript-modules/src/shared/client-kernel/index.ts` | ApiPort |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/workflows/git_remote_inspector_workflow.py` | InspectionWorkflowStep, action, ctx, __init__, step_id, ... |
| `llm-obs-policies/policy-orchestrator/src/shared/errors/application_error.py` | __init__, message, message, ForbiddenError, status_code, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/messaging/engine/client/connection_pool.py` | BrokerConnectionPool, bootstrap_servers, get_producer, close, __init__ |
| `llm-obs-policies/rag-pipeline/rag-pipeline/messaging/engine/consumers/consumer_group.py` | ManagedConsumerGroup, bootstrap_servers, __init__, fetch_one, start, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/messaging/engine/producers/event_publisher.py` | __init__, topic, EventPublisher, key, pool, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/api/rest/v1/routers/authz_rewrite_router.py` | __init__, ServiceDependencies |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/api/rest/v1/routers/pipeline_router.py` | _init_default_orchestrator |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/contracts/authz_rewrite_schema.py` | map_input_from_api, payload |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/contracts/authz_rewrite_types.py` | PermissionScope, ConversationTurn, RewriteInputDTO, RewrittenQueryOutputDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/domain/machines/authz_rewrite_machine.py` | event, current_state, RewriteState, transition_state, RewriteEvent |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/domain/rules/authz_rewrite_rules.py` | can_skip_rewrite, input_dto |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/domain/workflows/authz_rewrite_workflow.py` | run, AuthzRewriteWorkflow, __init__, authz_port, input_dto, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/infrastructure/adapters/authz_rewrite_repository_adapter.py` | timeout_seconds, rewrite_query, model_name, __init__, default_acls, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/infrastructure/ports/authz_rewrite_repository_port.py` | QueryRewriteLlmPort, tenant_id, AuthzPermissionPort, get_permission_scope, history, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/service/authz_rewrite_service.py` | AuthzRewriteService, input_dto, __init__, execute, deps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/tests/authz_rewrite_rules_test.py` | test_can_skip_rewrite_on_empty_history, test_cannot_skip_rewrite_when_history_present |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/authz_rewrite/tests/authz_rewrite_service_test.py` | query, should_fail, __init__, test_authz_rewrite_service_rewrites_with_history, rewrite_port, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/contracts/change_feed_schema.py` | dto, map_output_to_api, payload, map_input_from_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/contracts/change_feed_types.py` | ChangeOperation, ChangeProcessingResultDTO, DocumentChangeEventDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/domain/machines/change_feed_machine.py` | transition_state, event, ChangeFeedEvent, current, ChangeFeedState |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/domain/rules/change_feed_rules.py` | requires_immediate_cache_purge, event, event, incoming_version, is_deletion_or_acl_change, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/domain/workflows/change_feed_workflow.py` | ChangeFeedWorkflow, event, repository_port, __init__, invalidation_port, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/infrastructure/adapters/change_feed_kafka_adapter.py` | dispatch_ingestion_job, _get_producer, document_id, enabled, KafkaDownstreamInvalidationAdapter, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/infrastructure/adapters/change_feed_memory_adapter.py` | event, tenant_id, document_id, tenant_id, event, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/infrastructure/ports/change_feed_ports.py` | tenant_id, record_event, tenant_id, event, dispatch_ingestion_job, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/service/change_feed_service.py` | ChangeFeedService, event, ChangeFeedServiceDeps, process_change_event, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/tests/change_feed_rules_test.py` | test_state_machine_transitions, test_version_sequence_rules, test_deletion_and_acl_rules |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/change_feed/tests/change_feed_service_test.py` | test_stale_version_event_rejection, __init__, test_kafka_producer_invalidation_adapter, test_insert_change_event_processing, MockDeps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/contracts/chunk_dedup_schema.py` | map_output_to_api, payload, dto, map_input_from_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/contracts/chunk_dedup_types.py` | ChunkDTO, ChunkingResultDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/domain/machines/chunk_dedup_machine.py` | current, transition_state, event, ChunkDedupEvent, ChunkDedupState |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/domain/workflows/chunk_dedup_workflow.py` | request, execute |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/infrastructure/adapters/chunk_dedup_adapters.py` | tenant_id, content_hash, register_content_hash, version, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/infrastructure/ports/chunk_dedup_ports.py` | register_content_hash, tenant_id, FingerprintStoragePort, tenant_id, content_hash, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/tests/chunk_dedup_rules_test.py` | test_chunk_dedup_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/chunk_dedup/tests/chunk_dedup_service_test.py` | MockChunkDedupDeps, __init__ |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_schema.py` | payload, map_input_from_api, map_output_to_api, dto |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_types.py` | IntegrityValidationRequestDTO, IntegrityValidationResultDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/domain/machines/data_integrity_machine.py` | IntegrityEvent, event, IntegrityState, current, transition_state |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/domain/workflows/data_integrity_workflow.py` | DataIntegrityWorkflow, __init__, request, repo_port, execute |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/adapters/data_integrity_adapters.py` | MemoryDataIntegrityRepositoryAdapter, existing_external_keys, execute_violation_count_check, connection_url, PostgresDataIntegrityRepositoryAdapter, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/ports/data_integrity_ports.py` | DataIntegrityRepositoryPort, rule_name, execute_violation_count_check |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/service/data_integrity_service.py` | DataIntegrityService, __init__, DataIntegrityServiceDeps, validate_and_enforce, deps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/tests/data_integrity_rules_test.py` | test_integrity_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/tests/data_integrity_service_test.py` | test_data_integrity_service_storage_duplicate_rejection, test_data_integrity_service_full_pass |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/contracts/embed_enrich_schema.py` | dto, payload, map_output_to_api, map_input_from_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/contracts/embed_enrich_types.py` | EmbeddingResultDTO, EnrichedChunkVectorDTO, EmbeddingRequestDTO, SparseVectorDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/machines/embed_enrich_machine.py` | EmbedEnrichEvent, EmbedEnrichState, current, transition_state, event |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/rules/embed_enrich_rules.py` | normalize_dense_vector, vector |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/workflows/embed_enrich_workflow.py` | sparse_port, request, execute, __init__, EmbedEnrichWorkflow, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/infrastructure/adapters/embed_enrich_adapters.py` | dimension, texts, generate_dense_embeddings, BgeM3EmbeddingAdapter, texts, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/infrastructure/ports/embed_enrich_ports.py` | texts, generate_dense_embeddings, SparseEncodingPort, texts, VectorEmbeddingModelPort, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/service/embed_enrich_service.py` | EmbedEnrichService, request, generate_embeddings, deps, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/tests/embed_enrich_rules_test.py` | test_embed_enrich_state_transitions, test_embed_enrich_rules |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/tests/embed_enrich_service_test.py` | __init__, MockEmbedDeps, test_embed_enrich_hybrid_vectors_and_acl_metadata |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/contracts/evals_schema.py` | map_output_to_api, payload, map_retrieval_eval_from_api, dto |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/contracts/evals_types.py` | RetrievalEvalInputDTO, AnswerEvalInputDTO, EvaluationReportDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/machines/evals_machine.py` | EvalState, EvalEvent, transition_state, event, current |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/rules/evals_rules.py` | golden_ids, compute_mrr, golden_ids, retrieved_ids, compute_recall_at_k, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/workflows/evals_workflow.py` | execute, EvalsWorkflow, retrieval_input, answer_input, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/infrastructure/adapters/evals_adapters.py` | record_eval_report, MemoryEvalMetricStorageAdapter, __init__, report |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/infrastructure/ports/evals_ports.py` | record_eval_report, EvalMetricStoragePort, report |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/service/evals_service.py` | deps, evaluate_turn, __init__, EvalsServiceDeps, answer_input, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/tests/evals_rules_test.py` | test_evals_calculation_rules, test_evals_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/tests/evals_service_test.py` | test_evals_turn_evaluation, __init__, MockEvalsDeps |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/contracts/generate_schema.py` | map_input_from_api, map_output_to_api, payload, dto |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/contracts/generate_types.py` | GenerationRequestDTO, GenerationResponseDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/domain/machines/generate_machine.py` | GenerateState, GenerateEvent, event, current, transition_state |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/domain/rules/generate_rules.py` | is_abstain_response, extract_cited_chunk_ids, answer_text, build_generation_prompt, context_chunks, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/domain/workflows/generate_workflow.py` | GenerateWorkflow, execute, __init__, llm_port, request |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/infrastructure/adapters/generate_adapters.py` | max_tokens, temperature, prompt, VllmQwenGeneratorAdapter, generate_completion |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/infrastructure/ports/generate_ports.py` | generate_completion, prompt, temperature, max_tokens, LlmInferencePort |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/service/generate_service.py` | GenerateServiceDeps, request, __init__, generate_answer, deps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/tests/generate_rules_test.py` | test_generate_rules, test_generate_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/generate/tests/generate_service_test.py` | MockGenerateDeps, __init__, test_generation_abstain_when_context_empty, test_generation_with_citations |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/contracts/index_schema.py` | payload, map_output_to_api, dto, map_input_from_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/contracts/index_types.py` | CollectionStatus, IndexUpsertResultDTO, IndexCollectionMetaDTO, IndexUpsertRequestDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/domain/machines/index_machine.py` | transition_state, IndexLifecycleState, event, current, IndexLifecycleEvent |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/domain/workflows/index_workflow.py` | execute, request, IndexWorkflow, registry_port, qdrant_port, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/infrastructure/adapters/index_adapters.py` | update_collection_meta, meta, collection_name, __init__, ensure_collection_exists, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/infrastructure/ports/index_ports.py` | dimension, QdrantCollectionPort, update_collection_meta, meta, collection_name, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/service/index_service.py` | IndexService, request, deps, __init__, IndexServiceDeps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/tests/index_rules_test.py` | test_index_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/tests/index_service_test.py` | test_index_upsert_and_collection_versioning, __init__, MockIndexDeps |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/contracts/observability_schema.py` | map_input_from_api, payload, dto, map_output_to_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/contracts/observability_types.py` | PipelineStageMetricsDTO, RequestTelemetryEnvelopeDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/domain/machines/observability_machine.py` | event, current, transition_state, ObservabilityState, ObservabilityEvent |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/domain/workflows/observability_workflow.py` | __init__, envelope, execute, collector_port, ObservabilityWorkflow |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/infrastructure/adapters/observability_adapters.py` | __init__, export_telemetry_envelope, export_telemetry_envelope, envelope, public_key, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/infrastructure/ports/observability_ports.py` | envelope, TelemetrySpanCollectorPort, export_telemetry_envelope |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/service/observability_service.py` | envelope, ObservabilityService, deps, record_pipeline_telemetry, ObservabilityServiceDeps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/tests/observability_rules_test.py` | test_observability_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/tests/observability_service_test.py` | test_observability_pipeline_telemetry_export, MockObservabilityDeps, __init__ |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/contracts/output_guard_schema.py` | payload, dto, map_input_from_api, map_output_to_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/contracts/output_guard_types.py` | GuardInspectionResultDTO, GuardrailAction, GuardInspectionRequestDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/machines/output_guard_machine.py` | OutputGuardState, current, event, OutputGuardEvent, transition_state |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/rules/output_guard_rules.py` | strip_markdown_images_and_links, text |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/workflows/output_guard_workflow.py` | request, execute, audit_port, __init__, OutputGuardWorkflow |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/infrastructure/adapters/output_guard_adapters.py` | tenant_id, hallucinated_citations, MemoryGuardAuditAdapter, __init__, removed_links_count, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/infrastructure/ports/output_guard_ports.py` | tenant_id, correlation_id, record_guard_event, action, removed_links_count, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/service/output_guard_service.py` | OutputGuardService, request, __init__, OutputGuardServiceDeps, deps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/tests/output_guard_rules_test.py` | test_markdown_sanitization_rules, test_output_guard_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/tests/output_guard_service_test.py` | MockOutputGuardDeps, test_output_guard_strips_links_and_flags_hallucinated_citations, __init__ |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/contracts/parse_schema.py` | payload, dto, map_input_from_api, map_output_to_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/contracts/parse_types.py` | ParsedDocumentDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/domain/machines/parse_machine.py` | current, ParseEvent, ParseState, event, transition_state |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/domain/workflows/parse_workflow.py` | ParseWorkflow, execute, storage_port, parser_port, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/infrastructure/adapters/parse_adapters.py` | persist_parsed_artifact, blocks, document_id, correlation_id, tenant_id |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/service/parse_service.py` | ParseServiceDeps, __init__, deps |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/tests/parse_rules_test.py` | test_parse_state_transitions |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/contracts/rerank_schema.py` | payload, dto, map_output_to_api, map_input_from_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/contracts/rerank_types.py` | RerankedChunkDTO, RerankRequestDTO, RerankResultDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/domain/machines/rerank_machine.py` | RerankState, RerankEvent, transition_state, event, current |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/domain/workflows/rerank_workflow.py` | execute, RerankWorkflow, model_port, request, __init__ |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/infrastructure/adapters/rerank_adapters.py` | compute_similarity_scores, query, BgeRerankerAdapter, texts |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/infrastructure/ports/rerank_ports.py` | texts, compute_similarity_scores, CrossEncoderModelPort, query |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/service/rerank_service.py` | RerankServiceDeps, __init__, request, deps, rerank_candidates, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/tests/rerank_rules_test.py` | test_rerank_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/rerank/tests/rerank_service_test.py` | __init__, test_cross_encoder_rerank_and_top_k_selection, MockRerankDeps |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/contracts/retrieve_schema.py` | payload, dto, map_output_to_api, map_input_from_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/contracts/retrieve_types.py` | RetrieveRequestDTO, RetrieveResultDTO, ScoredChunkDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/domain/machines/retrieve_machine.py` | event, RetrieveEvent, RetrieveState, current, transition_state |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/domain/workflows/retrieve_workflow.py` | request, __init__, search_port, RetrieveWorkflow, execute |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/infrastructure/adapters/retrieve_adapters.py` | tenant_id, host, tenant_id, p, seeded_points, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/infrastructure/ports/retrieve_ports.py` | search_sparse, permission_scope, permission_scope, indices, tenant_id, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/service/retrieve_service.py` | RetrieveServiceDeps, request, deps, __init__, RetrieveService, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/tests/retrieve_rules_test.py` | test_retrieve_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/retrieve/tests/retrieve_service_test.py` | test_hybrid_retrieve_with_acl_filtering_and_rrf, seeded_points, __init__, MockRetrieveDeps |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/contracts/security_schema.py` | dto, map_input_from_api, payload, map_output_to_api |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/contracts/security_types.py` | SecurityInspectionRequestDTO, DetectedThreatDTO, SecurityInspectionResultDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/domain/machines/security_machine.py` | current, transition_state, SecurityState, event, SecurityEvent |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/domain/rules/security_rules.py` | text, neutralize_injections, detect_prompt_injections, text, threats |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/domain/workflows/security_workflow.py` | __init__, threat_port, SecurityWorkflow, request, execute |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/infrastructure/adapters/security_adapters.py` | correlation_id, tenant_id, __init__, MemoryThreatDetectionAdapter, log_detected_threats, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/infrastructure/ports/security_ports.py` | log_detected_threats, threats, ThreatDetectionPort, correlation_id, tenant_id |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/service/security_service.py` | SecurityService, __init__, SecurityServiceDeps, request, deps, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/tests/security_rules_test.py` | test_security_injection_detection_and_neutralization, test_security_state_machine |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/security/tests/security_service_test.py` | test_security_sanitization_workflow, MockSecurityDeps, __init__ |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/infra/clients/graphql_client.py` | default_headers, query, __init__, ReusableGraphqlClient, variables, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/infra/clients/http_client.py` | endpoint, endpoint, headers, ReusableHttpClient, params, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/orchestrator.py` | request_id, user_id, query, EndToEndPipelineOrchestrator, conversation_history, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/shared/errors/exceptions.py` | ForbiddenError, ConflictError, __init__, __init__, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/shared/types/envelope.py` | __init__, value, Err, error, __init__, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/tests/e2e/test_full_rag_pipeline_e2e.py` | test_full_rag_pipeline_execution |
| `llm-obs-policies/rag-pipeline/rag-pipeline/tests/e2e/test_pipeline_rest_e2e.py` | test_pipeline_query_endpoint_extra_field_rejected, test_pipeline_query_endpoint_success |
| `llm-obs-policies/rag-pipeline/rag-pipeline/tests/e2e/test_production_authz_rewrite_e2e.py` | test_production_e2e_first_turn_query, test_production_e2e_multi_turn_follow_up_query, test_production_e2e_closed_schema_rejection_on_undeclared_fields |

## Connected Communities

- **. +105 dirs** (103 cross-edges)
- **v1/handlers +8 dirs** (4 cross-edges)
- **features/chunk_dedup · test_deterministic_chunk_id_and…** (3 cross-edges)
- **domain/ports +4 dirs** (1 cross-edges)
- **infrastructure/adapters +9 dirs** (1 cross-edges)
- **features/parse · parse** (1 cross-edges)
- **features/retrieve** (1 cross-edges)
- **features/rerank** (1 cross-edges)
- **features/chunk_dedup · test_near_duplicate_version_pre…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1249")
explore(operation:"context", task:"understand . +115 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
