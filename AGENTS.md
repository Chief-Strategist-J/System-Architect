# Workspace Agent Mandates: Protected `main`, Signing & Pre-Push Verification

All agents operating in this workspace (Claude, Gemini, Codex, Copilot) MUST enforce GitHub branch-protection rules before committing or pushing in any protected repository (including `internal-developer-platform` `protect-main` and any repo with rulesets on `main`):

1. **Protected `main` Branch (Zero Bypass):** Never create, directly update, delete, or force-push `main`. Pull latest `main` first, cut a feature/fix branch (`feat/...`, `fix/...`, `docs/...`), and merge only via Pull Request.
2. **Signed Commits Mandatory (`required_signatures`):** Configure `git config commit.gpgsign true` with a verified SSH signing key or GPG key registered on GitHub before committing. Reject unsigned commits locally.
3. **Pre-Commit & Pre-Push Hooks Required:** Install submodule hooks (e.g. `cd internal-developer-platform && bash scripts/git-hooks/install.sh`) and run secret hygiene + repo verification (`go mod verify`, `bash scripts/check/check-all-contracts.sh`, `go vet ./...`, `go test -race -timeout 300s ./...`, and `kubectl kustomize` / `typescript-modules` tests when modified) **before** every push.
4. **PR Merge Gates:** Never self-merge or bypass checks on protected `main`. Wait for **CodeQL** (`high_or_higher` security / `errors` alerts), **Code Quality** (`errors` severity), CI workflows, review thread resolution, and required approvals (including extra approval for unattributed AI/Copilot PRs).

<!-- gortex:communities:start -->
## Community Skills

| Area | Description | Explore |
|------|-------------|---------|
| V1 Handlers 101 Dirs | 4749 symbols | `analyze(operation:"communities", id:"community-783")` |
| Infra Observability 177 Dirs | 3099 symbols | `analyze(operation:"communities", id:"community-372")` |
| 105 Dirs | 2408 symbols | `analyze(operation:"communities", id:"community-1216")` |
| Eventual Consistency Monitoring Tests 55 Dirs | 1970 symbols | `analyze(operation:"communities", id:"community-782")` |
| Dead Letter Queue Tests 68 Dirs | 1779 symbols | `analyze(operation:"communities", id:"community-781")` |
| V1 Handlers 59 Dirs | 1720 symbols | `analyze(operation:"communities", id:"community-1120")` |
| Infrastructure Adapters 64 Dirs | 1688 symbols | `analyze(operation:"communities", id:"community-1000")` |
| Workflow Definitions Tests 53 Dirs | 1675 symbols | `analyze(operation:"communities", id:"community-1294")` |
| Infra Observability 45 Dirs | 1601 symbols | `analyze(operation:"communities", id:"community-555")` |
| Infra Observability 86 Dirs | 1532 symbols | `analyze(operation:"communities", id:"community-721")` |
| Multi Tenant Event Isolation Tests 100 Dirs | 1467 symbols | `analyze(operation:"communities", id:"community-1310")` |
| Infrastructure Adapters 68 Dirs | 1405 symbols | `analyze(operation:"communities", id:"community-569")` |
| Infrastructure Adapters 37 Dirs | 1168 symbols | `analyze(operation:"communities", id:"community-1289")` |
| 41 Dirs | 1132 symbols | `analyze(operation:"communities", id:"community-566")` |
| Infra Config 49 Dirs | 978 symbols | `analyze(operation:"communities", id:"community-1301")` |
| 115 Dirs | 854 symbols | `analyze(operation:"communities", id:"community-1249")` |
| Transactional Outbox Tests 40 Dirs | 793 symbols | `analyze(operation:"communities", id:"community-1293")` |
| Infra Observability 25 Dirs Setstatus | 705 symbols | `analyze(operation:"communities", id:"community-726")` |
| Infrastructure Adapters 28 Dirs | 701 symbols | `analyze(operation:"communities", id:"community-1126")` |
| Infrastructure Adapters 26 Dirs | 667 symbols | `analyze(operation:"communities", id:"community-550")` |

<!-- gortex:communities:end -->

## Mandatory: no hardcoded values, no fake or in-memory adapters

- Never write hardcoded strings, numbers, URLs, ports, limits or timeouts in code. Read them from config, constants files or the contracts, and ask the owner when a value has no source.
- Never write in-memory, fake, stub or mock adapters or repositories in production code. Adapters talk to the real backing system (Postgres, NATS, Kubernetes, Docker, cloud APIs). If one already exists, delete it first. Test doubles live only in `_test.go` files.
- Contract order when rules conflict: integration, then data, then API, then domain. The harmonization contract settles any conflict between them.

## Trigger: `deploy agent`

Whenever the user says `"deploy agent"`, OR whenever you internally spawn, invoke, or delegate work to any subagent or swarm worker in any repository:
1. **Mandatory Read Gate:** Read `llm-obs-policies/rules/contracts/agent-contract/v1.0-decomposition-contract/v1.0-decomposition-contract.md` and `v1.0-part-ix-multi-agent-delegation-and-handoff.md` before invoking any subagent or swarm worker.
2. **Decompose First:** Break the task into explicit sub-problems with typed interfaces, dependency order, and verification criteria per `v1.0-part-iv-interfaces-between-sub-problems.md` and `v1.0-part-vi-solving-and-verifying-each-piece.md` before calling `invoke_subagent` or `swarm`.
3. **Attest:** State the decomposition graph and handoff contracts before spawning agents.
