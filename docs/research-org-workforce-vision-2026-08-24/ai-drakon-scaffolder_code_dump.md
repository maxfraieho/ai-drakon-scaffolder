# Код проєкту: ai-drakon-scaffolder
**Згенеровано:** 2026-08-24 07:48:59
**Директорія:** `/home/vokov/projects/ai-drakon-scaffolder`
**Формат:** Markdown
---
## Структура проєкту
```
ai-drakon-scaffolder/
├── GEMINI.md
├── CONTEXT.md
├── .mcp.json
├── tsconfig.json
├── MASTER-CONTEXT.md
├── vite.config.ts
├── update_plan.py
├── .prettierrc
├── TASKS.md
├── CLAUDE.md
├── pnpm-workspace.yaml
├── .gitnexusignore
├── project.json
├── .env.example
├── wrangler-antigravity.jsonc
├── skills-lock.json
├── turbo.json
├── .mempalace.json
├── .prettierignore
├── eslint.config.js
├── DEPLOY_CLOUDFLARE_PAGES.md
├── README.md
├── wrangler.toml
├── components.json
├── package.json
├── AGENTS.md
├── packages/
│   ├── harness-contract/
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   ├── ui/
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   ├── codegen/
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   ├── storage/
│   │   ├── vitest.config.ts
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── memory-adapter.ts
│   │   │   ├── s3-adapter.ts
│   │   │   ├── types.ts
│   │   │   ├── __tests__/
│   │   │   │   ├── storage.test.ts
│   ├── spec-kit/
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   ├── drakon-ir/
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   ├── policy-engine/
│   │   ├── vitest.config.ts
│   │   ├── README.md
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── __tests__/
│   │   │   │   ├── policy-engine.test.ts
│   ├── tenancy/
│   │   ├── vitest.config.ts
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── repositories.ts
│   │   │   ├── appwrite-teams.ts
│   │   │   ├── index.ts
│   │   │   ├── __tests__/
│   │   │   │   ├── appwrite-teams.test.ts
│   │   │   │   ├── repositories.test.ts
├── infrastructure/
│   ├── cloudflare-resources.md
│   ├── appwrite/
│   │   ├── setup.mjs
│   │   ├── schema.ts
│   ├── d1/
│   │   ├── seed-harness-specs.sql
│   │   ├── schema.sql
│   │   ├── migrations/
│   │   │   ├── 001-mcp-tool-audit.sql
├── docs/
│   ├── ARCHITECTURE-SAAS.md
│   ├── Дослідження Code-to-Diagram для DRAKON.pdf
│   ├── krytyka.md
│   ├── brownfield-migration-guide.md
│   ├── Аналіз екосистеми інструментів Mitkin.pdf
│   ├── Специфікація інженерної системи DRAKON.pdf
│   ├── Python AST to DRAKON IR Research.pdf
│   ├── INDEX.md
│   ├── Аналіз коду для AI-DRAKON платформи.pdf
│   ├── Дослідження мови візуального програмування DRAKON.pdf
│   ├── appwrite-migration-research.md
│   ├── ai-memory-sync.md
│   ├── uav-watcher/
│   │   ├── _INDEX.md
│   │   ├── threat-detection-analysis.md
│   ├── handoff/
│   │   ├── _INDEX.md
│   │   ├── 2026-08-18-sdd-adr-integration-research.md
│   │   ├── 2026-08-18-astryx-shell-foundation.md
│   │   ├── 2026-08-18-ui-ux-adaptation-research.md
│   │   ├── 2026-08-18-docs-adr-audit.md
│   │   ├── archive/
│   │   │   ├── MASTER-CONTEXT-2026-06-30.md
│   ├── kb/
│   │   ├── _INDEX.md
│   ├── screenshots/
│   │   ├── task96/
│   │   │   ├── ai-drakon-4-agents.png
│   │   │   ├── ai-drakon-5-settings.png
│   │   │   ├── ai-drakon-3-pipeline.png
│   │   │   ├── ai-drakon-1-home.png
│   │   │   ├── ai-drakon-2-diagrams.png
│   ├── ux-audit/
│   │   ├── _INDEX.md
│   ├── adr/
│   │   ├── template.md
│   │   ├── 0018-appwrite-cloudflare-responsibility-split.md
│   │   ├── 0010-langgraph-agent-orchestration.md
│   │   ├── 0006-lovable-mirror-sync-build-contract.md
│   │   ├── 0005-three-fastapi-microservices.md
│   │   ├── 0025-tenancy-boundary.md
│   │   ├── 0021-knowledge-plane-design.md
│   │   ├── 0007-tanstack-start-routetree-contract.md
│   │   ├── 0009-astryx-canonical-design-system.md
│   │   ├── 0022-harness-adapter-abstraction.md
│   │   ├── 0004-mempalace-vector-memory-sessions.md
│   │   ├── 0001-appwrite-student-plan-backend.md
│   │   ├── 0014-pilot-project-vydra-swiss-survey.md
│   │   ├── 0008-arbiter-promotion-policy.md
│   │   ├── 0003-gitnexus-code-knowledge-graph.md
│   │   ├── 0013-single-github-project-config.md
│   │   ├── 0016-product-reframing-spec-driven-meta-harness-saas.md
│   │   ├── 0012-bidirectional-drakon-ir.md
│   │   ├── 0023-model-provider-routing-strategy.md
│   │   ├── 0017-monorepo-with-workspace-tooling.md
│   │   ├── 0015-drakon-embedded-adr-documentation.md
│   │   ├── 0019-mcp-exposure-model.md
│   │   ├── 0002-cloudflare-workers-routing-auth.md
│   │   ├── 0024-audit-and-trace-model.md
│   │   ├── 0026-organizational-ai-workforce-vision.md
│   │   ├── 0020-policy-engine-design.md
│   │   ├── 0011-repository-semantic-graph.md
│   ├── research-org-workforce-vision-2026-08-24/
│   │   ├── 00-sdd-overview.md
│   │   ├── ADR-0026-organizational-ai-workforce-vision.md
│   │   ├── EXISTING-SYSTEM-LOGIC-SCHEMAS.md
│   │   ├── 0012-bidirectional-drakon-ir.md
│   │   ├── HANDOFF.md
│   │   ├── CURRENT-PLAN.md
│   │   ├── DEEP-RESEARCH-PROMPT.md
│   │   ├── sample-pipelines/
│   │   │   ├── docs-agent.drakon.json
│   │   │   ├── sonate-solidaire-agent.drakon.json
│   │   │   ├── sharon_consultant_api.drakon.json
│   │   │   ├── drakon-agent.drakon.json
│   │   │   ├── sharon_consultant_graph.drakon.json
│   │   │   ├── pipeline_b.drakon.json
│   │   │   ├── pipeline_a.drakon.json
│   │   │   ├── sharon_shelter_search.drakon.json
│   ├── agents/
│   │   ├── _INDEX.md
│   │   ├── agy/
│   │   │   ├── _INDEX.md
│   │   │   ├── 00-bootstrap/
│   │   │   │   ├── SKILL.md
│   ├── contracts/
│   │   ├── worker-route-auth-matrix-v2.md
│   │   ├── worker-route-auth-matrix.md
│   │   ├── phase0-master-contracts.md
│   ├── sonate-solidaire/
│   │   ├── SS-06-zvit-UA.md
│   ├── plans/
│   │   ├── 2026-05-29-variant-a-single-github-config.md
│   │   ├── recon-diagrams.png
│   │   ├── 2026-05-31-uav-watcher-sprint2.md
│   │   ├── 2026-05-31-uav-watcher-analysis.md
│   │   ├── recon-settings.png
│   │   ├── phase2-boundary-inventory.md
│   │   ├── _INDEX.md
│   │   ├── contacts_vaud_institutions.md
│   │   ├── 2026-05-31-sonate-solidaire-master-plan.md
│   │   ├── recon-docs.png
│   │   ├── auth01.png
│   │   ├── recon-login.png
│   │   ├── 2026-05-30-ai-drakon-issues-from-uav-analysis.md
│   │   ├── auth04.png
│   │   ├── recon-code.png
│   │   ├── 2026-06-16-semantic-knowledge-graph-TASKS.md
│   │   ├── ai-drakon-saas-architecture.md
│   │   ├── 2026-05-30-uav-watcher-ai-refactoring.md
│   │   ├── 2026-05-30-mempalace-first-methodology.md
│   │   ├── auth02.png
│   ├── sdd-book/
│   │   ├── 9001-spec-backend-baseline.md
│   │   ├── 0010-langgraph-agent-orchestration.md
│   │   ├── 0006-lovable-mirror-sync-build-contract.md
│   │   ├── 0005-three-fastapi-microservices.md
│   │   ├── 00-overview.md
│   │   ├── 0007-tanstack-start-routetree-contract.md
│   │   ├── 0009-astryx-canonical-design-system.md
│   │   ├── 0004-mempalace-vector-memory-sessions.md
│   │   ├── 0001-appwrite-student-plan-backend.md
│   │   ├── 0014-pilot-project-vydra-swiss-survey.md
│   │   ├── 9000-spec-frontend-baseline.md
│   │   ├── 0008-arbiter-promotion-policy.md
│   │   ├── 0003-gitnexus-code-knowledge-graph.md
│   │   ├── 0013-single-github-project-config.md
│   │   ├── 9002-spec-methodology-astryx.md
│   │   ├── 0012-bidirectional-drakon-ir.md
│   │   ├── 0002-cloudflare-workers-routing-auth.md
│   │   ├── 0011-repository-semantic-graph.md
│   ├── wiki/
│   │   ├── 03_api_reference.md
│   │   ├── 04_data_models.md
│   │   ├── 06_deployment_ci_cd.md
│   │   ├── 02_architecture_flows.md
│   │   ├── 01_project_overview.md
│   │   ├── 05_component_catalog.md
│   ├── for-agents/
│   │   ├── debt-and-promotion-policy.md
│   │   ├── agent-fleet.md
│   │   ├── DESIGN.md
│   │   ├── sdd-development-methodology.md
│   ├── concept/
│   │   ├── _INDEX.md
│   ├── META/
│   │   ├── _INDEX.md
│   ├── architecture/
│   │   ├── _INDEX.md
│   │   ├── target-architecture.md
│   ├── manuals/
│   │   ├── manual-agent-studio.md
│   │   ├── _INDEX.md
│   ├── reports/
│   │   ├── 2026-08-23-openbot-harnessadapter-revised-plan.md
│   │   ├── 2026-08-22-slice-s2-storage-wiring.md
│   │   ├── 2026-08-21-phase2-slice2-harness-contract.md
│   │   ├── 2026-08-22-phase3-worker-architecture-decision.md
│   │   ├── 2026-08-21-diagram-editor-store-sync-fix.md
│   │   ├── 2026-08-21-phase2-current-state.md
│   │   ├── 2026-08-22-phase3-deployment-binding-audit.md
│   │   ├── 2026-08-22-main-consolidation-and-branch-cleanup.md
│   │   ├── 2026-08-22-phase2-slice8-route-contract-migration.md
│   │   ├── 2026-08-22-minio-storage-migration-plan.md
│   │   ├── 2026-08-21-phase2-slice7-routetree-regeneration.md
│   │   ├── 2026-08-22-phase3-slice3.0b-d1-binding-bootstrap.md
│   │   ├── 2026-08-21-phase2-slice3-policy-engine.md
│   │   ├── 2026-08-21-phase2-slice5-ui-visibility.md
│   │   ├── 2026-08-21-phase2-slice4-ir-validator-reconciliation.md
│   │   ├── 2026-08-23-openbot-verifier-final-synthesis.md
│   │   ├── 2026-08-21-phase2-ui-ux-plan-oracle-opus.md
│   │   ├── 2026-08-21-phase2-slice6b-evidence-drawer-provenance.md
│   │   ├── 2026-08-22-phase3-slice0-boundary-inventory.md
│   │   ├── 2026-08-22-security-fix-and-minio-s1-coordination-report.md
│   │   ├── 2026-08-21-phase2-slice6-execution-provenance.md
│   ├── architect-handoff-2026-08-23/
│   │   ├── ai-drakon-scaffolder_code_dump.pdf
│   │   ├── ADR-SYSTEM-HISTORY-AND-ENFORCEMENT.md
│   │   ├── ai-drakon-scaffolder_code_dump.md
│   │   ├── ARCHITECT-START-PROMPT.md
│   │   ├── ROOM-DIAGRAM-DEADCODE-INVESTIGATION.md
│   │   ├── HANDOFF.md
│   │   ├── CURRENT-PLAN.md
│   ├── screenshot/
│   │   ├── Screenshot_20260608-195412.png
│   │   ├── Screenshot_20260608-195210.png
│   │   ├── Screenshot_20260608-195439.png
│   │   ├── Screenshot_20260529-004703.png
│   │   ├── Screenshot_20260608-195357.png
│   │   ├── agy-task-ui-bug-sprint.md
│   │   ├── Screenshot_20260608-195335.png
│   │   ├── Screenshot_20260528-193708.png
│   │   ├── Screenshot_20260608-195429.png
│   │   ├── Screenshot_20260608-195124.png
│   │   ├── Screenshot_20260608-195851.png
│   │   ├── Screenshot_20260529-002102.png
│   │   ├── Screenshot_20260608-195256.png
│   │   ├── Screenshot_20260608-195934.png
│   │   ├── Screenshot_20260608-195423.png
│   │   ├── Screenshot_20260529-005737.png
│   ├── templates/
│   │   ├── _INDEX.md
│   │   ├── lovable-migration/
│   │   │   ├── migrate.sh
├── drn/
│   ├── test-diagram-1778563515675.json
│   ├── test-diagram-1778563429314.json
│   ├── provider-client-resolution.json
│   ├── test-write-token.json
│   ├── openai-proxy-request-pipeline.json
│   ├── slot-router-resolve-slot.json
│   ├── slot-router-score-candidate.json
├── bin/
│   ├── sdd_verify.sh
│   ├── check-named-colors.sh
│   ├── check-astryx-tokens.sh
├── projects/
│   ├── ai-drakon/
│   │   ├── config.json
├── development/
│   ├── LOVABLE_STITCH_WORKFLOW.md
│   ├── FLUE-MIGRATION-PLAN.md
│   ├── PINCHTAB_GUIDE.md
│   ├── check-files.ps1
│   ├── TASK-220-auth-ui-unification.md
│   ├── TASKS.md
│   ├── EXECUTION-PROMPTS.md
│   ├── SESSION_STATE.md
│   ├── SYNC_METHODOLOGY.md
│   ├── POSITIONING.md
│   ├── SPRINT4_HANDOFF.md
│   ├── VERIFICATION_CHECKLIST.md
│   ├── PRODUCT-STRATEGY.md
│   ├── TASK-221-ui-bloom-style.md
│   ├── garden-mcp-diagnosis.md
│   ├── AI_MEMORY_RESEARCH.md
│   ├── HANDOFF.md
│   ├── LINKS_RESEARCH.md
│   ├── DRAKON-PLATFORM-PRD.md
│   ├── investigations/
│   │   ├── flue-agent-logic-2026-06-08.md
│   │   ├── AI-DRAKON_ Інтеграція MetaHarness Ідей.md
│   ├── plans/
│   │   ├── 2026-06-16-cloud-migration-strategy.md
│   │   ├── 2026-06-27-manual-testing-playbook.md
│   ├── prompts/
│   │   ├── ui-2.1-new-agent-wizard.md
│   │   ├── ui-opt-layout-clean.md
│   │   ├── 2026-06-16-opus-cloud-migration-strategy.md
│   │   ├── ui-3.2-build-progress-sse-panel.md
│   │   ├── ui-2.2-context-aware-agent-studio.md
│   │   ├── agy2-task213-prompt.md
│   │   ├── ui-4.1-n8n-automation-editor.md
│   │   ├── ui-4.2-n8n-settings-integration.md
│   │   ├── 2-verify-ua-integration.md
│   │   ├── ui-1.3-project-hub-layout.md
│   │   ├── ui-1.2-new-project-wizard.md
│   │   ├── 3.md
│   │   ├── 2026-06-16-sonnet-4.6-agy3-orchestrator.md
│   │   ├── 1.md
│   │   ├── GEMINI_AGENT_PROMPTS.md
│   │   ├── 2026-06-16-sonnet-4.6-session-bootstrap.md
│   │   ├── ui-3.1-playpipe-decomposition-wizard.md
│   ├── findings/
│   │   ├── TEST_BUGS.md
├── logs/
│   ├── sdd_judge/
│   │   ├── 20260823T174930.json
│   │   ├── 20260824T073429.json
│   │   ├── 20260819T063657.json
│   │   ├── 20260818T175934.json
│   │   ├── 20260819T065044.json
│   │   ├── 20260818T191758.json
│   │   ├── 20260823T120349.json
│   │   ├── 20260822T105501.json
│   │   ├── 20260823T133624.json
│   │   ├── 20260818T141255.json
│   │   ├── 20260823T123437.json
│   │   ├── 20260818T144924.json
│   │   ├── 20260819T073905.json
│   │   ├── 20260823T162303.json
│   │   ├── 20260822T122105.json
│   │   ├── 20260824T073228.json
│   │   ├── 20260824T060047.json
│   │   ├── 20260823T214708.json
│   │   ├── 20260824T072515.json
│   │   ├── 20260823T122741.json
│   │   ├── 20260823T173631.json
│   │   ├── 20260822T123554.json
│   │   ├── 20260818T181601.json
│   │   ├── 20260818T160417.json
│   │   ├── 20260823T174630.json
│   │   ├── 20260823T125959.json
│   │   ├── 20260824T055018.json
│   │   ├── 20260823T211628.json
├── scripts/
│   ├── save-diagrams.mjs
│   ├── migrate-projects-json.ts
│   ├── seed-harness-specs.ts
│   ├── prepare-cloudflare-functions.mjs
│   ├── test-mcp.mjs
│   ├── prepare-cloudflare-pages.mjs
│   ├── seed-harness-specs.mjs
│   ├── sdd_llm_judge.py
│   ├── bootstrap.py
│   ├── adr-immutability-check.sh
│   ├── install-hooks.sh
│   ├── kindle-digest/
│   │   ├── requirements.txt
│   │   ├── kindle-digest-design.md
│   │   ├── gmail_authorize.py
│   │   ├── kindle_digest.py
│   │   ├── send_digest.py
│   │   ├── md_to_epub.py
│   │   ├── README.md
│   ├── analyzer/
│   │   ├── index.ts
│   ├── codetomd/
│   │   ├── codetomd.sh
│   │   ├── README.md
├── cloudflare-worker/
│   ├── worker-mcp-drakon.js
│   ├── worker-wrangler.toml
│   ├── README.md
│   ├── wrangler.toml
│   ├── package.json
│   ├── __tests__/
│   │   ├── worker-auth.test.ts
│   │   ├── worker-ir-validator.test.ts
│   │   ├── route-contract.test.ts
│   │   ├── worker-storage.test.ts
│   │   ├── helpers/
│   │   │   ├── mock-env.ts
├── claude-prompts/
│   ├── gemini-research-python-drakon.md
│   ├── EXPORT_SKILLS_FROM_OPI.md
│   ├── sync-skills.sh
│   ├── gemini-drakon-kb-research.md
│   ├── claude-code-phase2-prompts.md
│   ├── IMPORT_SKILLS.md
├── public/
│   ├── robots.txt
│   ├── _redirects
│   ├── libs/
├── services/
│   ├── crisis-bot/
│   │   ├── .env.example
│   │   ├── pyproject.toml
│   │   ├── knowledge_base/
│   │   │   ├── __init__.py
│   │   │   ├── ingest.py
│   │   │   ├── retrieval.py
│   │   │   ├── watcher.py
│   │   ├── docs/
│   │   │   ├── plans/
│   │   │   │   ├── 2026-05-17-crisis-bot-langgraph.md
│   │   │   │   ├── SESSION_STATE_crisis_bot.md
│   │   ├── knowledge/
│   │   │   ├── 00-crisis-base.md
│   │   ├── memory/
│   │   │   ├── .gitkeep
│   │   ├── pipeline/
│   │   │   ├── __init__.py
│   │   ├── tests/
│   │   │   ├── __init__.py
│   │   │   ├── test_knowledge_base.py
│   ├── shared/
│   │   ├── __init__.py
│   │   ├── kb_client.py
│   │   ├── llm_client.py
│   │   ├── pyproject.toml
│   │   ├── ai_memory.py
│   │   ├── built_in_tools.py
│   │   ├── graph_loader.py
│   │   ├── llm_node.py
│   │   ├── drakon_shared/
│   │   │   ├── __init__.py
│   │   │   ├── pipeline_schema.py
│   │   │   ├── pipeline_route.py
│   │   │   ├── pipeline_manager.py
│   │   │   ├── configs/
│   │   │   │   ├── architect-a.json
│   │   │   │   ├── drakon-analyze.json
│   │   │   │   ├── architect-b.json
│   │   │   │   ├── docs-chat.json
│   │   ├── tests/
│   │   │   ├── __init__.py
│   │   │   ├── test_framework.py
│   ├── llm-gateway/
│   │   ├── tsconfig.json
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── failover.ts
│   │   │   ├── formats.ts
│   │   │   ├── main.ts
│   ├── deterministic-engine/
│   │   ├── tsconfig.json
│   │   ├── vitest.config.ts
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── __tests__/
│   │   │   │   ├── main.characterization.test.ts
│   ├── architect-agent-flue/
│   │   ├── tsconfig.json
│   │   ├── flue.config.ts
│   │   ├── wrangler.toml
│   │   ├── package.json
│   │   ├── workflows/
│   │   │   ├── pipeline-a.ts
│   │   │   ├── pipeline-b.ts
│   │   ├── agents/
│   │   │   ├── architect.ts
│   │   ├── lib/
│   │   │   ├── cc-calculator.ts
│   │   │   ├── ir-validator.ts
│   │   │   ├── github-api.ts
│   │   │   ├── prompts.ts
│   │   │   ├── ast-analyzer.ts
│   │   │   ├── job-store.ts
│   │   │   ├── ir-types.ts
│   │   │   ├── llm-client.ts
│   │   ├── tools/
│   │   │   ├── graph-pipelines.ts
│   │   │   ├── files.ts
│   │   │   ├── architect-chat.ts
│   │   │   ├── project-pipelines.ts
│   │   │   ├── kb-crud.ts
│   │   │   ├── mcp-proxy.ts
│   │   │   ├── suggest-patterns.ts
│   │   │   ├── gitnexus.ts
│   │   │   ├── ribosome.ts
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── mcp-server.ts
│   │   │   ├── middleware/
│   │   │   │   ├── quota.ts
│   │   │   │   ├── auth.ts
│   ├── semantic-graph/
│   │   ├── tsconfig.json
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── budget.ts
│   │   │   ├── collect.ts
│   │   │   ├── github.ts
│   │   │   ├── extract.ts
│   │   │   ├── main.ts
│   │   │   ├── render.ts
│   ├── architect-agent/
│   │   ├── files_route.py
│   │   ├── gitnexus_route.py
│   │   ├── pipeline_route.py
│   │   ├── main.py
│   │   ├── graph_pipeline_route.py
│   │   ├── .env.example
│   │   ├── pyproject.toml
│   │   ├── project_pipeline_route.py
│   │   ├── prompts.py
│   │   ├── playpipe_route.py
│   │   ├── kb_route.py
│   │   ├── kb/
│   │   │   ├── 00-drakon-rules.md
│   │   │   ├── sonate-solidaire/
│   │   │   │   ├── kb-general.md
│   │   │   │   ├── kb-musicians.md
│   │   │   │   ├── kb-partners.md
│   │   │   │   ├── kb-events.md
│   │   ├── analyzer/
│   │   │   ├── __init__.py
│   │   ├── ai_chat/
│   │   │   ├── __init__.py
│   │   │   ├── architect_chat.py
│   │   ├── knowledge/
│   │   │   ├── 01-api-endpoints.md
│   │   │   ├── 00-architect-role.md
│   │   ├── pipelines/
│   │   │   ├── docs-agent.drakon.json
│   │   │   ├── sonate-solidaire-agent.drakon.json
│   │   │   ├── sharon_consultant_api.drakon.json
│   │   │   ├── drakon-agent.drakon.json
│   │   │   ├── sharon_consultant_graph.drakon.json
│   │   │   ├── pipeline_b.drakon.json
│   │   │   ├── pipeline_a.drakon.json
│   │   │   ├── sharon_shelter_search.drakon.json
│   │   ├── pipeline/
│   │   │   ├── __init__.py
│   │   │   ├── nodes_vibe.py
│   │   │   ├── nodes_ss.py
│   │   │   ├── graph_loader.py
│   │   │   ├── states.py
│   │   │   ├── graphs.py
│   │   │   ├── job_store.py
│   │   │   ├── nodes_agents.py
│   │   │   ├── nodes_analysis.py
│   │   │   ├── tests/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── test_graph_loader.py
│   │   ├── tests/
│   │   │   ├── test_pipeline_a.py
│   │   │   ├── __init__.py
│   │   │   ├── test_graph_pipeline_route.py
│   │   │   ├── test_pipeline_b.py
│   │   │   ├── test_architect_chat.py
│   ├── docs-agent-flue/
│   │   ├── tsconfig.json
│   │   ├── flue.config.ts
│   │   ├── wrangler.toml
│   │   ├── package.json
│   │   ├── lib/
│   │   │   ├── github-api.ts
│   │   │   ├── frontmatter.ts
│   │   │   ├── prompts.ts
│   │   │   ├── wikilinks.ts
│   │   │   ├── ir-types.ts
│   │   │   ├── llm-client.ts
│   │   ├── tools/
│   │   │   ├── notes-crud.ts
│   │   │   ├── dataview.ts
│   │   │   ├── kb-search.ts
│   │   │   ├── docs-chat.ts
│   │   │   ├── docs-fs.ts
│   │   │   ├── gitnexus-docs.ts
│   │   │   ├── drakon-ir.ts
│   │   │   ├── projects.ts
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── mcp-server.ts
│   │   │   ├── types.ts
│   │   │   ├── agents/
│   │   │   │   ├── docs.ts
│   ├── drakon-compiler/
│   │   ├── tsconfig.json
│   │   ├── package.json
│   │   ├── libs/
│   │   ├── src/
│   │   │   ├── main.ts
│   ├── docs-agent/
│   │   ├── docs_route.py
│   │   ├── notes_route.py
│   │   ├── drakon_ir_route.py
│   │   ├── projects_route.py
│   │   ├── gitnexus_route.py
│   │   ├── main.py
│   │   ├── .env.example
│   │   ├── pyproject.toml
│   │   ├── dataview_route.py
│   │   ├── prompts.py
│   │   ├── semantic_graph.py
│   │   ├── analyzer/
│   │   │   ├── __init__.py
│   │   ├── ai_chat/
│   │   │   ├── __init__.py
│   │   │   ├── docs_chat.py
│   │   ├── knowledge/
│   │   │   ├── 00-docs-role.md
│   │   │   ├── 01-project-glossary.md
│   │   ├── tests/
│   │   │   ├── __init__.py
│   │   │   ├── test_semantic_graph.py
│   │   │   ├── test_docs_chat.py
│   ├── llm-proxy/
│   │   ├── requirements.txt
│   │   ├── main.py
│   ├── drakon-agent-flue/
│   │   ├── tsconfig.json
│   │   ├── flue.config.ts
│   │   ├── wrangler.toml
│   │   ├── package.json
│   │   ├── agents/
│   │   │   ├── drakon.ts
│   │   │   ├── tools/
│   │   │   │   ├── analyze-folder.ts
│   │   │   │   ├── feedback.ts
│   │   │   │   ├── drakon-chat.ts
│   │   │   │   ├── analyze-code.ts
│   │   ├── lib/
│   │   │   ├── ir-validator.ts
│   │   │   ├── prompts.ts
│   │   │   ├── ast-analyzer.ts
│   │   │   ├── ir-types.ts
│   │   │   ├── kb-retriever.ts
│   │   │   ├── llm-client.ts
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── mcp-server.ts
│   ├── drakon-agent/
│   │   ├── memory_manager.py
│   │   ├── schemas.py
│   │   ├── main.py
│   │   ├── .env.example
│   │   ├── pyproject.toml
│   │   ├── README.md
│   │   ├── knowledge_base/
│   │   │   ├── __init__.py
│   │   │   ├── ingest.py
│   │   │   ├── retrieval.py
│   │   ├── ai_refiner/
│   │   │   ├── __init__.py
│   │   │   ├── prompts.py
│   │   │   ├── refiner.py
│   │   ├── analyzer/
│   │   │   ├── __init__.py
│   │   │   ├── cfg_builder.py
│   │   │   ├── js_analyzer.py
│   │   │   ├── ast_analyzer.py
│   │   ├── docs/
│   │   │   ├── architecture.md
│   │   ├── validator/
│   │   │   ├── __init__.py
│   │   │   ├── ir_validator.py
│   │   ├── knowledge/
│   │   │   ├── 02-icon-semantics.md
│   │   │   ├── drakon-ir-format.md
│   │   │   ├── 08-bm25-index.md
│   │   │   ├── 01-diagram-types.md
│   │   │   ├── 07-code-patterns.md
│   │   │   ├── 03-content-labeling.md
│   │   │   ├── 06-validation-metrics.md
│   │   │   ├── 04-ast-mapping.md
│   │   │   ├── 05-rightward-degradation.md
│   │   │   ├── 00-drakon-rules.md
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── chat.py
│   │   │   ├── analyze.py
│   │   │   ├── feedback.py
│   │   │   ├── health.py
│   │   ├── tests/
│   │   │   ├── __init__.py
│   │   │   ├── test_memory_manager.py
│   │   │   ├── test_bootstrap.py
│   │   │   ├── test_js_analyzer.py
│   ├── drakon-codegen/
│   │   ├── tsconfig.json
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── main.ts
├── tools/
│   ├── mcp-aws.py
├── src/
│   ├── start.ts
│   ├── styles.css
│   ├── server.ts
│   ├── router.tsx
│   ├── routeTree.gen.ts
│   ├── vite-env.d.ts
│   ├── hooks/
│   │   ├── use-require-auth.tsx
│   │   ├── useNotesEditor.ts
│   │   ├── usePipelineExecution.ts
│   │   ├── useDaviaSettings.ts
│   │   ├── useCodeProxy.ts
│   │   ├── useGithubRepos.ts
│   │   ├── useAgentHealth.ts
│   │   ├── useLocale.ts
│   │   ├── use-mobile.tsx
│   │   ├── useDrakonDiagram.ts
│   ├── data/
│   │   ├── templates.ts
│   ├── context/
│   │   ├── ProjectContext.tsx
│   │   ├── AuthContext.tsx
│   │   ├── DevCycleContext.tsx
│   ├── store/
│   │   ├── useCliChatStore.ts
│   │   ├── useAgentChatStore.ts
│   │   ├── useDiagramStore.ts
│   ├── lib/
│   │   ├── drakon-validator.ts
│   │   ├── pipeline-config-api.ts
│   │   ├── appwrite-jwt.ts
│   │   ├── onboarding-demo.ts
│   │   ├── graph-pipeline-api.ts
│   │   ├── openwiki-service.ts
│   │   ├── route-auth.ts
│   │   ├── user-config-api.ts
│   │   ├── appwrite-projects.ts
│   │   ├── ribosome-eve.ts
│   │   ├── kb-api.ts
│   │   ├── appwrite.ts
│   │   ├── ribosome-n8n.ts
│   │   ├── github-api.ts
│   │   ├── settings-storage.ts
│   │   ├── share-api.ts
│   │   ├── utils.ts
│   │   ├── worker-url.ts
│   │   ├── auth.ts
│   │   ├── folder-storage.ts
│   │   ├── error-capture.ts
│   │   ├── onboarding.ts
│   │   ├── client-config.ts
│   │   ├── pipeline-history.ts
│   │   ├── diagram-storage.ts
│   │   ├── docs-api.ts
│   │   ├── agent-studio-data.ts
│   │   ├── agent-api.ts
│   │   ├── api.ts
│   │   ├── mcp-client.ts
│   │   ├── pipeline-api.ts
│   │   ├── error-page.ts
│   │   ├── pipeline-to-drakon.ts
│   │   ├── http.ts
│   │   ├── drakon/
│   │   │   ├── themeAdapter.ts
│   │   │   ├── pseudocode.ts
│   │   │   ├── adapter.ts
│   │   │   ├── diff.ts
│   │   │   ├── i18n.ts
│   │   │   ├── history.ts
│   │   │   ├── types.ts
│   │   ├── __tests__/
│   │   │   ├── drakon-validator.test.ts
│   │   │   ├── ribosome-n8n.test.ts
│   │   │   ├── ribosome-eve.test.ts
│   │   ├── harness/
│   │   │   ├── harness-spec.ts
│   │   │   ├── pipeline-client.ts
│   │   ├── codegen/
│   │   │   ├── codegenApi.ts
│   │   │   ├── linker.ts
│   │   │   ├── __tests__/
│   │   │   │   ├── linker.test.ts
│   │   │   │   ├── codegenApi.test.ts
│   │   ├── htse/
│   │   │   ├── diagram-to-ir.ts
│   │   │   ├── ir-validator-client.ts
│   │   │   ├── ir-examples.ts
│   │   │   ├── validator-compatibility.ts
│   │   │   ├── ir-schema.ts
│   │   │   ├── ir-to-diagram.ts
│   │   │   ├── code-diagram-diff.ts
│   │   │   ├── ir-helpers.ts
│   │   │   ├── diagram-context.ts
│   │   │   ├── ir-types.ts
│   │   │   ├── ir-validator-core.ts
│   │   │   ├── __tests__/
│   │   │   │   ├── ir-validator-integration.test.ts
│   │   │   │   ├── ir-validator.test.ts
│   │   │   │   ├── validator-compatibility.test.ts
│   │   ├── adr/
│   │   │   ├── parser.ts
│   │   ├── garden/
│   │   │   ├── notesApi.ts
│   │   │   ├── wikilinkParser.ts
│   │   │   ├── graphTypes.ts
│   │   ├── schemas/
│   │   │   ├── project.ts
│   │   ├── mcp/
│   │   │   ├── client.ts
│   │   │   ├── projects.ts
│   │   ├── understand/
│   │   │   ├── diff.ts
│   │   │   ├── index.ts
│   │   │   ├── types.ts
│   │   │   ├── context.ts
│   │   │   ├── agent-context.ts
│   │   ├── i18n/
│   │   │   ├── types.ts
│   ├── layouts/
│   │   ├── ProjectLayout.tsx
│   ├── server/
│   │   ├── notebooklm-mcp.ts
│   │   ├── knowledge.ts
│   ├── types/
│   │   ├── analysis.ts
│   │   ├── drakonwidget.d.ts
│   │   ├── drakon.ts
│   │   ├── n8n.ts
│   │   ├── agent-chat.ts
│   │   ├── mutations.ts
│   │   ├── eve.ts
│   │   ├── diagram-metadata.ts
│   │   ├── api.ts
│   │   ├── settings.ts
│   ├── pages/
│   │   ├── AdrPage.tsx
│   │   ├── DiagramsPage.tsx
│   │   ├── SettingsPage.tsx
│   │   ├── AgentsPage.tsx
│   │   ├── DiagramEditorPage.tsx
│   │   ├── HomePage.tsx
│   │   ├── GalleryPage.tsx
│   │   ├── WorkspacePage.tsx
│   │   ├── ProjectsPage.tsx
│   │   ├── PlayPipeBuildPage.tsx
│   │   ├── ProjectNewPage.tsx
│   │   ├── NotFound.tsx
│   │   ├── LandingPage.tsx
│   │   ├── KnowledgePage.tsx
│   │   ├── N8NAutomationsPage.tsx
│   │   ├── AgentStudioPage.tsx
│   │   ├── EditorPage.tsx
│   │   ├── ArchitectPage.tsx
│   │   ├── PlayPipePage.tsx
│   │   ├── CodegenPage.tsx
│   │   ├── GardenPage.tsx
│   │   ├── PipelineEditorPage.tsx
│   │   ├── LoginPage.tsx
│   │   ├── NotebookLMPage.tsx
│   ├── routes/
│   │   ├── p.$slug.agents.$agentId.studio.tsx
│   │   ├── __root.tsx
│   │   ├── pitch.$diagramId.tsx
│   │   ├── architect.tsx
│   │   ├── knowledge.tsx
│   │   ├── pipeline.$pipelineId.edit.tsx
│   │   ├── api.notebooklm.chat.ts
│   │   ├── project.new.tsx
│   │   ├── templates.tsx
│   │   ├── login.tsx
│   │   ├── sitemap[.]xml.ts
│   │   ├── api.magic.generate.ts
│   │   ├── p.$slug.agents.index.tsx
│   │   ├── workspace.tsx
│   │   ├── p.$slug.automations.tsx
│   │   ├── tutorial.tsx
│   │   ├── api.knowledge.zones.$zoneId.ts
│   │   ├── devcycle.tsx
│   │   ├── api.notebooklm.notebooks.ts
│   │   ├── settings.tsx
│   │   ├── pipeline.tsx
│   │   ├── api.knowledge.zones.$zoneId.notebooklm.retry.ts
│   │   ├── api.knowledge.zones.ts
│   │   ├── s.$slug.tsx
│   │   ├── sync.tsx
│   │   ├── p.$slug.settings.tsx
│   │   ├── trace.tsx
│   │   ├── p.$slug.tsx
│   │   ├── pipelines.tsx
│   │   ├── p.$slug.playpipe.build.tsx
│   │   ├── adr.tsx
│   │   ├── p.$slug.playpipe.tsx
│   │   ├── diagrams.tsx
│   │   ├── gallery.tsx
│   │   ├── p.$slug.overview.tsx
│   │   ├── editor.$id.tsx
│   │   ├── codegen.tsx
│   │   ├── diagram.editor.tsx
│   │   ├── api.knowledge.zones.$zoneId.notebooklm.ts
│   │   ├── index.tsx
│   │   ├── api.knowledge-graph.ts
│   │   ├── agents.tsx
│   │   ├── notebooks.tsx
│   │   ├── magic.tsx
│   │   ├── p.$slug.docs.tsx
│   ├── components/
│   │   ├── theme-provider.tsx
│   │   ├── ui/
│   │   │   ├── badge.tsx
│   │   │   ├── switch.tsx
│   │   │   ├── skeleton.tsx
│   │   │   ├── progress.tsx
│   │   │   ├── aspect-ratio.tsx
│   │   │   ├── input.tsx
│   │   │   ├── button.tsx
│   │   │   ├── alert-dialog.tsx
│   │   │   ├── tooltip.tsx
│   │   │   ├── command.tsx
│   │   │   ├── sidebar.tsx
│   │   │   ├── hover-card.tsx
│   │   │   ├── calendar.tsx
│   │   │   ├── collapsible.tsx
│   │   │   ├── menubar.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── input-otp.tsx
│   │   │   ├── card.tsx
│   │   │   ├── drawer.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── select.tsx
│   │   │   ├── radio-group.tsx
│   │   │   ├── pagination.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── toggle-group.tsx
│   │   │   ├── accordion.tsx
│   │   │   ├── sonner.tsx
│   │   │   ├── slider.tsx
│   │   │   ├── separator.tsx
│   │   │   ├── form.tsx
│   │   │   ├── chart.tsx
│   │   │   ├── textarea.tsx
│   │   │   ├── context-menu.tsx
│   │   │   ├── sheet.tsx
│   │   │   ├── popover.tsx
│   │   │   ├── resizable.tsx
│   │   │   ├── label.tsx
│   │   │   ├── breadcrumb.tsx
│   │   │   ├── table.tsx
│   │   │   ├── navigation-menu.tsx
│   │   │   ├── toggle.tsx
│   │   │   ├── scroll-area.tsx
│   │   │   ├── carousel.tsx
│   │   │   ├── checkbox.tsx
│   │   │   ├── avatar.tsx
│   │   │   ├── alert.tsx
│   │   ├── architect/
│   │   │   ├── PatternSuggestionPanel.tsx
│   │   ├── onboarding/
│   │   │   ├── OnboardingWizard.tsx
│   │   ├── drakon/
│   │   │   ├── DrakonEditor.tsx
│   │   │   ├── DiagramTimeline.tsx
│   │   │   ├── FormatInspector.tsx
│   │   │   ├── ProjectFolderSection.tsx
│   │   │   ├── DrakonCanvas.tsx
│   │   │   ├── DrakonViewer.tsx
│   │   ├── files/
│   │   │   ├── ProjectFileManager.tsx
│   │   ├── docs/
│   │   │   ├── garden/
│   │   │   │   ├── ExecutionGraph.tsx
│   │   │   │   ├── NoteEditor.tsx
│   │   │   │   ├── WikiLink.tsx
│   │   │   │   ├── NoteRenderer.tsx
│   │   │   │   ├── EditorToolbar.tsx
│   │   │   │   ├── TagEditor.tsx
│   │   ├── harness/
│   │   │   ├── ProvenanceChip.tsx
│   │   │   ├── GateIndicators.tsx
│   │   │   ├── EvidenceDrawer.tsx
│   │   │   ├── __tests__/
│   │   │   │   ├── ProvenanceChip.test.tsx
│   │   ├── htse/
│   │   │   ├── ValidationPanel.tsx
│   │   │   ├── MutationLogPanel.tsx
│   │   ├── projects/
│   │   │   ├── ProjectCard.tsx
│   │   │   ├── NewProjectWizard.tsx
│   │   │   ├── ProjectSectionPlaceholder.tsx
│   │   ├── github/
│   │   │   ├── GitHubFileTree.tsx
│   │   │   ├── GitHubPanel.tsx
│   │   ├── adr/
│   │   │   ├── AdrTimelineView.tsx
│   │   │   ├── AdrViewer.tsx
│   │   ├── agents/
│   │   │   ├── StudioToolbar.tsx
│   │   │   ├── AgentLlmCard.tsx
│   │   │   ├── AgentStatusCard.tsx
│   │   │   ├── NodeInspector.tsx
│   │   │   ├── PipelineGraph.tsx
│   │   │   ├── ExecutionPanel.tsx
│   │   │   ├── PipelineFlowGraph.tsx
│   │   │   ├── RuntimeTargetToggle.tsx
│   │   │   ├── AgentChatPanel.tsx
│   │   │   ├── NewAgentWizard.tsx
│   │   │   ├── KbDrawer.tsx
│   │   │   ├── NodePropertiesForm.tsx
│   │   │   ├── NodeCard.tsx
│   │   │   ├── PropertiesPanel.tsx
│   │   │   ├── PipelineList.tsx
│   │   │   ├── AgentSidebar.tsx
│   │   ├── workspace/
│   │   │   ├── DevCyclePanel.tsx
│   │   │   ├── KnowledgeGraphRenderer.tsx
│   │   │   ├── WorkspaceShell.tsx
│   │   │   ├── ClaudeChat.tsx
│   │   │   ├── FileTree.tsx
│   │   │   ├── DrakonIrPanel.tsx
│   │   │   ├── AgentStatusBar.tsx
│   │   │   ├── KnowledgeGraphPanel.tsx
│   │   │   ├── UnsavedChangesGuard.tsx
│   │   │   ├── CommandPalette.tsx
│   │   │   ├── DiagramsLeftPanel.tsx
│   │   │   ├── CanvasToolbar.tsx
│   │   │   ├── ProjectSelector.tsx
│   │   ├── devcycle/
│   │   │   ├── DevCycleCommandCenter.tsx
│   │   ├── knowledge/
│   │   │   ├── ZoneDetailSheet.tsx
│   │   │   ├── KnowledgeZonesList.tsx
│   │   │   ├── ZoneCreatedDialog.tsx
│   │   │   ├── ZoneCreationDialog.tsx
│   │   ├── mobile/
│   │   │   ├── MobileNavigationDock.tsx
│   │   │   ├── MobileNavBar.tsx
│   │   ├── pipelines/
│   │   │   ├── PipelineChat.tsx
│   │   │   ├── PipelineProgress.tsx
│   │   │   ├── PipelineDrakonView.tsx
│   │   │   ├── PipelineCommandCenter.tsx
│   │   │   ├── NodeStateInspector.tsx
│   │   │   ├── PipelinesPage.tsx
│   │   ├── n8n/
│   │   │   ├── N8NConnectionStatus.tsx
│   │   │   ├── N8NNodeSidebar.tsx
│   │   │   ├── AutomationListTable.tsx
│   │   ├── tutorial/
│   │   │   ├── TutorialGame.tsx
│   │   ├── notebooklm/
│   │   │   ├── NotebookLMChatPanel.tsx
│   │   ├── pipeline/
│   │   │   ├── CodeAnalysisPanel.tsx
│   │   │   ├── CodeGenerationPanel.tsx
│   │   │   ├── CompilerToolbar.tsx
│   │   ├── layout/
│   │   │   ├── ProjectSidebar.tsx
│   │   ├── astryx/
│   │   │   ├── AstryxSideNav.tsx
│   │   │   ├── astryx-nav-config.ts
│   │   │   ├── AstryxHeader.tsx
│   │   ├── app/
│   │   │   ├── InlineError.tsx
│   │   │   ├── ClientOnly.tsx
│   │   │   ├── AppHeader.tsx
│   │   │   ├── AppLayout.tsx
│   │   │   ├── PageSkeleton.tsx
│   │   │   ├── LanguageSwitcher.tsx
│   │   ├── playpipe/
│   │   │   ├── DecompositionWizard.tsx
│   │   │   ├── ComponentCard.tsx
│   │   │   ├── ComponentBuildCard.tsx
│   │   │   ├── BuildProgress.tsx
│   ├── i18n/
│   │   ├── locales/
│   │   │   ├── fr.json
│   │   │   ├── uk.json
│   │   │   ├── en.json
│   ├── styles/
│   │   ├── drakon.css
│   │   ├── astryx.css
├── lovable-prompts/
│   ├── done-48-autonomous-ux-analysis.md
│   ├── gemini-deep-research-redesign.md
│   ├── 04-editor-canvas-height.md
│   ├── 33-stitch-codegen-implementation.md
│   ├── 11-agent-chat-panel.md
│   ├── done-50-activeproject-docs-notes-edit-ir.md
│   ├── 25-editor-improvements.md
│   ├── 13-agent-chat-ux.md
│   ├── 31-sprint2-monaco-history.md
│   ├── 05-diagrams-page-card-safe-delete.md
│   ├── 00-project-init.md
│   ├── 09-settings-cleanup.md
│   ├── 36-command-palette.md
│   ├── 34-agents-nav-link.md
│   ├── 42-project-selector-dev-cycle.md
│   ├── 03-validation-panel-mutation-log.md
│   ├── done-49-ir-scheme-bidirectional-import.md
│   ├── 40-pipeline-editor.md
│   ├── 12-repo-selector.md
│   ├── 28-agent-logic-studio.md
│   ├── 06-github-files-error-mobile.md
│   ├── 11-project-folder-drn.md
│   ├── done-46-claude-chat-codeproxy.md
│   ├── 54-agent-cli-streaming.md
│   ├── 43-project-manager-github-integration.md
│   ├── 00-handoff.md
│   ├── 14-agents-settings.md
│   ├── 01-design-system-precision-dark.md
│   ├── done-52-ux-autonomous-research.md
│   ├── 56-verify-tasks-1-to-11.md
│   ├── 41-pipeline-visual-editor.md
│   ├── 02-diagrams-page-mission-control.md
│   ├── 44-github-project-binding-fix.md
│   ├── 32-ui-polish-codegen.md
│   ├── 29-agent-logic-studio-optimized.md
│   ├── done-51-diagrams-direct-editor-ir-inline.md
│   ├── 10-minio-tab.md
│   ├── done-47-ux-sidebar-collapse-diagram-edit.md
│   ├── 00-safe-migration-init.md
│   ├── 30-sse-streaming.md
│   ├── 43-project-manager.md
│   ├── 56-verify-task-drk-11.md
│   ├── 23-full-graph.md
│   ├── 26-import-guide.md
│   ├── 24-files-tab-rename.md
│   ├── 38-save-to-kb.md
│   ├── 45-devcycle-context-command-center.md
│   ├── 53-agent-cli-interface.md
│   ├── 07-editor-canvas-height-v2.md
│   ├── 37-agent-studio-mobile.md
│   ├── 55-mobile-layout-cli-agents-refactor.md
│   ├── 35-workspaceshell-nav-fixes.md
│   ├── 00-stitch-lovable-template.md
│   ├── 08-github-files-mobile-layout.md
├── open-design-plugin/
│   ├── open-design.json
├── specs/
│   ├── 001-backend-agents-baseline/
│   │   ├── spec.md
│   ├── 000-baseline/
│   │   ├── spec.md
│   ├── 002-methodology-and-astryx-refactor/
│   │   ├── plan.md
│   │   ├── spec.md
│   │   ├── tasks.md
│   ├── 004-adr-drakon-integration/
│   │   ├── plan.md
│   ├── 003-astryx-remediation/
│   │   ├── plan.md
│   ├── 006-spec-resolution/
│   │   ├── spec.md
├── tests/
│   ├── regression/
│   │   ├── test_mobile_production_bugs.py```
---
### GEMINI.md
**Розмір:** 520 байт
```text
# Gemini agent entry point

Власник: Codex/оператор репозиторію. Оновлено: 2026-08-18.

Для роботи з цим репозиторієм Gemini має спершу прочитати [`AGENTS.md`](AGENTS.md),
дотримуватися SDD-методики та перевіряти актуальність GitNexus перед impact/query.
Правило frontend build: після кожної зміни у `src/` виконувати
`rsync -av --delete src/ .lovable/src/`.
```
---
### CONTEXT.md
**Розмір:** 7,498 байт
```text
# ai-drakon — Project Context

## What This Is

**ai-drakon** is a web platform for AI-assisted DRAKON diagram design and code generation.
DRAKON is a visual algorithmic language (flowchart notation) originally developed for Soviet space programs.
The platform lets users describe algorithms in natural language → LLM generates a DRAKON diagram (JSON) → the diagram can be edited visually and exported as code.

## Domain Glossary

| Term | Meaning |
|------|---------|
| **DRAKON** | Visual algorithmic language. Diagrams are flowcharts with strict rules. |
| **`.drakon` JSON** | The canonical serialization format for a DRAKON diagram. Must have `type:"drakon"`, `items` object, `keywords` object, `params` string. |
| **items** | Map of node ID → node object. Node "1" is always `end`, node "2" is always the entry `branch`. |
| **branch node** | Entry point of a function. `{type:"branch", branchId:0, one:"NEXT_ID"}` |
| **action node** | A step/statement. `{type:"action", one:"NEXT_ID", content:"description"}` |
| **question node** | A conditional. `{type:"question", one:"YES_ID", two:"NO_ID", content:"condition?"}` |
| **JS2604 / Lua2604 / Clj2604** | DRAKON language variants (JavaScript/Lua/Clojure target) |
| **drakongen.js** | Client-side bundle: converts `.drakon` JSON → pseudocode (human-readable). `window.drakongen.toPseudocode()` |
| **drakontechgen.js** | Client-side bundle: converts `.drakon` JSON → actual source code. `window.drakontechgen.buildGenerator()` |
| **drakonwidget** | Embeddable DRAKON diagram editor (stepan-mitkin/drakonwidget on GitHub). Renders the flowchart visually; can import/export `.drakon` JSON. |
| **drakon-codegen** | Appwrite Function that calls an LLM gateway to generate `.drakon` JSON from a natural-language description. |
| **semantic-graph** | Appwrite Function that builds semantic relationships between DRAKON diagrams. |
| **llm-gateway** | Appwrite Function that proxies LLM calls (NVIDIA NIM / OpenAI compatible). |
| **CF Worker** | `drakon-antigravity-worker` — Cloudflare Worker. Auth layer + proxy to Appwrite functions. Auth: `MCP_API_KEY` (bypass) or Appwrite JWT. |
| **CF Pages** | Frontend deployment. Builds from `.lovable/` directory. Route: `ai-drakon.pages.dev`. |
| **Bloom** | Knowledge gateway — `/knowledge` route shows Gateway zones + `/notebooks` shows NotebookLM notebooks. |
| **Garden MCP** | `garden-mcp.exodus.pp.ua` — serves Knowledge Base notes. |
| **Lovable sync rule** | ALL changes to `src/` must be mirrored to `.lovable/src/`. CF Pages builds from `.lovable/`. |

## Architecture

```
User Browser
  └── CF Pages (ai-drakon.pages.dev) — React + TanStack Router
        ├── /login          — Appwrite auth OR bypass token "drakon-mcp-2026"
        ├── /codegen        — DRAKON JSON generation flow (SEE BELOW)
        ├── /diagrams       — DRAKON diagram editor (drakonwidget embed — PLANNED)
        ├── /knowledge      — Bloom gateway zones
        └── /notebooks      — NotebookLM MCP interface

CF Worker (drakon-antigravity-worker.maxfraieho.workers.dev)
  ├── POST /v1/codegen        → calls Appwrite drakon-codegen function
  ├── GET  /v1/codegen-status → polls execution result from logs
  ├── POST /v1/analyze        → code analysis
  └── verifyOwnerAuth()       — MCP_API_KEY | Worker JWT | Appwrite JWT

Appwrite Cloud (fra.cloud.appwrite.io, project: 6a23420a003a04b4997b)
  ├── drakon-codegen function  — LLM → .drakon JSON
  ├── semantic-graph function  — builds semantic graph
  ├── llm-gateway function     — LLM proxy (6a3200cd0006b155c099.fra.appwrite.run)
  └── Auth — Education plan (JWT expires 15 min; refreshed in codegenApi.ts)
```

## Agent Services (Appwrite Functions)
- **architect-agent** (інтегровано через `env.ARCHITECT_AGENT_URL`):
  * `POST /architect/decompose` — декомпозиція вимог на компоненти.
  * `POST /architect/build-parallel` — запуск паралельної збірки.
  * `GET /architect/playpipe/build/{buildId}/stream` (SSE) — стрім статусів збірки.
  * `POST /architect/playpipe/build/{buildId}/retry` — перезапуск збірки компонента.
  * `POST /architect/playpipe/build/{buildId}/stop` — зупинка збірки.
- **docs-agent** (інтегровано через `env.DOCS_AGENT_URL`):
  * Робота з базою знань та документацією.

*Примітка: Адреси функцій встановлюються в CF Worker через `wrangler secret put ARCHITECT_AGENT_URL` та `wrangler secret put DOCS_AGENT_URL` для уникнення хардкоду доменів на кшталт `architect-agent-flue.maxfraieho.workers.dev`.*

## Current /codegen Flow

1. User fills: function name, params, description, target language
2. `codegenApi.ts` → `POST /v1/codegen` (CF Worker) → `drakon-codegen` Appwrite function
3. Appwrite function: LLM generates `.drakon` JSON → validated → base64-encoded in logs
4. CF Worker polls logs → decodes result → returns `{success, drakon_json, language}`
5. `CodegenPage.tsx` receives result → calls `window.drakongen.toPseudocode()` for preview
6. Shows: pseudocode preview + raw `.drakon` JSON (collapsible)

**Missing**: Visual diagram rendering + actual code generation via `drakontechgen.buildGenerator()`

## Planned: DRAKON Editor Integration

Source: `stepan-mitkin/drakonwidget` (GitHub)
Goal: embed the widget in `/codegen` result area so user can:
- See the generated flowchart visually
- Edit it interactively
- Export to code (JS/Lua/Clojure) via `drakontechgen`
- Import existing `.drakon` JSON files

The `drakonwidget` needs to be built and served from `/public/drakonwidget/`.

## Key Files

| Path | Purpose |
|------|---------|
| `src/pages/CodegenPage.tsx` | Main codegen UI |
| `src/lib/codegen/codegenApi.ts` | API client (CF Worker calls) |
| `src/lib/drakon/pseudocode.ts` | drakongen.js wrapper |
| `src/routes/codegen.tsx` | TanStack Router route |
| `services/drakon-codegen/src/main.ts` | Appwrite function source |
| `cloudflare-worker/worker-mcp-drakon.js` | CF Worker (7000+ lines) |
| `public/drakongen.js` | DRAKON→pseudocode client bundle |
| `public/drakontechgen.js` | DRAKON→code client bundle |
| `.lovable/src/` | Mirror of `src/` — CF Pages builds from here |

## ADRs

### ADR-001: Appwrite Education Plan Workaround
Appwrite Education plan does NOT persist `responseBody` for function executions.
**Decision**: Emit result as `DRAKON_JSON_RESULT:<base64>` in function logs. CF Worker polls logs and decodes.

### ADR-002: JWT Refresh Strategy
Appwrite JWTs expire in 15 min. `codegenApi.ts` calls `account.createJWT()` before each request to get a fresh token.

### ADR-003: Lovable Sync Rule
CF Pages builds from `.lovable/` directory. All `src/` changes must be mirrored to `.lovable/src/`.

### ADR-004: MCP_API_KEY Bypass
Static bypass token `"drakon-mcp-2026"` stored in `localStorage["jwt"]` on login. CF Worker checks `env.MCP_API_KEY === token`.

## Agents Working on This Project

| Agent | Role | Tools |
|-------|------|-------|
| Claude (OrangePi) | Orchestrator, planner, reviewer | This instance |
| Opus 4.8 | Deep implementation, complex features | Via antigravity delegate |
| AGY3 (Poco M6 Pro) | UI tasks, browser automation | SSH to 192.168.3.204 |
```
---
### .mcp.json
**Розмір:** 708 байт | **Прихований файл**
```json
{
  "mcpServers": {
    "drakon": {
      "type": "http",
      "url": "https://drakon-antigravity-worker.maxfraieho.workers.dev/mcp",
      "serverUrl": "https://drakon-antigravity-worker.maxfraieho.workers.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${DRAKON_MCP_API_KEY}"
      }
    },
    "notebooklm": {
      "type": "http",
      "url": "https://notebooklm.exodus.pp.ua/mcp",
      "serverUrl": "https://notebooklm.exodus.pp.ua/mcp"
    },
    "agent-workspace": {
      "type": "stdio",
      "command": "ssh",
      "args": [
        "-o", "StrictHostKeyChecking=no",
        "-T",
        "vokov@192.168.3.234",
        "agent-workspace", "mcp", "--headless"
      ]
    }
  }
}
```
---
### tsconfig.json
**Розмір:** 713 байт
```json
{
  "include": [
    "src/**/*.d.ts",
    "src/**/*.ts",
    "src/**/*.tsx",
    "vite.config.ts",
    "eslint.config.js"
  ],
  "compilerOptions": {
    "target": "ES2022",
    "jsx": "react-jsx",
    "module": "ESNext",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "types": ["vite/client"],

    /* Bundler mode */
    "moduleResolution": "Bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": false,
    "noEmit": true,

    /* Linting */
    "skipLibCheck": true,
    "strict": true,
    "noUnusedLocals": false,
    "noUnusedParameters": false,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedSideEffectImports": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```
---
### MASTER-CONTEXT.md
**Розмір:** 10,299 байт
```text
# 🎯 AI-DRAKON — Master Context

Останнє оновлення: 2026-06-30 05:45 (EEST)

## 📦 Проект
- **Що це:** Платформа для розробки ПЗ на основі візуальних схем ДРАКОН з інтеграцією ШІ-агентів. Користувач описує алгоритм природною мовою → LLM генерує ДРАКОН-схему (JSON) → схема редагується у графічному редакторі та компілюється в робочий код.
- **Мета:** Створити інтегроване середовище, де ШІ допомагає перетворювати вимоги у візуальні алгоритми, які компілюються у браузері (JS/Lua) та надійно зберігаються у GitHub репозиторії користувача.
- **Стек:** 
  * **Frontend:** React, Vite, TypeScript, Tailwind CSS, TanStack Router (деплой на Cloudflare Pages з `.lovable/src/`).
  * **Gateway:** Cloudflare Worker (`drakon-antigravity-worker`) для авторизації та проксіювання запитів.
  * **Backend & Auth:** Appwrite Cloud (база даних, сесії користувачів).
  * **Агенти (Appwrite Functions):** Docs-Agent (аналіз вимог/docs), Architect-Agent (проектування solution.json), drakon-codegen (генерація схем), deterministic-engine (детерміноване виконання пайплайнів).
  * **Рантайм & Код:** FastAPI мікросервіси на сервері розробки (порти 8765, 8766, 8767), клієнтські збірки `drakontechgen.js` та `drakongen.js`.
  * **Сховище:** MinIO S3 (бакети для діаграм та логів).

---

## 🏗 Архітектурні рішення

| Рішення | Чому прийнято | Альтернативи |
|---|---|---|
| **Appwrite Student Plan** | Надає готові інструменти Auth, DB та Serverless функції для запуску ШІ-агентів (Docs/Architect). | Традиційні хмарні функції (AWS Lambda), які складніше адмініструвати та конфігурувати. |
| **Cloudflare Workers** | Забезпечує миттєву глобальну маршрутизацію, підпис S3-запитів до MinIO та обхід 15-хвилинного ліміту Appwrite JWT. | Маршрутизація всередині функцій Appwrite, що збільшило б затримку через cold starts. |
| **GitNexus** | Використовується як семантичний граф коду для розрахунку blast radius змін перед редагуванням та аналізу зв'язків. | Стандартний текстовий grep, який не має контексту структури коду та викликів функцій. |
| **MemPalace** | Семантична пам'ять (векторна база ChromaDB) для збереження логів сесій, щоденників (diaries) та контексту розробки. | Реляційні бази даних (Postgres/S3), які не підтримують семантичний пошук та буст валідності запитів. |

---

## 🤖 Флот агентів та активні вузли

> [!IMPORTANT]
> **Поточний режим розробки (червень 2026):**
> Розробка координується між Orange Pi PC2 (Alpha) та Raspberry Pi 3B (Beta).
> 1. **OrangePi PC2** (local session node, `192.168.3.161`) — локальна сесія та оркестрація.
> 2. **rpi3b** (Raspberry Pi 3B Dev Server, `192.168.3.234` / `192.168.3.184` для служб) — хостинг GitNexus та локальних допоміжних інструментів, робоча копія синхронізована.

| Агент | IP | Роль | Статус / Поточна задача |
|---|---|---|---|
| **Claude (OrangePi)** | 192.168.3.161 | Оркестратор сесій, планувальник та виконавець (Alpha) | ✅ **Active** (виконує Phase 1 & Phase 2 плану інтеграції). |
| **AGY rpi3b** | 192.168.3.234 | Виконавець та Frontend/UI спеціаліст (Beta) | ⏸️ **Pending** (очікує на виконання завдання TASK-V3-P2-B1). |
| **AGY2** | 192.168.3.30 | Первинний виконавець коду (Windows) | ⏸️ **Inactive** (тимчасово не використовується). |
| **AGY3** | 192.168.3.204 | Резервний виконавець (планшет) | ⏸️ **Inactive** (тимчасово не використовується). |
| **AGY phone** | 192.168.3.195 | Тестування та швидкі зміни (телефон) | ⏸️ **Inactive** (тимчасово не використовується). |

---

## 🔌 Інфраструктурні MCP-сервери та можливості rpi3b

### 🛠️ Можливості вузла rpi3b (dev-сервер):
- **Служби та Бази Даних:** Хостинг векторної БД MemPalace (ChromaDB) на порту `49374` та Code Intelligence бази GitNexus на порту `4747`.
- **Backend-сервіси:** Усі FastAPI мікросервіси (`architect-agent` на порту `8766`, `drakon-agent` на порту `8765`, `docs-agent` на порту `8767`) перевірені та повністю працездатні.
- **Хмарні функції:** `deterministic-engine` успішно скомпільований та розгорнутий як Appwrite Function.

### 🔌 Доступні MCP-сервери (Model Context Protocol):
- **GitNexus MCP (`gitnexus`):** Повний аналіз зв'язків у коді, визначення blast radius змін (`impact`), семантичний пошук та виявлення регресій (`detect_changes`).
- **MemPalace MCP (`mempalace`):** Збереження та пошук контексту розробки, ведення та читання щоденників агентів (`diary_write`/`diary_read`), керування фактами.
- **NotebookLM MCP (`notebooklm`):** Створення та аналіз блокнотів, робота з великими обсягами документації.

---

## 📊 Поточний статус
- **Фаза:** Інтеграція детермінованого рушія (Phase 1) завершена та протестована. Завдання `TASK-V3-P2-B1` (PlayPipe та N8N push FastAPI route migration to Appwrite functions) також повністю реалізовано у кодовій базі.
- **Готовність:** ~99%. Усі агенти на dev-сервері успішно перезапущені та здорові після виправлення помилки імпорту `drakon_shared` у `architect-agent`.
- **Останній коміт:** `95559a94 fix(architect-agent): resolve drakon_shared ModuleNotFoundError in sys.path`.
- **Активні гілки:** `main` (синхронізовано з RPi 3B).

---

## 🧪 Протокол тестування (наступний крок)
1. **Сценарій 1:** Створення проекту та перевірка графа знань (TASK-DRK-21). Перевірка автоматичної ініціалізації та пушу `.understand-anything/knowledge-graph.json` на GitHub.
2. **Сценарій 2:** Робота в Agent Studio, EVIDENCE Panel та Runtime (TASK-DRK-20/22). Перевірка гарячих клавіш Ctrl+S, аналізу впливу в EVIDENCE панелі та детермінованого виконання через `usePipelineExecution` при `VITE_USE_DETERMINISTIC=true`.
3. **Сценарій 3:** Декомпозиція додатку через PlayPipe (UI-3.1/3.2). Перевірка ШІ-генерації графів компонентів та моніторингу статусів збірки через SSE.
4. **Сценарій 4:** Дизайн воркфлоу n8n та Deploy (UI-4.1/4.2). Перевірка інтерактивного налаштування параметрів n8n-вузлів у сидебарі та пушу воркфлоу на сервер.

---

## 🚀 Наступні кроки (пріоритезовані)
1. Провести повне ручне тестування інтерфейсу згідно з плейбуком (`manual-testing-playbook.md`).
2. Розробити E2E тести для 4-Gate Control Plane перевірок (Safety, Policy, Confidence, Cost).
3. Інтегрувати NotebookLM API у Archivist AI інтерфейс для автоматичної побудови звітів та аудіо-подкастів.

---

## ⚠️ Відкриті питання
- Надійність механізму silent-refresh для JWT-сесій Appwrite в умовах нестабільного з'єднання.
- Оптимізація обробки SSE-потоків у Cloudflare Worker при високих навантаженнях.

---

## 🔗 Ключові файли
- **CONTEXT.md:** `/home/vokov/workspace/ai-drakon-scaffolder/CONTEXT.md`
- **Playbook:** `/home/vokov/workspace/ai-drakon-scaffolder/development/plans/2026-06-27-manual-testing-playbook.md`
- **Harness Spec:** `/home/vokov/workspace/ai-drakon-scaffolder/src/lib/harness/harness-spec.ts`

---

## 🔄 Як використовувати цей файл

### В новій сесії зі мною:
```
Привіт! Продовжуємо AI-DRAKON.

[Встав вміст MASTER-CONTEXT.md]

Зараз: [що саме робимо]
Питання: [конкретне питання]
```

## 🔗 Репозиторій
- **GitHub:** https://github.com/maxfraieho/ai-drakon-scaffolder
- **Deployed:** https://ai-drakon-scaffolder.pages.dev
```
---
### vite.config.ts
**Розмір:** 824 байт
```typescript
// @lovable.dev/vite-tanstack-config already includes the following — do NOT add them manually
// or the app will break with duplicate plugins:
//   - tanstackStart, viteReact, tailwindcss, tsConfigPaths, cloudflare (build-only),
//     componentTagger (dev-only), VITE_* env injection, @ path alias, React/TanStack dedupe,
//     error logger plugins, and sandbox detection (port/host/strictPort).
// You can pass additional config via defineConfig({ vite: { ... } }) if needed.
import { defineConfig } from "@lovable.dev/vite-tanstack-config";

// Redirect TanStack Start's bundled server entry to src/server.ts (our SSR error wrapper).
// @cloudflare/vite-plugin builds from this — wrangler.jsonc main alone is insufficient.
export default defineConfig({
  tanstackStart: {
    server: { entry: "server" },
  },
});

```
---
### update_plan.py
**Розмір:** 1,958 байт
```python
import re

p = "specs/003-astryx-remediation/plan.md"
s = open(p, encoding="utf-8").read()

old1 = "- **T-321: Migrate `LandingPage` to Astryx (or explicitly scope it out)** — `src/pages/LandingPage.tsx` — the logged-out `/` is fully legacy/named-color; either migrate to Astryx tokens or record an explicit decision that the public marketing page stays on a separate design. Acceptance: decision documented; if migrated, no named colors remain and it themes correctly."
new1 = "- **T-321: DECISION (operator, 2026-08-19): LandingPage stays a SEPARATE marketing design, NOT migrated to Astryx.** `src/pages/LandingPage.tsx` — do not touch its token system. Acceptance: no Astryx-migration edits to LandingPage.tsx in this plan; confirmed out of scope."
assert old1 in s, "T-321 not found"
s = s.replace(old1, new1)

old2 = "- **T-324: Retire or gate the `astryx_shell` flag** — `WorkspaceShell.tsx:85-93, 167` — with Astryx now the target, decide whether to remove the legacy header/sidebar branches (`:397-634`, `:707-717`) entirely or keep behind the flag for rollback. If removing, delete dead legacy nav config paths. Acceptance: decision recorded; if removed, `grep astryx_shell` shows only intentional references; bundle no longer ships both header implementations."
new2 = "- **T-324: DECISION (operator, 2026-08-19): RETIRE the `astryx_shell` flag COMPLETELY.** `WorkspaceShell.tsx:85-93, 167` — remove `isAstryxShellEnabled()`, the flag, and ALL legacy header/sidebar branches (`:397-634`, `:707-717`) — Astryx becomes the only shell, unconditionally. Delete dead legacy nav config if now orphaned (verify via GitNexus impact() before deleting). Acceptance: `grep -rn astryx_shell src/` returns nothing; `grep -rn astryxShellEnabled src/` returns nothing; single unconditional Astryx shell renders; vitest+build green."
assert old2 in s, "T-324 not found"
s = s.replace(old2, new2)

open(p, "w", encoding="utf-8").write(s)
print("OK")
```
---
### .prettierrc
**Розмір:** 90 байт | **Прихований файл**
```text
{
  "printWidth": 100,
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all"
}
```
---
### TASKS.md
**Розмір:** 6,835 байт
```text
## [x] TASK-V2-03

**"DRAKON for Kids" — інтерактивний туторіал**

### Проблема
Потрібно створити 3-хвилинну гру-онбординг для ознайомлення з DRAKON.

### Файли для зміни
`src/routes/tutorial.tsx` (новий файл)
`src/components/tutorial/TutorialGame.tsx` (новий файл)
`src/components/workspace/WorkspaceShell.tsx` (додати лінк на туторіал)
**УВАГА:** Аналіз `WorkspaceShell` показав CRITICAL impact. Обережно модифікувати навігацію, щоб не зламати інші роути.

### Що зробити

1. **Туторіал (TutorialGame)**:
   Створити інтерактивний компонент (міні-гра) з 5 рівнями:
   - Рівень 1: "Це Початок" → розміщення вузла "Start"
   - Рівень 2: "Це Дія (Action)" → з'єднання двох дій
   - Рівень 3: "Це Розвилка (if/else)" → створення гілки
   - Рівень 4: "Це Цикл (for/while)" → створення петлі
   - Рівень 5: Скласти алгоритм "Заварити чай" → перегляд згенерованого коду
   
2. **Сторінка туторіалу**:
   Підключити `TutorialGame` до `src/routes/tutorial.tsx` через `createFileRoute('/tutorial')`.

3. **Навігація**:
   Додати кнопку "🕹️ Tutorial" у Sidebar (`WorkspaceShell.tsx`).

### Верифікація
```bash
npm run build && echo OK
```
Переконатися, що меню навігації не зламано.

### Деплой
Зміни комітяться та пушаться в GitHub.

### Коміт
```
feat(tutorial): add drakon for kids interactive tutorial (TASK-V2-03)
```

### Diary
```
SESSION:2026-06-30|TASK-V2-03:tutorial-game|commit:<hash>|feat:added-interactive-tutorial|★★★
```

### !!IMPORTANT!! Де запускати
1. ЛОКАЛЬНО на AGY (Termux на 192.168.3.234): `cd ~/workspace/ai-drakon-scaffolder && git pull`
2. Імплементуй файли.
3. Запусти `npm run build` для оновлення роутів.
4. git commit + push від AGY.

## [x] TASK-TEST-SPRINT-2

**UI Testing using Windows Chrome (MCP chrome-win)**

### Проблема
Потрібно протестувати всі внесені зміни (Sprint 1 та 2) на ноутбуці з Windows через браузер. 

### Де запускати
AGY на RPi3B (192.168.3.234)

### Що зробити
1. Використай MCP `chrome-win` (якщо налаштований), який дозволяє підключитися до Chrome на Windows-ноутбуці по локальній мережі (або використовуй інший доступний MCP/браузер, що є на RPi3B для віддаленого тестування).
2. Відкрий локальну версію або задеплоєний сайт (наприклад, http://localhost:5173 або Cloudflare URL).
3. Протестуй наступний флоу:
   - Відкрити `/magic` (Magic Demo) і перевірити генерацію.
   - Відкрити `/templates` (Gallery) і створити проект з шаблону.
   - Відкрити редактор і натиснути "Поділитись", після чого відкрити нову вкладку з лінком `/s/<short_id>` і перевірити, чи завантажилась Read-only схема.
   - Перевірити відображення "Review Changes overlay" (в ручному режимі або симулювавши diff, якщо є можливість).
   - Запустити щойно створений `TutorialGame` (TASK-V2-03) і пройти його.
4. Якщо виявиш баги — зафіксуй їх у файл `development/findings/TEST_BUGS.md`.

### Коміт
```
chore(test): document testing results for Sprint 2 via MCP
```

## [x] TASK-V2-06

**PWA with Voice & Offline**

### Що зробити
1. `manifest.json` + Service Worker (використати Vite PWA).
2. Web Speech API для voice input.
3. IndexedDB для offline storage IR.
4. Push notifications.

### Виконавець
Claude (OrangePi)

### Де запускати
Claude IDE

## [x] TASK-V2-07

**Time Travel for Diagrams**

### Що зробити
1. Авто-коміт `.drakon.json` файлів кожні 30с під час редагування (використати debounce).
2. UI: Timeline компонент знизу canvas (`src/components/drakon/DiagramTimeline.tsx`).
3. Diff-view між commits.
4. "Restore" → повертає до попередньої версії (оновлює поточний файл).

### Виконавець
Claude (OrangePi)

### Де запускати
Claude IDE

## [x] TASK-V2-08

**Pitch Mode Presentation**

### Що зробити
1. Route `/pitch/$diagramId`
2. Fullscreen mode + ESC для виходу
3. Анімація виконання (таймер/шлях по вузлах)
4. SpeechSynthesis API для AI-коментарів (коментар до кожного вузла)

### Виконавець
Claude (OrangePi) - In progress

## [x] TASK-V2-09a

**Realtime Multi-user: Backend Infra**

### Що зробити
1. Налаштувати Cloudflare Durable Objects (`RoomDO`) у `cloudflare-worker/`.
2. Реалізувати WebSocket endpoints для підключення до `RoomDO`.
3. Broadcast повідомлень (курсори, зміни) між підключеними клієнтами.

### Виконавець
Claude (OrangePi) - Backend / Infra

---

## [x] TASK-V2-09b

**Realtime Multi-user: Sync & OT**

### Що зробити
1. Інтегрувати `Yjs` (чи OT) для синхронізації стану Drakon IR.
2. Прив'язати Yjs до існуючого `DrakonEditor.tsx` (onEdit/onChange).

### Виконавець
Claude (OrangePi) - React

---

## [x] TASK-V2-09c

**Realtime Multi-user: Cursors & UI**

### Що зробити
1. Відображення `Cursor presence` інших користувачів на canvas.
2. Система "Comments" у `EVIDENCE drawer` (залишати нотатки на вузлах).

### Виконавець
Claude (OrangePi) - React UI

## [x] TASK-V2-10

**Community Gallery**

### Що зробити
1. Сторінка `/gallery` з карточками публічних схем.
2. API для лайків (`Like` button).
3. Пошук і фільтрація за тегами.

### Виконавець
Claude (OrangePi) - Orchestrator
```
---
### CLAUDE.md
**Розмір:** 4,123 байт
```text
<

<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **ai-drakon-scaffolder** (5255 symbols, 11118 relationships, 300 execution flows). Use the GitNexus MCP tools to understand code, assess impact, and navigate safely.

> Index stale? Run `node .gitnexus/run.cjs analyze` from the project root — it auto-selects an available runner. No `.gitnexus/run.cjs` yet? `npx gitnexus analyze` (npm 11 crash → `npm i -g gitnexus`; #1939).

## Always Do

- **MUST run impact analysis before editing any symbol.** Before modifying a function, class, or method, run `impact({target: "symbolName", direction: "upstream"})` and report the blast radius (direct callers, affected processes, risk level) to the user.
- **MUST run `detect_changes()` before committing** to verify your changes only affect expected symbols and execution flows. For regression review, compare against the default branch: `detect_changes({scope: "compare", base_ref: "main"})`.
- **MUST warn the user** if impact analysis returns HIGH or CRITICAL risk before proceeding with edits.
- When exploring unfamiliar code, use `query({search_query: "concept"})` to find execution flows instead of grepping. It returns process-grouped results ranked by relevance.
- When you need full context on a specific symbol — callers, callees, which execution flows it participates in — use `context({name: "symbolName"})`.
- For security review, `explain({target: "fileOrSymbol"})` lists taint findings (source→sink flows; needs `analyze --pdg`).

## Never Do

- NEVER edit a function, class, or method without first running `impact` on it.
- NEVER ignore HIGH or CRITICAL risk warnings from impact analysis.
- NEVER rename symbols with find-and-replace — use `rename` which understands the call graph.
- NEVER commit changes without running `detect_changes()` to check affected scope.

## Resources

| Resource | Use for |
|----------|---------|
| `gitnexus://repo/ai-drakon-scaffolder/context` | Codebase overview, check index freshness |
| `gitnexus://repo/ai-drakon-scaffolder/clusters` | All functional areas |
| `gitnexus://repo/ai-drakon-scaffolder/processes` | All execution flows |
| `gitnexus://repo/ai-drakon-scaffolder/process/{name}` | Step-by-step execution trace |

## CLI

| Task | Read this skill file |
|------|---------------------|
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->

# Astryx UI Framework Guidelines

This project uses the **Astryx Design System** (Meta/Facebook agent-ready standard).

- **CSS Tokens:** Import `@/styles/astryx.css` with `[data-astryx-theme="astryx"]` / `[data-astryx-theme="dark"]`.
- **Layout Shell:** Use `WorkspaceShell` with `AstryxHeader` and `AstryxSideNav`.
- **Buttons & Badges:** Use `astryx-button` (`primary`, `ghost`, `sm`, `md`) and `astryx-badge` (`primary`, `success`).
- **Semantic Selectors:** Always include `data-variant`, `data-size`, and `data-testid` attributes on new components to preserve agent-readiness.

# NotebookLM & GitNexus Copilot Rule

For complex refactoring, multi-file feature development, or architectural reviews:
- **MUST activate the `notebooklm-gitnexus-copilot` skill** to offload codebase context and execution flow analysis.
- Generate project PDF via `/home/vokov/resume/run_md_service.sh --batch --source <path> --output <pdf_path> --structure-only`.
- Initialize a NotebookLM notebook (`notebooks_create`), attach PDF and GitNexus graph link (`gitnexus://repo/...`), and consult the built-in NotebookLM agent (`chat_ask`) for developer recommendations.
```
---
### pnpm-workspace.yaml
**Розмір:** 474 байт
```yaml
packages:
  - 'services/*'
  - 'packages/harness-contract'
  - 'packages/policy-engine'
  - 'packages/storage'
  - 'packages/tenancy'
  - 'cloudflare-worker'
onlyBuiltDependencies:
  - '@google/genai'
  - '@mongodb-js/zstd'
  - core-js-pure
  - esbuild
  - node-liblzma
  - protobufjs
  - workerd
nodeLinker: hoisted
allowBuilds:
  '@google/genai': true
  '@mongodb-js/zstd': true
  core-js-pure: true
  esbuild: true
  node-liblzma: true
  protobufjs: true
  workerd: true
```
---
### .gitnexusignore
**Розмір:** 168 байт | **Прихований файл**
```text
/.lovable/
/services/
/public/
/import/
/node_modules/
/dist/
/development/
/scratch/
*.png
*.jpg
*.jpeg
*.gif
*.svg
*.ico
*.woff
*.woff2
*.ttf
*.eot
*.mp3
*.mp4
*.wav
```
---
### project.json
**Розмір:** 71 байт
```json
{
  "schemaVersion": 1,
  "template": "tanstack_start_ts_2026-05-06"
}
```
---
### .env.example
**Розмір:** 816 байт | **Прихований файл**
```text
# AI-DRAKON environment variables
# Copy to .env and fill in real values

VITE_WORKER_URL=https://drakon-antigravity-worker.maxfraieho.workers.dev

# MCP API key (from Cloudflare Worker Dashboard -> Settings -> Variables and Secrets)
DRAKON_MCP_API_KEY=your-mcp-api-key-here

# OpenDesign (local design server — http://192.168.3.184:7459)
VITE_OPENDESIGN_URL=http://192.168.3.184:7459
VITE_OPENDESIGN_TOKEN=your-opendesign-token-here

# Cloudflare
CF_ACCOUNT_ID=your-account-id

# Garden Gateway Owner Bearer Token
GARDEN_OWNER_TOKEN=


# Appwrite Cloud (projects collection)
VITE_APPWRITE_DATABASE_ID=your-database-id
VITE_APPWRITE_PROJECTS_COLLECTION_ID=your-projects-collection-id

# GitHub OAuth credentials
GITHUB_APP_CLIENT_ID=your-github-app-client-id
GITHUB_APP_CLIENT_SECRET=your-github-app-client-secret
```
---
### skills-lock.json
**Розмір:** 3,290 байт
```json
{
  "version": 1,
  "skills": {
    "accessibility": {
      "source": "addyosmani/web-quality-skills",
      "sourceType": "autoskills-registry",
      "computedHash": "bffe3d08cfe92ebad63699f74ce29e35c19850ebfbf474c1463183cfe34d6a09"
    },
    "bash-defensive-patterns": {
      "source": "wshobson/agents",
      "sourceType": "autoskills-registry",
      "computedHash": "1f566c2d9c3b50a784b05d08f6b08ebfeb31f038e4d4173f2d488484edb058a6"
    },
    "caveman": {
      "source": "JuliusBrussee/caveman",
      "sourceType": "github",
      "skillPath": "skills/caveman/SKILL.md",
      "computedHash": "48646eeec87b27067502d8bd450484faf08af588df783706b1571ee72f2d918c"
    },
    "cloudflare": {
      "source": "cloudflare/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "ed01e97370f2c5060338ebef9189ac5f7652addf325e1ec4b9b30ed9653122c2"
    },
    "cloudflare-deploy": {
      "source": "openai/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "a0e0265fb534369d95944a58ab25159b7838f62abdcd86afa2266d69b3309561"
    },
    "frontend-design": {
      "source": "anthropics/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "82fb11a63fb1e35ee2469516ed02d54695f783115b1540c0e783197af4240a3a"
    },
    "migrate-to-vinext": {
      "source": "cloudflare/vinext",
      "sourceType": "autoskills-registry",
      "computedHash": "c27a89761c37acad8c7a9f2655ac26d87f06d8b8178e762a826150c4598d500b"
    },
    "nodejs-backend-patterns": {
      "source": "wshobson/agents",
      "sourceType": "autoskills-registry",
      "computedHash": "710a5e6f83c46e8f6c43356df55c143a7375c4414559a581654ce51709138c55"
    },
    "nodejs-best-practices": {
      "source": "sickn33/antigravity-awesome-skills",
      "sourceType": "autoskills-registry",
      "computedHash": "7361ab02fb6b09913e3bdd9cf61c629ed6c17de9485e6a781054e5d437ccfc29"
    },
    "seo": {
      "source": "addyosmani/web-quality-skills",
      "sourceType": "autoskills-registry",
      "computedHash": "c184da724d1c61ad077f27418ea8e7e88fd54bcdf98165e18be7e4681cbd5e20"
    },
    "shadcn": {
      "source": "shadcn/ui",
      "sourceType": "autoskills-registry",
      "computedHash": "3e8ca56eb3af0f18b9cca3ae002f2b52f5dd23bceb286dd7403e18ae2fb38d08"
    },
    "typescript-advanced-types": {
      "source": "wshobson/agents",
      "sourceType": "autoskills-registry",
      "computedHash": "5ca0e177c6aaaba1889255691224daafdb7d71f317cc70bede1590d3907ded42"
    },
    "vite": {
      "source": "antfu/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "e0b52fe3ffea533e1e543ac8a8a20fccca3beed9f8bdc31a0934fe9f554439e8"
    },
    "web-perf": {
      "source": "cloudflare/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "02a46c6d1c10070034f6030f2e208bb306b14b04e535d3990ca4310b907e91a5"
    },
    "workers-best-practices": {
      "source": "cloudflare/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "9661260d852b07de738dd870fc92606b2a44c091b0e5c0df785ae097c26dc382"
    },
    "wrangler": {
      "source": "cloudflare/skills",
      "sourceType": "autoskills-registry",
      "computedHash": "d9a05896e7ef591d4c499436ce0a53c510800832de30de866b2c2999efe3f622"
    }
  }
}
```
---
### turbo.json
**Розмір:** 284 байт
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "test": {
      "dependsOn": ["^build"]
    },
    "lint": {},
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```
---
### .mempalace.json
**Розмір:** 305 байт | **Прихований файл**
```json
{
  "wing": "ai-drakon",
  "index": ["src/**/*.{ts,tsx}", "services/**/*.py", "docs/**/*.md", "development/TASKS.md", "development/SYNC_METHODOLOGY.md", "HANDOFF.md", "package.json", "MASTER-CONTEXT.md"],
  "exclude": [".env*", "node_modules/", "*.lock", "dist/", ".lovable/"],
  "chunk_by": "function"
}
```
---
### .prettierignore
**Розмір:** 92 байт | **Прихований файл**
```text
node_modules
dist
.output
.vinxi
pnpm-lock.yaml
package-lock.json
bun.lock
routeTree.gen.ts
```
---
### eslint.config.js
**Розмір:** 1,250 байт
```javascript
import js from "@eslint/js";
import eslintPluginPrettier from "eslint-plugin-prettier/recommended";
import globals from "globals";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";
import tseslint from "typescript-eslint";

export default tseslint.config(
  { ignores: ["dist", ".output", ".vinxi"] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended],
    files: ["**/*.{ts,tsx}"],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
    },
    plugins: {
      "react-hooks": reactHooks,
      "react-refresh": reactRefresh,
    },
    rules: {
      ...reactHooks.configs.recommended.rules,
      "no-restricted-imports": [
        "error",
        {
          paths: [
            {
              name: "server-only",
              message:
                "TanStack Start does not use the Next.js `server-only` package. Rename the module to `*.server.ts` or mark it with `@tanstack/react-start/server-only`.",
            },
          ],
        },
      ],
      "react-refresh/only-export-components": ["warn", { allowConstantExport: true }],
      "@typescript-eslint/no-unused-vars": "off",
    },
  },
  eslintPluginPrettier,
);
```
---
### DEPLOY_CLOUDFLARE_PAGES.md
**Розмір:** 1 байт
```text
#
```
---
### README.md
**Розмір:** 1,724 байт
```text
# ai-drakon-scaffolder — SDD Workflow

Цей проєкт використовує Spec-Driven Development (SDD). Правила — у `.specify/constitution.md`, процедура — у `docs/for-agents/sdd-development-methodology.md`.

## Швидкий старт

```bash
git config core.hooksPath .githooks   # якщо ще не виконано (copier робить це автоматично)
chmod +x bin/sdd_verify.sh .githooks/pre-commit scripts/sdd_llm_judge.py
```

Заповни `~/.ai-drakon-scaffolder-secrets/sdd_judge.env` (поза git!) якщо плануєш увімкнути LLM-арбітра:

```
SDD_JUDGE_URL=<openai-compatible endpoint>
SDD_JUDGE_KEY=<bearer token>
SDD_JUDGE_MODEL=<model/slot name>
```



## Команди

Дивись `.claude/commands/sdd/`, `.codex/prompts/`, `.agents/skills/sdd-*` — три різні "двері" до одної й тієї ж методології, під різних агентів (Claude Code / Codex CLI / AGY). Деталі — `docs/for-agents/sdd-development-methodology.md`.

## Оновлення з шаблону

Цей проєкт згенеровано з `sdd-universal-template` через Copier. Щоб підтягнути оновлення шаблону:

```bash
uvx copier update --trust
```

Твій `.specify/constitution.md`, `.specify/feature.json`, `AGENTS.md` захищені `_skip_if_exists` — Copier їх не перезапише.

## Brownfield (існуючий проєкт)?

Якщо це не новий проєкт, а ретрофіт SDD на вже написаний код — читай `docs/brownfield-migration-guide.md` ПЕРЕД тим як писати перший `spec.md`.
```
---
### components.json
**Розмір:** 443 байт
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "css": "src/styles.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "lucide",
  "rtl": false,
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "registries": {}
}
```
---
### package.json
**Розмір:** 3,929 байт
```json
{
  "name": "ai-drakon-scaffolder",
  "private": true,
  "type": "module",
  "sideEffects": false,
  "scripts": {
    "dev": "vite dev",
    "build": "vite build && node scripts/prepare-cloudflare-pages.mjs && node scripts/prepare-cloudflare-functions.mjs",
    "build:dev": "vite build --mode development",
    "build:pages": "npm run build",
    "prepare:pages-dist": "node scripts/prepare-cloudflare-pages.mjs",
    "prepare:pages-functions": "node scripts/prepare-cloudflare-functions.mjs",
    "dist-check": "npm run build",
    "preview": "vite preview",
    "test": "vitest run",
    "lint": "eslint .",
    "format": "prettier --write .",
    "analyze:codebase": "node scripts/analyzer/index.ts --projectRoot . --out cloudflare-worker/generated-analysis-cache.js",
    "deploy:pages": "wrangler pages deploy dist --functions functions"
  },
  "dependencies": {
    "@ai-drakon/harness-contract": "workspace:*",
    "@hookform/resolvers": "^5.2.2",
    "@monaco-editor/react": "^4.7.0",
    "@radix-ui/react-accordion": "^1.2.12",
    "@radix-ui/react-alert-dialog": "^1.1.15",
    "@radix-ui/react-aspect-ratio": "^1.1.8",
    "@radix-ui/react-avatar": "^1.1.11",
    "@radix-ui/react-checkbox": "^1.3.3",
    "@radix-ui/react-collapsible": "^1.1.12",
    "@radix-ui/react-context-menu": "^2.2.16",
    "@radix-ui/react-dialog": "^1.1.15",
    "@radix-ui/react-dropdown-menu": "^2.1.16",
    "@radix-ui/react-hover-card": "^1.1.15",
    "@radix-ui/react-label": "^2.1.8",
    "@radix-ui/react-menubar": "^1.1.16",
    "@radix-ui/react-navigation-menu": "^1.2.14",
    "@radix-ui/react-popover": "^1.1.15",
    "@radix-ui/react-progress": "^1.1.8",
    "@radix-ui/react-radio-group": "^1.3.8",
    "@radix-ui/react-scroll-area": "^1.2.10",
    "@radix-ui/react-select": "^2.2.6",
    "@radix-ui/react-separator": "^1.1.8",
    "@radix-ui/react-slider": "^1.3.6",
    "@radix-ui/react-slot": "^1.2.4",
    "@radix-ui/react-switch": "^1.2.6",
    "@radix-ui/react-tabs": "^1.1.13",
    "@radix-ui/react-toggle": "^1.1.10",
    "@radix-ui/react-toggle-group": "^1.1.11",
    "@radix-ui/react-tooltip": "^1.2.8",
    "@tailwindcss/vite": "^4.2.1",
    "@tanstack/react-query": "^5.83.0",
    "@tanstack/react-router": "^1.168.25",
    "@tanstack/react-start": "^1.167.50",
    "@tanstack/router-plugin": "^1.167.28",
    "@xyflow/react": "^12.6.4",
    "appwrite": "^25.2.0",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.1.1",
    "date-fns": "^4.1.0",
    "embla-carousel-react": "^8.6.0",
    "input-otp": "^1.4.2",
    "lucide-react": "^0.575.0",
    "nitro": "3.0.260603-beta",
    "react": "^19.2.0",
    "react-day-picker": "^9.14.0",
    "react-dom": "^19.2.0",
    "react-hook-form": "^7.71.2",
    "react-markdown": "^10.1.0",
    "react-resizable-panels": "^4.6.5",
    "react-router-dom": "6",
    "recharts": "^2.15.4",
    "remark-gfm": "^4.0.1",
    "sonner": "^2.0.7",
    "tailwind-merge": "^3.5.0",
    "tailwindcss": "^4.2.1",
    "tw-animate-css": "^1.3.4",
    "vaul": "^1.1.2",
    "vite-tsconfig-paths": "^6.0.2",
    "y-webrtc": "^10.3.0",
    "y-websocket": "^3.0.0",
    "yjs": "^13.6.31",
    "zod": "^3.24.2",
    "zustand": "^5.0.13"
  },
  "devDependencies": {
    "@cloudflare/vite-plugin": "^1.36.3",
    "@eslint/js": "^9.32.0",
    "@lovable.dev/vite-tanstack-config": "2.6.2",
    "@types/node": "^22.16.5",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@vitejs/plugin-react": "^5.0.4",
    "eslint": "^9.32.0",
    "eslint-config-prettier": "^10.1.1",
    "eslint-plugin-prettier": "^5.2.6",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.20",
    "globals": "^15.15.0",
    "lru-cache": "^11.5.1",
    "prettier": "^3.7.3",
    "ts-morph": "^28.0.0",
    "typescript": "^5.8.3",
    "typescript-eslint": "^8.56.1",
    "vite": "^7.3.1",
    "vitest": "^4.1.5",
    "wrangler": "^4.90.0"
  }
}
```
---
### AGENTS.md
**Розмір:** 13,172 байт
```text
# AI-DRAKON Platform — Agent & Developer Guide

## Project Overview

AI-DRAKON is a platform for DRAKON visual programming: creating, editing, and generating flowchart-based diagrams from natural language or code. The stack is:

- **Frontend**: React + TanStack Router, deployed on Cloudflare Pages
- **Backend logic**: Cloudflare Worker (`drakon-antigravity-worker`) — all authenticated API calls go through it
- **AI functions**: Appwrite Functions (node-22 / python-3.12) on `fra.cloud.appwrite.io`
- **Auth**: Appwrite JWT — stored in `localStorage` as `jwt`

---

## Feature: DRAKON Code Generation (`drakon-codegen`)

### What it does

Generates a valid `.drakon` JSON flowchart from a natural-language function description via LLM. The result can be imported into **DrakonTech Desktop** to produce executable code in the chosen language.

### Supported languages

| Value | Label |
|-------|-------|
| `JS2604` | JavaScript |
| `Lua2604` | Lua |
| `Clj2604` | Clojure |

To add a language, add an entry to `LANGUAGES` in `src/pages/CodegenPage.tsx`.

### Architecture

```
UI (/codegen)
  └─ src/pages/CodegenPage.tsx
       └─ src/lib/codegen/codegenApi.ts
            └─ POST /v1/codegen  →  CF Worker: handleDrakonCodegen()
                                          └─ Appwrite Function: drakon-codegen
                                               └─ LLM (NIM / llm-gateway)
            └─ GET /v1/codegen-status?execution_id=...  →  CF Worker: handleCodegenStatus()
```

### Request / Response

**POST `/v1/codegen`** (requires `Authorization: Bearer <jwt>`)

```json
{
  "description": "Calculate factorial recursively",
  "functionName": "factorial",
  "language": "JS2604",
  "params": "n"
}
```

Response: `{ "execution_id": "...", "status": "accepted" }`

**GET `/v1/codegen-status?execution_id=<id>`**

Response when completed:
```json
{
  "status": "completed",
  "output": {
    "success": true,
    "drakon_json": { "type": "drakon", "items": { ... }, "keywords": {...}, "params": "n" },
    "language": "JS2604",
    "functionName": "factorial"
  }
}
```

### Key files

| File | Purpose |
|------|---------|
| `services/drakon-codegen/src/main.ts` | Appwrite Function — LLM call, JSON extraction, validation |
| `src/pages/CodegenPage.tsx` | React form UI + pseudocode preview |
| `src/routes/codegen.tsx` | TanStack Router file route (`/codegen`) |
| `src/lib/codegen/codegenApi.ts` | API client with async polling |
| `cloudflare-worker/worker-mcp-drakon.js` | CF Worker handlers (`:3363` `handleDrakonCodegen`, `:3424` `handleCodegenStatus`) |
| `public/drakongen.js` | Client-side DRAKON → pseudocode (loaded at runtime) |
| `public/drakontechgen.js` | Client-side DRAKON tech generator (loaded at runtime) |

### Appwrite Function config

| Field | Value |
|-------|-------|
| Function ID | `6a33b6050037a2fff34e` |
| Runtime | `node-22` |
| Entrypoint | `dist/main.js` |
| Build commands | `npm install && npm run build` |
| Timeout | 120 s |
| Provider root | `services/drakon-codegen` |

**Environment variables** (set in Appwrite console):

| Var | Required | Description |
|-----|----------|-------------|
| `NIM_API_KEY` | No | NVIDIA NIM key — if set, uses `integrate.api.nvidia.com` directly with `nvidia/llama-3.3-nemotron-super-49b-v1` |
| `LLM_GATEWAY_URL` | No | Custom LLM gateway URL (default: `https://6a3200cd0006b155c099.fra.appwrite.run`) |
| `LLM_GATEWAY_TOKEN` | No | Auth token for gateway (default: `freecc`) |

### CF Worker env vars

| Var | Value |
|-----|-------|
| `DRAKON_CODEGEN_FUNCTION_ID` | `6a33b6050037a2fff34e` |

Set in `cloudflare-worker/worker-wrangler.toml` under `[vars]`. Deploy with:
```bash
CLOUDFLARE_API_TOKEN=<token> npx wrangler deploy --config cloudflare-worker/worker-wrangler.toml
```

### Appwrite Education plan workaround

Appwrite Education plan **does not persist `responseBody`** for function executions. The function works around this by emitting the result to logs:

```typescript
const encoded = Buffer.from(JSON.stringify(result), "utf-8").toString("base64");
log(`DRAKON_JSON_RESULT:${encoded}`);
```

`handleCodegenStatus()` in the CF Worker extracts it with:
```javascript
const m = logs.match(/DRAKON_JSON_RESULT:([A-Za-z0-9+/=]+)/);
```

If this ever stops working, check that `logs` is not empty in the Appwrite execution response.

### Client-side pseudocode preview

After the `.drakon` JSON is returned, `CodegenPage` tries to call `window.drakongen.toPseudocode()` (loaded from `/public/drakongen.js`) to show a pseudocode preview. This is best-effort — exact compiled code requires importing the `.drakon` file into DrakonTech Desktop.

---

## Feature: Semantic Graph (`semantic-graph`)

Scans all Markdown files in a GitHub repository and uses LLM to build semantic link sections (`## Семантичні зв'язки
**Цей документ є частиною:** [[INDEX]]

**Цей документ пов'язаний з:**
- [[handoff/2026-08-18-docs-adr-audit]] — пов'язаний документ (2026 08 18 docs adr audit)
- [[handoff/2026-08-18-sdd-adr-integration-research]] — пов'язаний документ (2026 08 18 sdd adr integration research)