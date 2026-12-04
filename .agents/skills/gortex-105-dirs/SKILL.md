---
name: gortex-105-dirs
description: "Work in the . +105 dirs area — 2408 symbols across 204 files (95% cohesion)"
---

# . +105 dirs

2408 symbols | 204 files | 95% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `event-driven-platform/scripts/lint/check-institutional-rules.py`
- `external-call::dep:fastapi.Depends`
- `external-call::dep:fastapi.FastAPI`
- `external-call::dep:fastapi.Query`
- `external-call::dep:fastapi.testclient.TestClient`
- `external-call::dep:langchain_text_splitters.MarkdownHeaderTextSplitter`
- `external-call::dep:opentelemetry.trace.Status`
- `external-call::dep:src.infra.adapters.database.DatabaseMigrationRunner`
- `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_ANALYZE_IMPACT_FAILED`
- `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_ANALYZE_LINEAGE_FAILED`
- `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_MANIFEST_NOT_FOUND`
- `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_SCAFFOLD_TREE_FAILED`
- `external-call::stdlib:configparser`
- `external-call::stdlib:fnmatch`
- `external-call::stdlib:psycopg2`
- `external-call::stdlib:pytest`
- `external-call::stdlib:requests`
- `external-call::stdlib:uvicorn`
- `knowledge-graph-platform/deploy/k8s/k8s-manager.py`
- `llm-obs-policies/policy-orchestrator/scripts/clean_nn_impls.py`
- `llm-obs-policies/policy-orchestrator/scripts/compile_tex_to_pdf.py`
- `llm-obs-policies/policy-orchestrator/scripts/seed_search_algos_25_50.py`
- `llm-obs-policies/policy-orchestrator/src/api/cli/folder_scaffold_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/cli/main.py`
- `llm-obs-policies/policy-orchestrator/src/api/cli/scaffold_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/cli/task_lifecycle_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/app.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/envelope.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/code_search_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/file_search_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_remote_inspector_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_remote_mutator_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_submodule_manager_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_verifier_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/module_resolver_cli.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/dependencies.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/code_search_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/file_search_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/folder_scaffold_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/git_branch_lifecycle_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/git_remote_mutator_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/git_verifier_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/module_resolver_handler.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/code_search_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/file_search_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/folder_scaffold_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_branch_lifecycle_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_remote_inspector_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_remote_mutator_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_submodule_manager_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_verifier_router.py`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/module_resolver_router.py`
- `llm-obs-policies/policy-orchestrator/src/domain/ports/graph_port.py`
- `llm-obs-policies/policy-orchestrator/src/domain/ports/knowledge_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/contracts/code_search_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/contracts/code_search_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/domain/machines/code_search_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/domain/rules/code_search_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/infrastructure/adapters/code_search_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/infrastructure/ports/code_search_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/service/code_search_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/tests/code_search_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/code_search/tests/code_search_rules_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/contracts/file_search_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/contracts/file_search_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/domain/machines/file_search_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/domain/rules/file_search_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/infrastructure/adapters/file_search_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/infrastructure/ports/file_search_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/service/file_search_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/tests/file_search_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/file_search/tests/file_search_rules_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/contracts/folder_scaffold_deps.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/contracts/folder_scaffold_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/contracts/folder_scaffold_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/domain/machines/folder_scaffold_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/domain/rules/folder_scaffold_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/adapters/db_constraint_error_map.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/adapters/folder_scaffold_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/ports/folder_scaffold_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/queries/folder_scaffold_graph_queries.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_analyzer_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_analyzer_service_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_service_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/tests/folder_scaffold_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/tests/folder_scaffold_rules_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/contracts/git_branch_lifecycle_deps.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/contracts/git_branch_lifecycle_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/contracts/git_branch_lifecycle_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/domain/rules/git_branch_lifecycle_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/adapters/alloydb_branch_lifecycle_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/adapters/github_branch_lifecycle_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/adapters/neo4j_branch_lifecycle_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/ports/git_branch_lifecycle_client_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/ports/git_branch_lifecycle_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/ports/git_branch_lifecycle_service_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/service/git_branch_lifecycle_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/tests/git_branch_lifecycle_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/contracts/git_remote_inspector_deps.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/contracts/git_remote_inspector_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/contracts/git_remote_inspector_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/machines/git_remote_inspector_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/rules/git_remote_inspector_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/workflows/git_remote_inspector_workflow.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/alloydb_git_remote_inspector_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/bitbucket_remote_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/composite_git_remote_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/github_remote_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/gitlab_remote_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/neo4j_git_remote_inspector_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/ports/git_remote_client_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/ports/git_remote_inspector_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/ports/git_remote_inspector_service_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/service/git_remote_inspector_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_integration_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_rules_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_service_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/contracts/git_remote_mutator_deps.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/contracts/git_remote_mutator_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/contracts/git_remote_mutator_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/domain/machines/git_remote_mutator_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/domain/rules/git_remote_mutator_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/alloydb_git_remote_mutator_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/bitbucket_remote_mutator_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/composite_git_remote_mutation_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/github_remote_mutator_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/gitlab_remote_mutator_client_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/neo4j_git_remote_mutator_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/ports/git_remote_mutation_client_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/ports/git_remote_mutator_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/ports/git_remote_mutator_service_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/service/git_remote_mutator_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/tests/git_remote_mutator_service_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/contracts/git_submodule_manager_deps.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/contracts/git_submodule_manager_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/contracts/git_submodule_manager_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/machines/git_submodule_manager_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/rules/git_submodule_manager.rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/rules/git_submodule_manager_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/workflows/git_submodule_manager.workflow.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/workflows/git_submodule_manager_workflow.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/adapters/git_submodule_manager.repository.adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/adapters/git_submodule_manager_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/ports/git_submodule_manager.repository.port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/ports/git_submodule_manager_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/ports/git_submodule_manager_service_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/tests/git_submodule_manager_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/tests/git_submodule_manager_rules_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/tests/git_submodule_manager_service_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/contracts/git_verifier_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/contracts/git_verifier_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/domain/machines/git_verifier_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/domain/rules/git_verifier_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/infrastructure/adapters/git_verifier_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/infrastructure/ports/git_verifier_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/service/git_verifier_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/tests/git_verifier_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/git_verifier/tests/git_verifier_rules_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/contracts/module_resolver_schema.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/contracts/module_resolver_types.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/domain/machines/module_resolver_machine.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/domain/rules/module_resolver_rules.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/infrastructure/adapters/module_resolver_repository_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/infrastructure/ports/module_resolver_repository_port.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/service/module_resolver_service.py`
- `llm-obs-policies/policy-orchestrator/src/features/module_resolver/tests/module_resolver_machine_test.py`
- `llm-obs-policies/policy-orchestrator/src/features/task_lifecycle/infrastructure/adapters/task_lifecycle_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/infra/adapters/database/migration_runner.py`
- `llm-obs-policies/policy-orchestrator/src/infra/adapters/graph/in_memory_graph_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/infra/adapters/graph/neo4j_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/infra/adapters/knowledge/policy_rules_loader.py`
- `llm-obs-policies/policy-orchestrator/src/infra/adapters/llm/mock_llm_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/infra/adapters/tools/in_memory_tool_registry_adapter.py`
- `llm-obs-policies/policy-orchestrator/src/infra/config/config_loader.py`
- `llm-obs-policies/policy-orchestrator/src/infra/filesystem/file_walker.py`
- `llm-obs-policies/policy-orchestrator/src/shared/errors/application_error.py`
- `llm-obs-policies/policy-orchestrator/src/shared/kernel/abstract_traced_component.py`
- `llm-obs-policies/policy-orchestrator/src/shared/kernel/result.py`
- `llm-obs-policies/policy-orchestrator/src/shared/types/envelope_types.py`
- `llm-obs-policies/policy-orchestrator/src/shared/utils/data_utils.py`
- `llm-obs-policies/policy-orchestrator/src/shared/utils/date_utils.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_schema.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/domain/rules/data_integrity_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/adapters/data_integrity_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/ports/data_integrity_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/tests/data_integrity_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/rules/embed_enrich_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/rules/evals_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/domain/rules/index_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/tests/index_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/domain/rules/observability_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/tests/observability_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/rules/output_guard_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/tests/output_guard_rules_test.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/contracts/parse_types.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/domain/rules/parse_rules.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/infrastructure/adapters/parse_adapters.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/infrastructure/ports/parse_ports.py`
- `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/tests/parse_rules_test.py`

## Key Files

| File | Symbols |
|------|---------|
| `` | strip, find, format, items, index, ... |
| `event-driven-platform/scripts/lint/check-institutional-rules.py` | file_path, check_zero_inline_comments, main |
| `external-call::dep:fastapi.Depends` | fastapi.Depends |
| `external-call::dep:fastapi.FastAPI` | fastapi.FastAPI |
| `external-call::dep:fastapi.Query` | fastapi.Query |
| `external-call::dep:fastapi.testclient.TestClient` | fastapi.testclient.TestClient |
| `external-call::dep:langchain_text_splitters.MarkdownHeaderTextSplitter` | langchain_text_splitters.MarkdownHeaderTextSplitter |
| `external-call::dep:opentelemetry.trace.Status` | opentelemetry.trace.Status |
| `external-call::dep:src.infra.adapters.database.DatabaseMigrationRunner` | src.infra.adapters.database.DatabaseMigrationRunner |
| `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_ANALYZE_IMPACT_FAILED` | src.shared.constants.scaffold_constants.CLI_ERR_ANALYZE_IMPACT_FAILED |
| `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_ANALYZE_LINEAGE_FAILED` | src.shared.constants.scaffold_constants.CLI_ERR_ANALYZE_LINEAGE_FAILED |
| `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_MANIFEST_NOT_FOUND` | src.shared.constants.scaffold_constants.CLI_ERR_MANIFEST_NOT_FOUND |
| `external-call::dep:src.shared.constants.scaffold_constants.CLI_ERR_SCAFFOLD_TREE_FAILED` | src.shared.constants.scaffold_constants.CLI_ERR_SCAFFOLD_TREE_FAILED |
| `external-call::stdlib:configparser` | configparser |
| `external-call::stdlib:fnmatch` | fnmatch |
| `external-call::stdlib:psycopg2` | psycopg2 |
| `external-call::stdlib:pytest` | pytest |
| `external-call::stdlib:requests` | requests |
| `external-call::stdlib:uvicorn` | uvicorn |
| `knowledge-graph-platform/deploy/k8s/k8s-manager.py` | inject_telemetry |
| `llm-obs-policies/policy-orchestrator/scripts/clean_nn_impls.py` | filepath, clean_file, main |
| `llm-obs-policies/policy-orchestrator/scripts/compile_tex_to_pdf.py` | stem, search_dir, compile_tex_files_bulk, find_workspace_root, verbose, ... |
| `llm-obs-policies/policy-orchestrator/scripts/seed_search_algos_25_50.py` | main |
| `llm-obs-policies/policy-orchestrator/src/api/cli/folder_scaffold_cli.py` | resolve_graph_store, feature_name, package_name, execute_scaffold_manifest, base_dir, ... |
| `llm-obs-policies/policy-orchestrator/src/api/cli/main.py` | args, handle_serve_command, args, handle_migrate_command, main |
| `llm-obs-policies/policy-orchestrator/src/api/cli/scaffold_cli.py` | handle_create_file, args, get_folder_scaffold_service, args, handle_link_file, ... |
| `llm-obs-policies/policy-orchestrator/src/api/cli/task_lifecycle_cli.py` | cwd, _get_current_repo_remote |
| `llm-obs-policies/policy-orchestrator/src/api/rest/app.py` | create_app |
| `llm-obs-policies/policy-orchestrator/src/api/rest/envelope.py` | APIResponseEnvelope |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/code_search_cli.py` | args, handle_code_search_cli, main, build_parser |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/file_search_cli.py` | render_ascii_tree, node, prefix, args, is_last, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_remote_inspector_cli.py` | args, handle_git_remote_inspector_cli, _create_service |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_remote_mutator_cli.py` | handle_git_remote_mutator_cli, args |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_submodule_manager_cli.py` | _resolve_token, cli_token, handle_git_submodule_manager_cli, args, _resolve_default_repo |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_verifier_cli.py` | handle_git_verifier_cli, build_parser, args, main |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/module_resolver_cli.py` | main, build_parser, handle_module_resolver_cli, args |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/dependencies.py` | get_graph_store, get_services, get_orchestrator_services |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/code_search_handler.py` | payload, CodeSearchRestHandler, service, req, __init__, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/file_search_handler.py` | req, _extract_trace_context, req, FileSearchRestHandler, payload, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/folder_scaffold_handler.py` | service, analyzer, FolderScaffoldRestHandler, __init__ |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/git_branch_lifecycle_handler.py` | req, service, exc, req, _extract_trace_context, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/git_remote_mutator_handler.py` | service, __init__, GitRemoteMutatorRestHandler |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/git_verifier_handler.py` | GitVerifierRestHandler, handle_verify_git, service, req, __init__, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/handlers/module_resolver_handler.py` | req, __init__, _extract_trace_context, handle_resolve_module, payload, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/code_search_router.py` | payload, scan_code_patterns, get_code_search_handler, req, handler |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/file_search_router.py` | payload, get_file_search_handler, req, scan_directory, handler |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/folder_scaffold_router.py` | get_handler, payload, req, max_depth, handler, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_branch_lifecycle_router.py` | get_git_branch_lifecycle_handler, create_branch_endpoint, req, handler, req, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_remote_inspector_router.py` | req, payload, payload, discover_remote_contracts, get_remote_diff, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_remote_mutator_router.py` | mutate_single_remote_file, mutate_batch_remote_files, get_git_remote_mutator_handler, handler, handler, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_submodule_manager_router.py` | req, handler, payload, sync_status_endpoint, payload, ... |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/git_verifier_router.py` | payload, get_git_verifier_handler, verify_git_state, req, handler |
| `llm-obs-policies/policy-orchestrator/src/api/rest/v1/routers/module_resolver_router.py` | get_module_resolver_handler, req, handler, resolve_module, payload |
| `llm-obs-policies/policy-orchestrator/src/domain/ports/graph_port.py` | node_id, upsert_node, find_neighbors, node, query, ... |
| `llm-obs-policies/policy-orchestrator/src/domain/ports/knowledge_port.py` | KnowledgeChunk, load_all_chunks, pattern, KnowledgeSourcePort, load_by_pattern |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/contracts/code_search_schema.py` | payload, CodeSearchSchema, from_api_search_code |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/contracts/code_search_types.py` | CodeSearchResult, CodeSearchMatch, CodeSearchCommand |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/domain/machines/code_search_machine.py` | current, transition_to, target |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/domain/rules/code_search_rules.py` | AhoCorasickNode, search, pattern, __init__, build_bad_character_table, ... |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/infrastructure/adapters/code_search_repository_adapter.py` | record_search, record_id, db_url, _get_connection, AlloyDBCodeSearchRepository, ... |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/infrastructure/ports/code_search_repository_port.py` | record_search, record_id, pattern_count, record_id, CodeSearchRepositoryPort, ... |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/service/code_search_service.py` | __init__, ctx, cmd, CodeSearchDomainService, search_code, ... |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/tests/code_search_machine_test.py` | test_code_search_machine_invalid_transition, test_code_search_machine_valid_flow |
| `llm-obs-policies/policy-orchestrator/src/features/code_search/tests/code_search_rules_test.py` | test_boyer_moore_horspool_search, test_aho_corasick_automaton |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/contracts/file_search_schema.py` | payload, from_api_search_files, FileSearchSchema |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/contracts/file_search_types.py` | FileSearchResult, TreeNode, FileSearchCommand, FileNodeItem |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/domain/machines/file_search_machine.py` | current, transition_to, target |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/domain/rules/file_search_rules.py` | filename, should_prune_directory, algorithm, pattern, dir_name, ... |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/infrastructure/adapters/file_search_repository_adapter.py` | total_found, duration_ms, db_url, __init__, AlloyDBFileSearchRepository, ... |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/infrastructure/ports/file_search_repository_port.py` | record_id, get_search_record, root_path, record_id, record_search, ... |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/service/file_search_service.py` | pattern, repository, ctx, current_path, depth, ... |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/tests/file_search_machine_test.py` | test_file_search_machine_valid_flow, test_file_search_machine_invalid_transition |
| `llm-obs-policies/policy-orchestrator/src/features/file_search/tests/file_search_rules_test.py` | test_matches_pattern, test_is_valid_algorithm, test_should_prune_directory |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/contracts/folder_scaffold_deps.py` | FolderScaffoldServiceDeps |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/contracts/folder_scaffold_schema.py` | payload, from_api_scaffold_tree, payload, payload, from_api_link_files, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/contracts/folder_scaffold_types.py` | ScaffoldTreeCommand, CreateFileResult, ImpactNodeDetail, ScaffoldedRelationshipRecord, CreateFileCommand, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/domain/machines/folder_scaffold_machine.py` | target, current, transition_to |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/domain/rules/folder_scaffold_rules.py` | file_path, rel_type, can_link, role, infer_feature_name, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/adapters/db_constraint_error_map.py` | exc_message, map_db_constraint_error |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/adapters/folder_scaffold_repository_adapter.py` | node_id, save_relationship, _get_connection, relationship, node, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/ports/folder_scaffold_repository_port.py` | node_id, node, save_node, find_node_by_id, FolderScaffoldRepositoryPort, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/infrastructure/queries/folder_scaffold_graph_queries.py` | max_depth, direction, build_graph_impact_analysis_query |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_analyzer_service.py` | cause, analyze_impact, repository, FolderScaffoldAnalyzerDomainService, file_path, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_analyzer_service_port.py` | get_file_lineage, analyze_impact, max_depth, file_path, target_id, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_service.py` | mapFailure, cmd, ctx, cause, ctx, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/service/folder_scaffold_service_port.py` | cmd, ctx, ctx, cmd, cmd, ... |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/tests/folder_scaffold_machine_test.py` | test_state_machine_valid_transitions, test_state_machine_invalid_transitions |
| `llm-obs-policies/policy-orchestrator/src/features/folder_scaffold/tests/folder_scaffold_rules_test.py` | test_can_link_valid, test_infer_feature_name, test_infer_layer, test_can_link_invalid |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/contracts/git_branch_lifecycle_deps.py` | GitBranchLifecycleServiceDeps |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/contracts/git_branch_lifecycle_schema.py` | from_api_delete_branch, payload, payload, GitBranchLifecycleSchema, from_api_create_branch, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/contracts/git_branch_lifecycle_types.py` | BranchAlreadyExistsError, __init__, __init__, MergeConflictError, message, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/domain/rules/git_branch_lifecycle_rules.py` | normalize_branch_name, operation, status_code, body_text, name, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/adapters/alloydb_branch_lifecycle_repository_adapter.py` | ctx, commit_sha, ctx, repo, save_lifecycle_record, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/adapters/github_branch_lifecycle_client_adapter.py` | repo, head, name, branch, is_private, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/adapters/neo4j_branch_lifecycle_repository_adapter.py` | _execute_cypher, commit_sha, delete_branch_node, create_branch_node, repo, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/ports/git_branch_lifecycle_client_port.py` | head, token, ctx, token, repo, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/ports/git_branch_lifecycle_repository_port.py` | branch, ctx, delete_branch_node, GitBranchLifecycleRepositoryPort, repo, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/infrastructure/ports/git_branch_lifecycle_service_port.py` | merge_branch, create_repository, create_branch, ctx, cmd, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/service/git_branch_lifecycle_service.py` | GitBranchLifecycleDomainService, __init__, mapFailure, cause, deps |
| `llm-obs-policies/policy-orchestrator/src/features/git_branch_lifecycle/tests/git_branch_lifecycle_test.py` | resolve_ref_sha, __init__, test_merge_branch_success, repo, token, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/contracts/git_remote_inspector_deps.py` | GitRemoteInspectorServiceDeps |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/contracts/git_remote_inspector_schema.py` | from_api_trace_call_chain, from_api_search_files, payload, payload, from_api_list_branches, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/contracts/git_remote_inspector_types.py` | details, SSLError, status_code, RemoteIntegrateContextResult, RemoteBranchItem, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/machines/git_remote_inspector_machine.py` | next_state, transition_to, current_state |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/rules/git_remote_inspector_rules.py` | categorize_contract_nodes, schema, body_text, map_network_exception, lower_path, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/domain/workflows/git_remote_inspector_workflow.py` | run, initial_state, ctx |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/alloydb_git_remote_inspector_repository_adapter.py` | ctx, AlloyDBGitRemoteInspectorRepositoryAdapter, save_inspection_record, _get_connection, db_url, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/bitbucket_remote_client_adapter.py` | ctx, fetch_branches, _get_headers, ctx, blob_sha, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/composite_git_remote_client_adapter.py` | ctx, _resolve_client, fetch_diff, fetch_blob, github_client, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/github_remote_client_adapter.py` | path, repo, token, head_ref, token, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/gitlab_remote_client_adapter.py` | fetch_diff, _parse_project_id, fetch_tree, repo, repo, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/adapters/neo4j_git_remote_inspector_repository_adapter.py` | ctx, repo_url, save_endpoint_relationship, commit_sha, record, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/ports/git_remote_client_port.py` | GitRemoteClientPort, token, fetch_branches, fetch_blob, ctx, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/ports/git_remote_inspector_repository_port.py` | ctx, repo_url, ctx, endpoint_or_entity, result_data, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/infrastructure/ports/git_remote_inspector_service_port.py` | cmd, ctx, cmd, cmd, integrate_context, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/service/git_remote_inspector_service.py` | cmd, span, ctx, cause, cmd, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_integration_test.py` | StubRemoteClient, token, repo, ctx, test_api_get_file_content, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_machine_test.py` | test_git_remote_inspector_machine_tree_flow, test_git_remote_inspector_machine_diff_flow, test_git_remote_inspector_machine_content_flow, test_git_remote_inspector_machine_invalid_transition |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_rules_test.py` | test_sanitize_file_path, test_matches_glob_pattern, test_map_http_status_error, test_filter_tree_nodes, test_categorize_contract_nodes, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_inspector/tests/git_remote_inspector_service_test.py` | token, fetch_file_content, test_service_integrate_context_cache_miss_then_hit, test_composite_client_dispatch, token, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/contracts/git_remote_mutator_deps.py` | GitRemoteMutatorServiceDeps |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/contracts/git_remote_mutator_schema.py` | from_api_delete_file, payload, from_api_mutate_file, payload, payload, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/contracts/git_remote_mutator_types.py` | canonical_code, __init__, message, RemoteBlobCreatedResult, DatabaseConstraintViolationError, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/domain/machines/git_remote_mutator_machine.py` | next_state, current_state, transition_to |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/domain/rules/git_remote_mutator_rules.py` | validate_commit_sha, sha, encoding, calculate_git_blob_sha, provider, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/alloydb_git_remote_mutator_repository_adapter.py` | ctx, AlloyDBGitRemoteMutatorRepositoryAdapter, record_id, __init__, record, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/bitbucket_remote_mutator_client_adapter.py` | repo, ctx, token, repo, update_ref, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/composite_git_remote_mutation_client_adapter.py` | CompositeGitRemoteMutationClientAdapter, github_client, __init__, branch, force, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/github_remote_mutator_client_adapter.py` | token, content, repo, token, create_blob, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/gitlab_remote_mutator_client_adapter.py` | create_tree, parent_shas, ctx, ctx, token, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/adapters/neo4j_git_remote_mutator_repository_adapter.py` | record_id, ctx, exc, get_mutation_record, user, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/ports/git_remote_mutation_client_port.py` | token, branch, create_commit, GitRemoteMutationClientPort, token, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/ports/git_remote_mutator_repository_port.py` | commit_message, parent_sha, GitRemoteMutatorRepositoryPort, record_id, new_commit_sha, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/infrastructure/ports/git_remote_mutator_service_port.py` | cmd, GitRemoteMutatorServicePort, ctx, cmd, mutate_file, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/service/git_remote_mutator_service.py` | deps, exc, cmd, cmd, cmd, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_remote_mutator/tests/git_remote_mutator_service_test.py` | author_email, create_blob, repo, create_tree, repo, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/contracts/git_submodule_manager_deps.py` | GitSubmoduleManagerServiceDeps |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/contracts/git_submodule_manager_schema.py` | payload, payload, payload, from_api_add_submodule, from_api_sync_status, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/contracts/git_submodule_manager_types.py` | SubmoduleNotFoundError, __init__, UpdateSubmoduleCommand, message, message, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/machines/git_submodule_manager_machine.py` | current_state, next_state, transition_to |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/rules/git_submodule_manager.rules.py` | sha, path, current_gitlink_sha, calculate_commit_drift, parse_gitmodules_content, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/rules/git_submodule_manager_rules.py` | is_valid_sha, submodule_url, submodule_path, upsert_submodule_in_gitmodules, build_gitlink_tree_nodes, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/workflows/git_submodule_manager.workflow.py` | prepare_add_nodes, gitmodules_blob_sha, submodule_updates, SubmoduleSyncWorkflowDAG, sub_url, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/domain/workflows/git_submodule_manager_workflow.py` | gitmodules_blob_sha, SubmoduleSyncWorkflowDAG, prepare_update_nodes, __init__, sub_branch, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/adapters/git_submodule_manager.repository.adapter.py` | neo4j_http_url, get_submodule_record, AlloyDBGitSubmoduleManagerRepositoryAdapter, ctx, submodule_url, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/adapters/git_submodule_manager_repository_adapter.py` | get_submodule_record, submodule_path, __init__, neo4j_user, neo4j_http_url, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/ports/git_submodule_manager.repository.port.py` | gitlink_sha, ctx, record, submodule_path, ctx, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/ports/git_submodule_manager_repository_port.py` | parent_repo, ctx, sync_submodule_graph, record, save_submodule_record, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/infrastructure/ports/git_submodule_manager_service_port.py` | cmd, ctx, get_sync_status, GitSubmoduleManagerServicePort, ctx, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py` | cmd, exc, add_submodule, ctx, pull_submodules, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/tests/git_submodule_manager_machine_test.py` | TestGitSubmoduleMachine, test_invalid_transition_fails, test_valid_transition_flow |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/tests/git_submodule_manager_rules_test.py` | test_parse_and_serialize_gitmodules, test_build_gitlink_tree_nodes, test_sanitize_submodule_path, TestGitSubmoduleRules, test_sha_and_drift_calculation |
| `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/tests/git_submodule_manager_service_test.py` | ctx, repo, fetch_tree, ctx, token, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/contracts/git_verifier_schema.py` | payload, GitVerifierSchema, from_api_verify_git |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/contracts/git_verifier_types.py` | VerifyGitCommand, SubmoduleStatus, RemoteTrackingStatus, GitVerificationResult, WorkingTreeStatus |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/domain/machines/git_verifier_machine.py` | current, target, transition_to |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/domain/rules/git_verifier_rules.py` | resolve_submodule_commit, resolve_git_directory, inspect_remote_tracking, git_dir, sub_path, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/infrastructure/adapters/git_verifier_repository_adapter.py` | db_url, AlloyDBGitVerifierRepository, record_verification, get_verification_record, record_id, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/infrastructure/ports/git_verifier_repository_port.py` | duration_ms, submodules_count, is_clean, record_verification, GitVerifierRepositoryPort, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/service/git_verifier_service.py` | GitVerifierDomainService, ctx, verify_git, repository, __init__, ... |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/tests/git_verifier_machine_test.py` | test_git_verifier_machine_valid_flow, test_git_verifier_machine_invalid_transition |
| `llm-obs-policies/policy-orchestrator/src/features/git_verifier/tests/git_verifier_rules_test.py` | test_parse_gitmodules, test_read_git_head |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/contracts/module_resolver_schema.py` | payload, from_api_resolve_module, ModuleResolverSchema |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/contracts/module_resolver_types.py` | ResolveModuleCommand, ModuleResolutionResult |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/domain/machines/module_resolver_machine.py` | transition_to, current, target |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/domain/rules/module_resolver_rules.py` | extract_ast_imports, file_path |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/infrastructure/adapters/module_resolver_repository_adapter.py` | is_valid, AlloyDBModuleResolverRepository, record_resolution, get_resolution_record, db_url, ... |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/infrastructure/ports/module_resolver_repository_port.py` | get_resolution_record, ModuleResolverRepositoryPort, is_valid, record_id, duration_ms, ... |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/service/module_resolver_service.py` | repository, ModuleResolverDomainService, cmd, resolve_module, __init__, ... |
| `llm-obs-policies/policy-orchestrator/src/features/module_resolver/tests/module_resolver_machine_test.py` | test_module_resolver_machine_valid_flow, test_module_resolver_machine_invalid_transition |
| `llm-obs-policies/policy-orchestrator/src/features/task_lifecycle/infrastructure/adapters/task_lifecycle_adapter.py` | pr_number, repo, title, body, base, ... |
| `llm-obs-policies/policy-orchestrator/src/infra/adapters/database/migration_runner.py` | conn, rollback_graph_migrations, graph_port, __init__, run_migrations, ... |
| `llm-obs-policies/policy-orchestrator/src/infra/adapters/graph/in_memory_graph_adapter.py` | query_cypher, count_relationships, find_shortest_path, end_id, query, ... |
| `llm-obs-policies/policy-orchestrator/src/infra/adapters/graph/neo4j_adapter.py` | upsert_relationship, clear, node_id, find_neighbors, node_id, ... |
| `llm-obs-policies/policy-orchestrator/src/infra/adapters/knowledge/policy_rules_loader.py` | _infer_category, pattern, rel_path, _chunk_markdown_file, __init__, ... |
| `llm-obs-policies/policy-orchestrator/src/infra/adapters/llm/mock_llm_adapter.py` | get_embeddings, texts |
| `llm-obs-policies/policy-orchestrator/src/infra/adapters/tools/in_memory_tool_registry_adapter.py` | category, list_tools |
| `llm-obs-policies/policy-orchestrator/src/infra/config/config_loader.py` | load_theme, filename, is_feature_flag_enabled, _read_json_file, flag_name, ... |
| `llm-obs-policies/policy-orchestrator/src/infra/filesystem/file_walker.py` | root_dir, ignored_dirs, allowed_extensions, stream_repository_files |
| `llm-obs-policies/policy-orchestrator/src/shared/errors/application_error.py` | ValidationError, __init__, message, details |
| `llm-obs-policies/policy-orchestrator/src/shared/kernel/abstract_traced_component.py` | mapFailure, cause, AbstractTracedComponent |
| `llm-obs-policies/policy-orchestrator/src/shared/kernel/result.py` | ok, unwrap, value, Result, is_ok, ... |
| `llm-obs-policies/policy-orchestrator/src/shared/types/envelope_types.py` | TraceContext |
| `llm-obs-policies/policy-orchestrator/src/shared/utils/data_utils.py` | snake_str, data, to_camel_case, sanitize_json_dict |
| `llm-obs-policies/policy-orchestrator/src/shared/utils/date_utils.py` | duration_str, format_iso_timestamp, dt, parse_duration_seconds |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_schema.py` | raw, normalize_and_parse_entity |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/contracts/data_integrity_types.py` | IntegrityViolationDTO, EntityPayloadDTO, GateLevel |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/domain/rules/data_integrity_rules.py` | entity, evaluate_domain_invariants |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/adapters/data_integrity_adapters.py` | verify_storage_constraints, verify_storage_constraints, entity, entity |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/infrastructure/ports/data_integrity_ports.py` | entity, verify_storage_constraints |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/data_integrity/tests/data_integrity_rules_test.py` | test_ingress_normalization_and_rejection, test_ingress_successful_normalization, test_domain_invariants_evaluation |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/embed_enrich/domain/rules/embed_enrich_rules.py` | text, build_lexical_sparse_representation |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/evals/domain/rules/evals_rules.py` | answer, context_text, compute_faithfulness_overlap |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/domain/rules/index_rules.py` | version, is_dimension_compliant, expected_dim, format_collection_name, vector_dim, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/index/tests/index_rules_test.py` | test_index_rules |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/domain/rules/observability_rules.py` | validate_trace_id_format, sanitize_sensitive_attributes, trace_id, attributes |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/observability/tests/observability_rules_test.py` | test_observability_rules |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/domain/rules/output_guard_rules.py` | cited_chunk_ids, validate_citations, allowed_chunk_ids |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/output_guard/tests/output_guard_rules_test.py` | test_citation_validation_rules |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/contracts/parse_types.py` | ParsedBlockDTO |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/domain/rules/parse_rules.py` | node_type, blocks, has_valid_structural_headings, document_id, raw_content, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/infrastructure/adapters/parse_adapters.py` | request, parse_document, _parse_markdown_ast, request |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/infrastructure/ports/parse_ports.py` | persist_parsed_artifact, blocks, correlation_id, tenant_id, document_id, ... |
| `llm-obs-policies/rag-pipeline/rag-pipeline/src/features/parse/tests/parse_rules_test.py` | test_parse_rules |

## Entry Points

- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py::GitSubmoduleManagerDomainService.push_multi_repo`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py::GitSubmoduleManagerDomainService.add_submodule`
- `llm-obs-policies/policy-orchestrator/src/api/rest/v1/cli/git_remote_inspector_cli.py::handle_git_remote_inspector_cli`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py::GitSubmoduleManagerDomainService.pull_submodules`
- `llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py::GitSubmoduleManagerDomainService.update_submodule`

## Connected Communities

- **policy-orchestrator/src · build_success_envelope** (18 cross-edges)
- **. +115 dirs** (11 cross-edges)
- **policy-orchestrator/src · build_error_envelope** (10 cross-edges)
- **policy-orchestrator/src · _map_error_to_envelope · git_submodule_manager_handler** (6 cross-edges)
- **infrastructure/adapters +9 dirs** (5 cross-edges)
- **features/git_branch_lifecycle** (5 cross-edges)
- **. +4 dirs · VectorQueryResult** (4 cross-edges)
- **policy-orchestrator/src · _map_error_to_envelope · git_remote_mutator_handler** (3 cross-edges)
- **. +1 dirs · calculate_sha256** (2 cross-edges)
- **policy-orchestrator/src · AgentManifest** (1 cross-edges)
- **policy-orchestrator/src · DynamicToolRecord** (1 cross-edges)
- **src/api** (1 cross-edges)
- **. +4 dirs · DocumentFormat** (1 cross-edges)
- **policy-orchestrator/src · handle_unified_task_command** (1 cross-edges)
- **. +2 dirs · resolve_module_cascade** (1 cross-edges)
- **domain/ports +4 dirs** (1 cross-edges)
- **. +1 dirs · load_config** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-1216")
explore(operation:"context", task:"understand . +105 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"llm-obs-policies/policy-orchestrator/src/features/git_submodule_manager/service/git_submodule_manager_service.py::GitSubmoduleManagerDomainService.push_multi_repo"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
