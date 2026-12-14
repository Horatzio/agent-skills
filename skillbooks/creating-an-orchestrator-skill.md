# Skillbook: Creating one agent skill that orchestrates a complex, multi-stage workflow

Skills for authoring a single agent skill that plans a workflow, splits it into stages, delegates stages to subagents and deterministic scripts running in parallel, carries state between stages, verifies each stage, and keeps the run's context from rotting.

## Author the orchestrator skill

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [multi-agent-patterns](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Supervisor/swarm/hierarchical patterns with explicit handoffs; context isolation as principle. | copy `skills/multi-agent-patterns/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 93 |
| [skill-creator](https://github.com/anthropics/skills) | Canonical skill-authoring skill, incl. evaluation; per-skill LICENSE.txt. | marketplace install, or copy `skills/skill-creator/` into `.claude/skills/` | anthropics/skills | 93 |
| [writing-for-agents](https://github.com/mattpocock/skills) | How to write instructions agents follow; directly serves authoring the orchestrator's instructions. | plugin install, invoke `/writing-for-agents` | mattpocock/skills | 87 |
| [nw-ab-create-skill](https://github.com/nWave-ai/nWave) | Deterministic skill-creation procedure; evaluations and no-skill baseline first. | copy `nWave/skills/nw-ab-create-skill/` into `.claude/skills/` | nWave-ai/nWave | 86 |
| [using-agent-skills](https://github.com/addyosmani/agent-skills) | Meta-skill routing tasks to workflow skills; governance for dispatch decisions. | `npx skills add addyosmani/agent-skills --skill using-agent-skills` | addyosmani/agent-skills | 86 |
| [create-skill](https://github.com/SethGammon/Citadel) | Skill creator: discover, analyse the skill's DNA, generate SKILL.md. | copy `skills/create-skill/` into `.claude/skills/` | SethGammon/Citadel | 85 |
| [harness](https://github.com/revfactory/harness) | Harness design: specialist agents, skills, team structure, execution order; Korean-only body. | copy `skills/harness/` into `.claude/skills/` | revfactory/harness | 84 |
| [archon](https://github.com/SethGammon/Citadel) | Autonomous strategist: decompose, daemonise, execute phases. | copy `skills/archon/` into `.claude/skills/` | SethGammon/Citadel | 82 |
| [SkillForge](https://github.com/tripleyak/SkillForge) | Skill router, creator and ecosystem maintainer with a creation pipeline. | copy `SKILL.md` into `.claude/skills/SkillForge/` | tripleyak/SkillForge | 82 |
| [marshal](https://github.com/SethGammon/Citadel) | Session commander: understand, plan chain, execute. | copy `skills/marshal/` into `.claude/skills/` | SethGammon/Citadel | 81 |
| [do](https://github.com/SethGammon/Citadel) | Unified intent router with tiered matching and active-state short-circuit. | copy `skills/do/` into `.claude/skills/` | SethGammon/Citadel | 80 |
| [authoring-skills](https://github.com/dtbndr/solopowers) | Authoring skills with TDD mapping; adapted from obra/superpowers. | copy `skills/authoring-skills/` into `.claude/skills/` | dtbndr/solopowers | 78 |
| [agentic-architecture](https://github.com/joogy06/agent-foundry) | Agent vs deterministic workflow; orchestration pattern, state, durability, resumption. | copy `skills/agentic-architecture/` into `.claude/skills/` | joogy06/agent-foundry | 77 |
| [skill-authoring-workflow](https://github.com/deanpeters/Product-Manager-Skills) | Meta workflow for authoring skills with hard validation; licence not stated. | copy `skills/skill-authoring-workflow/` into `.claude/skills/` | deanpeters/Product-Manager-Skills | 77 |
| [writing-skills](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | SupaConductor's skill-writing skill, incl. TDD mapping for skills. | copy `skills/writing-skills/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 77 |
| [conductor-orchestrator](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | The exemplar orchestrator skill; 1,313 lines of delegation, evaluation and deliberation methodology. | copy `skills/conductor-orchestrator/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 76 |
| [skill-scout](https://github.com/Horatzio/agent-skills) | An orchestrator skill itself: clarify gate, parallel sweeps, fit, safety, assembly. | `npx skills add Horatzio/agent-skills --skill skill-scout` | Horatzio/agent-skills | 74 |
| [agent-engineering](https://github.com/eimear-nolan/agent-config) | Harness design methodology: single-agent or multi-phase workflows, subagents, verifiers. | copy `pi/agent/skills/agent-engineering/` into `.claude/skills/` | eimear-nolan/agent-config | 73 |
| [voltagent-best-practices](https://github.com/NVlabs/Skill2Env) | Agents-vs-workflows architecture patterns; via SkillHub mirror, upstream VoltAgent. | copy `SkillHub/skills/voltagent/voltagent-best-practices/` into `.claude/skills/` | NVlabs/Skill2Env | 71 |
| [itqan-engineering](https://github.com/saleh-alhaddad/itqan-engineering) | Resumable orchestrator routing a 12-skill lifecycle with approval gates. | copy `SKILL.md` into `.claude/skills/itqan-engineering/` | saleh-alhaddad/itqan-engineering | 70 |

## Decompose the workflow into stages

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [planning-and-task-breakdown](https://github.com/addyosmani/agent-skills) | Breaks work into ordered tasks; dependency graph, vertical slicing. | `npx skills add addyosmani/agent-skills --skill planning-and-task-breakdown` | addyosmani/agent-skills | 95 |
| [incremental-implementation](https://github.com/addyosmani/agent-skills) | Thin verifiable slices with slicing strategies. | `npx skills add addyosmani/agent-skills --skill incremental-implementation` | addyosmani/agent-skills | 91 |
| [spec-driven-development](https://github.com/addyosmani/agent-skills) | Gated spec-first workflow with capability map. | `npx skills add addyosmani/agent-skills --skill spec-driven-development` | addyosmani/agent-skills | 91 |
| [gsd-plan-phase](https://github.com/open-gsd/gsd-core) | Atomic task plans in XML with verification loop; the decomposition core. | copy `skills/gsd-plan-phase/` into `.claude/skills/` | open-gsd/gsd-core | 90 |
| [wayfinder](https://github.com/mattpocock/skills) | Huge work as a shared map of decision tickets, resolved one at a time. | plugin install, invoke `/wayfinder` | mattpocock/skills | 90 |
| [to-tickets](https://github.com/mattpocock/skills) | Plan or spec to tracer-bullet tickets with blocking edges. | plugin install, invoke `/to-tickets` | mattpocock/skills | 89 |
| [gsd-spec-phase](https://github.com/open-gsd/gsd-core) | Ambiguity-scored spec before planning; spec-first decomposition. | copy `skills/gsd-spec-phase/` into `.claude/skills/` | open-gsd/gsd-core | 86 |
| [gsd-mvp-phase](https://github.com/open-gsd/gsd-core) | Vertical MVP slice with SPIDR splitting, then plan-phase. | copy `skills/gsd-mvp-phase/` into `.claude/skills/` | open-gsd/gsd-core | 85 |
| [do-in-steps](https://github.com/NeoLabHQ/context-engineering-kit) | Ordered dependent steps with context passing and per-step judge verification. | copy `plugins/sadd/skills/do-in-steps/` into `.claude/skills/` | NeoLabHQ/context-engineering-kit | 82 |
| [n8n-subworkflows](https://github.com/czlonkowski/n8n-skills) | Reusable composable sub-workflows with I/O contracts; n8n-specific. | copy `skills/n8n-subworkflows/` into `.claude/skills/` | czlonkowski/n8n-skills | 82 |
| [ready](https://github.com/prekuter/dryforge) | Stage map with orient, decompose, elicit; cycle-conditional reference loading. | copy `claude/skills/ready/` into `.claude/skills/` | prekuter/dryforge | 82 |
| [to-spec](https://github.com/mattpocock/skills) | Conversation to spec; synthesis rather than decomposition proper. | plugin install, invoke `/to-spec` | mattpocock/skills | 81 |
| [triage](https://github.com/mattpocock/skills) | Triage state machine; categorise, verify, write agent-ready briefs. | plugin install, invoke `/triage` | mattpocock/skills | 81 |
| [gsd-discuss-phase](https://github.com/open-gsd/gsd-core) | Discuss-before-plan stage; locks decisions before decomposition. | copy `skills/gsd-discuss-phase/` into `.claude/skills/` | open-gsd/gsd-core | 80 |
| [atomic-tasks](https://github.com/TheBeardedBearSAS/bear-craft) | Atomic tasks with fresh subagent contexts against context rot; French body. | copy `.claude/skills/atomic-tasks/` into `.claude/skills/` | TheBeardedBearSAS/bear-craft | 78 |
| [gsd-plan-review-convergence](https://github.com/open-gsd/gsd-core) | Plan review-until-convergence loop; refinement rather than decomposition proper. | copy `skills/gsd-plan-review-convergence/` into `.claude/skills/` | open-gsd/gsd-core | 78 |
| [blueprint](https://github.com/saleh-alhaddad/itqan-engineering) | Spec to ordered task plan; decompose into vertical slices, plan.md, ledger. | copy `skills/blueprint/` into `.claude/skills/` | saleh-alhaddad/itqan-engineering | 77 |
| [loop-planner](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Phased plan with DAG; the loop's planning step, directly decomposition methodology. | copy `skills/loop-planner/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 77 |
| [gsd-map-codebase](https://github.com/open-gsd/gsd-core) | Parallel mapper agents produce codebase docs before planning a phase. | copy `skills/gsd-map-codebase/` into `.claude/skills/` | open-gsd/gsd-core | 76 |
| [team-manager](https://github.com/joogy06/agent-foundry) | Task decomposition, dependency management, specialist assignment. | copy `skills/team-manager/` into `.claude/skills/` | joogy06/agent-foundry | 75 |
| [agent-management](https://github.com/bnaard/funkspur) | Task decomposition, role definitions, context sharing, handoff protocol. | copy `context/skills/processkit/agent-management/` into `.claude/skills/` | bnaard/funkspur | 74 |
| [multi-agent-supervisor](https://github.com/ikay13/ai-skills) | Hierarchical supervisor: decompose, delegate, track state, consensus. | copy `agents/orchestration/multi-agent-supervisor/` into `.claude/skills/` | ikay13/ai-skills | 74 |
| [writing-plans](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Writing plans with bite-sized task granularity and a plan-document structure. | copy `skills/writing-plans/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 74 |
| [gsd-validate-phase](https://github.com/open-gsd/gsd-core) | Retroactive validation-gap audit for a completed phase; supports stage design. | copy `skills/gsd-validate-phase/` into `.claude/skills/` | open-gsd/gsd-core | 73 |
| [clarify](https://github.com/Horatzio/agent-skills) | Vague idea to confirmed goal brief and plan; the requirements gate before stages. | `npx skills add Horatzio/agent-skills --skill clarify` | Horatzio/agent-skills | 71 |
| [define](https://github.com/saleh-alhaddad/itqan-engineering) | Idea to approved PRD; the definition stage feeding decomposition. | copy `skills/define/` into `.claude/skills/` | saleh-alhaddad/itqan-engineering | 71 |

## Delegate stages to subagents

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [dispatching-parallel-agents](https://github.com/obra/superpowers) | The parallel-dispatch pattern, canonical and complete. | `npx skills add obra/superpowers --skill dispatching-parallel-agents` | obra/superpowers | 94 |
| [subagent-driven-development](https://github.com/obra/superpowers) | Execute plans via fresh implementer subagents; task loop and model selection. | `npx skills add obra/superpowers --skill subagent-driven-development` | obra/superpowers | 94 |
| [team](https://github.com/Yeachan-Heo/oh-my-claudecode) | N coordinated agents on a shared task list; Codex/Gemini CLI workers too. | copy `skills/team/` into `.claude/skills/` | Yeachan-Heo/oh-my-claudecode | 91 |
| [devfleet](https://github.com/affaan-m/ECC) | Plan, dispatch parallel agents in isolated worktrees, monitor, report. | copy `skills/devfleet/` into `.claude/skills/` | affaan-m/ECC | 89 |
| [subagent-dag-orchestration](https://github.com/EverMind-AI/Raven) | DAG orchestration: how to group delegated work, briefs, wiring rules. | copy `raven/memory_engine/skills/subagent-dag-orchestration/` into `.claude/skills/` | EverMind-AI/Raven | 89 |
| [delegating-work](https://github.com/mvschwarz/openrig) | The delegation decision: who does it, with worked examples. | copy `packages/daemon/assets/plugins/openrig-core/skills/delegating-work/` into `.claude/skills/` | mvschwarz/openrig | 88 |
| [convoy](https://github.com/steveyegge/gastown) | Batch work tracking, stage-launch workflow, dispatch safety guards. | copy `docs/skills/convoy/` into `.claude/skills/` | steveyegge/gastown | 87 |
| [claude-delegate](https://github.com/amElnagdy/delegate-skills) | Write the brief, dispatch, the loop; read-only mode for review. | copy `skills/claude-delegate/` into `.claude/skills/` | amElnagdy/delegate-skills | 85 |
| [codex-delegate](https://github.com/amElnagdy/delegate-skills) | Codex delegate loop; same brief-and-dispatch pattern. | copy `skills/codex-delegate/` into `.claude/skills/` | amElnagdy/delegate-skills | 85 |
| [do-in-parallel](https://github.com/NeoLabHQ/context-engineering-kit) | Independent tasks concurrently with per-task model selection and judge verification. | copy `plugins/sadd/skills/do-in-parallel/` into `.claude/skills/` | NeoLabHQ/context-engineering-kit | 84 |
| [fleet](https://github.com/SethGammon/Citadel) | Parallel coordinator with session logging, watcher, work queue. | copy `skills/fleet/` into `.claude/skills/` | SethGammon/Citadel | 84 |
| [gsd-execute-phase](https://github.com/open-gsd/gsd-core) | Phase execution with dependency-aware wave parallelisation. | copy `skills/gsd-execute-phase/` into `.claude/skills/` | open-gsd/gsd-core | 84 |
| [launch-sub-agent](https://github.com/NeoLabHQ/context-engineering-kit) | Launch a sub-agent with model selection, agent matching, self-critique. | copy `plugins/sadd/skills/launch-sub-agent/` into `.claude/skills/` | NeoLabHQ/context-engineering-kit | 84 |
| [ask-matt](https://github.com/mattpocock/skills) | Router over skills; idea-to-ship flow with phase boundaries. | plugin install, invoke `/ask-matt` | mattpocock/skills | 81 |
| [delegate-setup](https://github.com/amElnagdy/delegate-skills) | Delegation setup: discover, load the effective map, propose. | copy `skills/delegate-setup/` into `.claude/skills/` | amElnagdy/delegate-skills | 81 |
| [subagent-orchestration](https://github.com/event4u-app/agent-config) | Implementer/judge subagents; form gate and nine modes; worker-prompt contract. | copy `src/skills/subagent-orchestration/` into `.claude/skills/` | event4u-app/agent-config | 81 |
| [agent-orchestra](https://github.com/3338902669-ops/agent-orchestra) | Seven non-negotiables, intake gate, roster, roles and ownership. | copy `SKILL.md` into `.claude/skills/agent-orchestra/` | 3338902669-ops/agent-orchestra | 80 |
| [subagent-dispatch](https://github.com/raandree/CopilotAtelier) | Pick the model explicitly; fresh context or fork; dispatch carries the task. | copy `skills/subagent-dispatch/` into `.claude/skills/` | raandree/CopilotAtelier | 79 |
| [agent-teams](https://github.com/joogy06/agent-foundry) | Multi-team orchestration: topology, sizing, inbox/outbox, aggregation. | copy `skills/agent-teams/` into `.claude/skills/` | joogy06/agent-foundry | 78 |
| [coordinator](https://github.com/Heyvhuang/copybook-skills) | Coordinate a delivery run: worker handoffs, gates, release approvals. | copy `plugins/coordinator/skills/coordinator/` into `.claude/skills/` | Heyvhuang/copybook-skills | 78 |
| [parallel-dispatch](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Parallel execution engine over DAG parallel groups and a worker pool. | copy `skills/parallel-dispatch/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 78 |
| [tri-agent-orchestrator](https://github.com/abhigyan6/tri-agent-orchestrator) | Relay pipeline, debate and consensus, red-team audit across three CLIs. | copy `SKILL.md` into `.claude/skills/tri-agent-orchestrator/` | abhigyan6/tri-agent-orchestrator | 78 |
| [chief-of-staff](https://github.com/mattpocock/skills) | Delegate to fresh subagents plus a dated wiki memory; in-progress skill. | plugin install, invoke `/chief-of-staff` | mattpocock/skills | 77 |
| [herdr-jev](https://github.com/flaviomartil/herdr-jev) | Jev-driven triage, model routing, triad orchestration, child supervision. | copy `skills/herdr-jev/` into `.claude/skills/` | flaviomartil/herdr-jev | 77 |
| [codex-orchestration](https://github.com/joogy06/agent-foundry) | Cross-model orchestration; seat roles in the brief, model pinned per role. | copy `skills/codex-orchestration/` into `.claude/skills/` | joogy06/agent-foundry | 76 |
| [multi-agent](https://github.com/vtscem/WrongStack) | Decision gate, fleet sizing, task briefs, passing artifacts between workers. | copy `packages/core/skills/multi-agent/` into `.claude/skills/` | vtscem/WrongStack | 76 |
| [spawn-agent](https://github.com/khanhbkqt/spawn-agent) | Spawn worker agents to keep main context clean; delegation protocol with prompt templates. | copy `SKILL.md` into `.claude/skills/spawn-agent/` | khanhbkqt/spawn-agent | 76 |
| [agent-factory](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Dynamic worker creation from templates, lifecycle and batch creation. | copy `skills/agent-factory/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 75 |
| [team-coordinator](https://github.com/krzemienski/shannon) | Staged pipeline with stage routing table and entry/exit criteria. | copy `skills/team-coordinator/` into `.claude/skills/` | krzemienski/shannon | 75 |
| [agent-delegation](https://github.com/tempont/small-opencode-orchestrator) | When to delegate, minimal child prompt, which subagent to call. | copy `skills/agent-delegation/` into `.claude/skills/` | tempont/small-opencode-orchestrator | 74 |
| [agent-teams-orchestrator](https://github.com/ikay13/ai-skills) | Agent Teams: parallel teammates, task claiming via file locks. | copy `agents/orchestration/agent-teams-orchestrator/` into `.claude/skills/` | ikay13/ai-skills | 74 |
| [multi-provider-agent-orchestration](https://github.com/mchicao/swarms-harness) | Direct delegation to Codex/Gemini/Claude/OpenCode/GLM with a task contract. | copy `.github/skills/multi-provider-agent-orchestration/` into `.claude/skills/` | mchicao/swarms-harness | 74 |
| [parallel-goal-fleet](https://github.com/Heyvhuang/copybook-skills) | Run independent workers for a delegated task on the selected runtime. | copy `plugins/coordinator/skills/parallel-goal-fleet/` into `.claude/skills/` | Heyvhuang/copybook-skills | 74 |
| [agent-orchestration](https://github.com/squispeb/agent-skills) | Delegation transport, roles and recursion, choosing a worker, budget. | copy `agent-orchestration/` into `.claude/skills/` | squispeb/agent-skills | 73 |
| [agents-swarm-orchestration](https://github.com/ghostventuresai/AI-Agents-public) | Dependency-aware waves of parallel subagents. | copy `frameworks/shared-skills/skills/agents-swarm-orchestration/` into `.claude/skills/` | ghostventuresai/AI-Agents-public | 73 |
| [langchain-and-langgraph-agent-orchestration](https://github.com/selvarajmurugesan90/ops-engineering-skills) | Step-by-step LangChain/LangGraph orchestration with best practices and pitfalls. | copy `plugins/ai-agent/skills/langchain-and-langgraph-agent-orchestration/` into `.claude/skills/` | selvarajmurugesan90/ops-engineering-skills | 73 |
| [swarm](https://github.com/stepw66/Clone-agystack) | Fan out N parallel workers, drain them, return one report. | copy `skills/swarm/` into `.claude/skills/` | stepw66/Clone-agystack | 73 |
| [agy-lead](https://github.com/keli-wen/agy-staff) | Orchestrate an ongoing task with AGY; own decisions, review, delivery. | copy `skills/lead/` into `.claude/skills/agy-lead/` | keli-wen/agy-staff | 72 |
| [bello-delegate](https://github.com/Makson179/Bello) | Launch a supervisor in the background for a repo coding task. | copy `plugins/bello/skills/bello-delegate/` into `.claude/skills/` | Makson179/Bello | 72 |
| [n8n-agents](https://github.com/czlonkowski/n8n-skills) | n8n AI-agent node design; adjacent to delegation, strong repo. | copy `skills/n8n-agents/` into `.claude/skills/` | czlonkowski/n8n-skills | 72 |
| [translate-book](https://github.com/deusyu/translate-book) | Book translation as a parallel sub-agent pipeline; a worked example, not methodology. | copy `SKILL.md` into `.claude/skills/translate-book/` | deusyu/translate-book | 71 |
| [subagent-pipeline](https://github.com/wakqasahmed/ai-engineering-workflow-skills) | Cold-start implementer, reviewer, fixer chain for one issue, gated by CI. | copy `skills/engineering/subagent-pipeline/` into `.claude/skills/` | wakqasahmed/ai-engineering-workflow-skills | 70 |

## Embed deterministic scripts

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [tool-design](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Tool-interface design: descriptions, schemas, response design, consolidation. | copy `skills/tool-design/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 85 |
| [agent-operated-workflows](https://github.com/mvschwarz/openrig) | Name the architecture; decide whether the agent earns the loop; ownership explicit. | copy `packages/daemon/assets/plugins/openrig-core/skills/agent-operated-workflows/` into `.claude/skills/` | mvschwarz/openrig | 82 |
| [n8n-workflow-patterns](https://github.com/czlonkowski/n8n-skills) | Six workflow architecture patterns with a selection guide; n8n-specific. | copy `skills/n8n-workflow-patterns/` into `.claude/skills/` | czlonkowski/n8n-skills | 82 |
| [mcp-code-execution](https://github.com/laurigates/claude-plugins) | Code-execution pattern for MCP agents: loops, large intermediates, PII isolation. | copy `agent-patterns-plugin/skills/mcp-code-execution/` into `.claude/skills/` | laurigates/claude-plugins | 80 |
| [lay-foundation](https://github.com/Horatzio/agent-skills) | The hybrid in miniature: atomics, find/write skills and scripts into toolset/. | `npx skills add Horatzio/agent-skills --skill lay-foundation` | Horatzio/agent-skills | 79 |
| [mcp-builder](https://github.com/anthropics/skills) | Guide for creating high-quality MCP servers; phased workflow. | marketplace install, or copy `skills/mcp-builder/` into `.claude/skills/` | anthropics/skills | 78 |
| [n8n-code-tool](https://github.com/czlonkowski/n8n-skills) | Script-as-tool inside a workflow (n8n Custom Code Tool). | copy `skills/n8n-code-tool/` into `.claude/skills/` | czlonkowski/n8n-skills | 78 |
| [pptx](https://github.com/anthropics/skills) | Script-backed deck work (pptxgenjs) with output verification. | marketplace install, or copy `skills/pptx/` into `.claude/skills/` | anthropics/skills | 77 |
| [docx](https://github.com/anthropics/skills) | Script-backed document work (docx-js) with output verification. | marketplace install, or copy `skills/docx/` into `.claude/skills/` | anthropics/skills | 76 |
| [xlsx](https://github.com/anthropics/skills) | Script-backed spreadsheet work (openpyxl) with mandatory recalculation. | marketplace install, or copy `skills/xlsx/` into `.claude/skills/` | anthropics/skills | 76 |
| [ci-cd-and-automation](https://github.com/addyosmani/agent-skills) | CI/CD quality-gate pipelines; deterministic scripted steps, adjacent to Cap 4. | `npx skills add addyosmani/agent-skills --skill ci-cd-and-automation` | addyosmani/agent-skills | 75 |
| [fastmcp-server](https://github.com/PrefectHQ/fastmcp) | Authoring MCP servers; the deterministic-tool side of Cap 4. | copy `skills/fastmcp-server/` into `.claude/skills/` | PrefectHQ/fastmcp | 73 |
| [fastmcp-client-cli](https://github.com/PrefectHQ/fastmcp) | MCP client tool invocation; adjacent to Cap 4. | copy `skills/fastmcp-client-cli/` into `.claude/skills/` | PrefectHQ/fastmcp | 70 |
| [ralph](https://github.com/TheCraigHewitt/skills) | Autonomous PRD implementation loop: issues to shipped code, TDD, review gates. | copy `coding/ralph/` into `.claude/skills/` | TheCraigHewitt/skills | 70 |

## Carry state between stages

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [unified-memory](https://github.com/affaan-m/ECC) | Durable inspectable context and handoffs across agent CLIs via the ECC vault. | copy `.agents/skills/unified-memory/` into `.claude/skills/` | affaan-m/ECC | 90 |
| [beads](https://github.com/gastownhall/beads) | Persistent task memory for AI agents with a session protocol. | copy `plugins/beads/skills/beads/` into `.claude/skills/` | gastownhall/beads | 89 |
| [latent-briefing](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Share memory between agents; KV cache compaction for multi-agent runs. | copy `skills/latent-briefing/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 86 |
| [team-communication-protocols](https://github.com/wshobson/agents) | Structured messaging protocols: message types, approval, shutdown. | copy `plugins/agent-teams/skills/team-communication-protocols/` into `.claude/skills/` | wshobson/agents | 86 |
| [memory-systems](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Persistent semantic memory; cross-session retention, entity tracking. | copy `skills/memory-systems/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 85 |
| [session-handoff](https://github.com/softaworks/agent-toolkit) | Comprehensive handoff docs: scaffold, complete, validate, confirm. | copy `skills/session-handoff/` into `.claude/skills/` | softaworks/agent-toolkit | 85 |
| [claude-handoff](https://github.com/mattpocock/skills) | Handoff to a fresh background agent; summary, suggested skills, redaction. | plugin install, invoke `/claude-handoff` | mattpocock/skills | 84 |
| [handoff](https://github.com/mattpocock/skills) | Compact the conversation into a handoff document for another agent. | plugin install, invoke `/handoff` | mattpocock/skills | 84 |
| [acpx](https://github.com/openclaw/acpx) | Headless ACP CLI for agent-to-agent communication, sessions and queueing. | copy `skills/acpx/` into `.claude/skills/` | openclaw/acpx | 82 |
| [gsd-resume-work](https://github.com/open-gsd/gsd-core) | Resume from a previous session with full context restoration. | copy `skills/gsd-resume-work/` into `.claude/skills/` | open-gsd/gsd-core | 82 |
| [documentation-and-adrs](https://github.com/addyosmani/agent-skills) | ADRs and decision records; drift detection between docs and code. | `npx skills add addyosmani/agent-skills --skill documentation-and-adrs` | addyosmani/agent-skills | 81 |
| [session-state](https://github.com/danielvm-git/bigpowers) | Decisions and progress in specs/state.yaml; handoff block, strategic compaction. | copy `skills/session-state/` into `.claude/skills/` | danielvm-git/bigpowers | 81 |
| [agent-handoff-skill](https://github.com/WeirdSky924/agent-handoff-skill) | Cross-platform durable repository handoffs; create, compact, rotate, repair, review. | copy `SKILL.md` into `.claude/skills/agent-handoff-skill/` | WeirdSky924/agent-handoff-skill | 79 |
| [cross-agent-handoff](https://github.com/organvm/a-i--skills) | Structured handoff protocols with state serialisation and decision logs. | copy `skills/tools/cross-agent-handoff/` into `.claude/skills/` | organvm/a-i--skills | 78 |
| [durable-objects](https://github.com/cloudflare/skills) | Cloudflare Durable Objects for persistent state and coordination. | copy `skills/durable-objects/` into `.claude/skills/` | cloudflare/skills | 77 |
| [gsd-phase](https://github.com/open-gsd/gsd-core) | Phase state CRUD in ROADMAP.md. | copy `skills/gsd-phase/` into `.claude/skills/` | open-gsd/gsd-core | 77 |
| [gsd-milestone-summary](https://github.com/open-gsd/gsd-core) | Comprehensive project summary from milestone artifacts. | copy `skills/gsd-milestone-summary/` into `.claude/skills/` | open-gsd/gsd-core | 75 |
| [gsd-progress](https://github.com/open-gsd/gsd-core) | Unified situational command: progress, advance, dispatch. | copy `skills/gsd-progress/` into `.claude/skills/` | open-gsd/gsd-core | 75 |
| [handoff](https://github.com/joogy06/agent-foundry) | Move context between sessions; compress the conversation into a handoff. | copy `skills/handoff/` into `.claude/skills/` | joogy06/agent-foundry | 75 |
| [project-state](https://github.com/joogy06/agent-foundry) | Deterministic projection over source ledgers; single consolidated state. | copy `skills/project-state/` into `.claude/skills/` | joogy06/agent-foundry | 75 |
| [battle-tested-agent](https://github.com/modbender/skill-library-mcp) | 16 production patterns: WAL protocol, compaction survival, QA gates, handoffs. | copy `data/battle-tested-agent/` into `.claude/skills/` | modbender/skill-library-mcp | 74 |
| [message-bus](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | File-based message queue for inter-agent coordination, with file locking. | copy `skills/message-bus/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 74 |
| [track-manager](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Track/phase/task management with Evaluate-Loop state integration. | copy `skills/track-manager/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 72 |
| [context-driven-development](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Context artifacts as durable state; product.md / product-guidelines.md methodology. | copy `skills/context-driven-development/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 71 |
| [hermes-context-compression-handoff](https://github.com/kjuhwa/skills-hub) | Compress conversations with a handoff-framed summary; prune tool outputs. | copy `skills/llm-agents/hermes-context-compression-handoff/` into `.claude/skills/` | kjuhwa/skills-hub | 71 |
| [handover](https://github.com/senda-labs/DQIII8) | Session handover note with system-state verification and a handover script. | copy `.claude/skills/handover/` into `.claude/skills/` | senda-labs/DQIII8 | 70 |
| [sidekick](https://github.com/jleechanorg/jleechan-skills) | Persistent crash-recoverable sidekick with a state file; claude-team only. | copy `.claude/skills/sidekick/` into `.claude/skills/` | jleechanorg/jleechan-skills | 70 |

## Verify between stages

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [doubt-driven-development](https://github.com/addyosmani/agent-skills) | Fresh-context adversarial review of every non-trivial decision. | `npx skills add addyosmani/agent-skills --skill doubt-driven-development` | addyosmani/agent-skills | 91 |
| [code-review-and-quality](https://github.com/addyosmani/agent-skills) | Five-axis code review before merging. | `npx skills add addyosmani/agent-skills --skill code-review-and-quality` | addyosmani/agent-skills | 89 |
| [gsd-verify-work](https://github.com/open-gsd/gsd-core) | Validate built features through conversational UAT; the verify step. | copy `skills/gsd-verify-work/` into `.claude/skills/` | open-gsd/gsd-core | 87 |
| [test-driven-development](https://github.com/addyosmani/agent-skills) | TDD with the full red-green-refactor cycle and stack discovery. | `npx skills add addyosmani/agent-skills --skill test-driven-development` | addyosmani/agent-skills | 87 |
| [llm-evaluation](https://github.com/wshobson/agents) | Comprehensive LLM evaluation strategies: metrics, human feedback, benchmarking. | copy `plugins/llm-application-dev/skills/llm-evaluation/` into `.claude/skills/` | wshobson/agents | 86 |
| [code-review](https://github.com/mattpocock/skills) | Two-axis review with parallel sub-agents and aggregation. | plugin install, invoke `/code-review` | mattpocock/skills | 85 |
| [shipping-and-launch](https://github.com/addyosmani/agent-skills) | Pre-launch checklist: code quality, security, performance. | `npx skills add addyosmani/agent-skills --skill shipping-and-launch` | addyosmani/agent-skills | 83 |
| [gsd-code-review](https://github.com/open-gsd/gsd-core) | Code review of a phase's changed files for bugs, security and quality. | copy `skills/gsd-code-review/` into `.claude/skills/` | open-gsd/gsd-core | 82 |
| [judge-with-debate](https://github.com/NeoLabHQ/context-engineering-kit) | Multi-round debate between independent judges until consensus. | copy `plugins/sadd/skills/judge-with-debate/` into `.claude/skills/` | NeoLabHQ/context-engineering-kit | 82 |
| [repo-task-proof-loop](https://github.com/DenisSergeevitch/repo-task-proof-loop) | Repo-local task artifacts with adaptive fan-out and a proof loop. | copy `SKILL.md` into `.claude/skills/repo-task-proof-loop/` | DenisSergeevitch/repo-task-proof-loop | 82 |
| [loop](https://github.com/SethGammon/Citadel) | Bounded foreground loop; classify, require a verifier, create the contract. | copy `skills/loop/` into `.claude/skills/` | SethGammon/Citadel | 81 |
| [tdd](https://github.com/mattpocock/skills) | TDD: red-green-refactor, seams, rules of the loop. | plugin install, invoke `/tdd` | mattpocock/skills | 81 |
| [attest](https://github.com/simota/agent-skills) | Verify spec compliance: AC extraction, adversarial checks, traceability matrices. | copy `attest/` into `.claude/skills/` | simota/agent-skills | 80 |
| [code-verification](https://github.com/coco-research/coco) | Seven-category mechanical verification after every code change. | copy `skills/code-verification/` into `.claude/skills/` | coco-research/coco | 80 |
| [go](https://github.com/prekuter/dryforge) | Graph validation before worktree creation; completion gate against self-judgment. | copy `claude/skills/go/` into `.claude/skills/` | prekuter/dryforge | 80 |
| [gsd-eval-review](https://github.com/open-gsd/gsd-core) | Audit of an executed phase's evaluation coverage with remediation plan. | copy `skills/gsd-eval-review/` into `.claude/skills/` | open-gsd/gsd-core | 80 |
| [gsd-secure-phase](https://github.com/open-gsd/gsd-core) | Retroactively verify threat mitigations for a completed phase. | copy `skills/gsd-secure-phase/` into `.claude/skills/` | open-gsd/gsd-core | 80 |
| [gsd-audit-uat](https://github.com/open-gsd/gsd-core) | Cross-phase audit of outstanding UAT and verification items. | copy `skills/gsd-audit-uat/` into `.claude/skills/` | open-gsd/gsd-core | 79 |
| [gsd-review](https://github.com/open-gsd/gsd-core) | Cross-AI peer review of phase plans. | copy `skills/gsd-review/` into `.claude/skills/` | open-gsd/gsd-core | 79 |
| [gsd-add-tests](https://github.com/open-gsd/gsd-core) | Generate tests for a completed phase from UAT criteria. | copy `skills/gsd-add-tests/` into `.claude/skills/` | open-gsd/gsd-core | 78 |
| [n8n-validation-expert](https://github.com/czlonkowski/n8n-skills) | Interpret validation errors and guide fixing; the validation loop, n8n-specific. | copy `skills/n8n-validation-expert/` into `.claude/skills/` | czlonkowski/n8n-skills | 78 |
| [nw-ab-critique-dimensions](https://github.com/nWave-ai/nWave) | Review dimensions for validating agent quality: compliance, safety, testing. | copy `nWave/skills/nw-ab-critique-dimensions/` into `.claude/skills/` | nWave-ai/nWave | 78 |
| [grill-with-docs](https://github.com/mattpocock/skills) | Relentless interview to sharpen a plan, creating ADRs and glossary; 7-line router stub. | plugin install, invoke `/grill-with-docs` | mattpocock/skills | 77 |
| [merge-review](https://github.com/SethGammon/Citadel) | Fleet merge arbitration; read the queue, gather diff data per branch. | copy `skills/merge-review/` into `.claude/skills/` | SethGammon/Citadel | 77 |
| [protect-mcp-setup](https://github.com/wshobson/agents) | Policy-gated tool calls with signed receipts and audit trails. | copy `plugins/protect-mcp/skills/protect-mcp-setup/` into `.claude/skills/` | wshobson/agents | 76 |
| [board-of-directors](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Five-member board deliberation: parallel assessment, discussion, vote. | copy `skills/board-of-directors/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 75 |
| [gsd-ship](https://github.com/open-gsd/gsd-core) | Create PR, run review, prepare merge after verification passes. | copy `skills/gsd-ship/` into `.claude/skills/` | open-gsd/gsd-core | 75 |
| [loop-plan-evaluator](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Verify an execution plan before any code: scope, overlap, DAG validity. | copy `skills/loop-plan-evaluator/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 75 |
| [verify](https://github.com/saleh-alhaddad/itqan-engineering) | The evidence gate: exercise it, prove it, root-cause failures. | copy `skills/verify/` into `.claude/skills/` | saleh-alhaddad/itqan-engineering | 75 |
| [eval-business-logic](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Business-logic evaluator with six PASS/FAIL checks. | copy `skills/eval-business-logic/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 74 |
| [eval-code-quality](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Code-quality evaluator with six PASS/FAIL checks. | copy `skills/eval-code-quality/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 74 |
| [eval-integration](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Integration evaluator with six PASS/FAIL checks. | copy `skills/eval-integration/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 74 |
| [verification-arbiter](https://github.com/joogy06/agent-foundry) | Independent verdict on a frozen evidence bundle; cold-context subprocess. | copy `skills/verification-arbiter/` into `.claude/skills/` | joogy06/agent-foundry | 74 |
| [verification-before-completion](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | The iron-law gate: run verification commands before claiming completion. | copy `skills/verification-before-completion/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 74 |
| [cto-plan-reviewer](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Technical architecture review of execution plans. | copy `skills/cto-plan-reviewer/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 73 |
| [inspect](https://github.com/saleh-alhaddad/itqan-engineering) | Five-axis review with security and performance, fresh eyes. | copy `skills/inspect/` into `.claude/skills/` | saleh-alhaddad/itqan-engineering | 73 |
| [qa](https://github.com/SethGammon/Citadel) | Browser QA verification with Playwright; discover, start the app, test. | copy `skills/qa/` into `.claude/skills/` | SethGammon/Citadel | 73 |
| [shipping-and-handover](https://github.com/ericgandrade/agentic-sdlc) | Pre-ship checklist, PR with fingerprints, docs-drift check. | copy `skills/shipping-and-handover/` into `.claude/skills/` | ericgandrade/agentic-sdlc | 73 |
| [eval-ui-ux](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | UI/UX evaluator with eight checks; narrower than the other evaluators. | copy `skills/eval-ui-ux/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 72 |
| [loop-execution-evaluator](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Dispatcher to specialised evaluators; the evaluate-execution step. | copy `skills/loop-execution-evaluator/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 72 |
| [grill](https://github.com/Horatzio/agent-skills) | Interrogate a goal or plan across nine axes; hand back a stronger artifact. | `npx skills add Horatzio/agent-skills --skill grill` | Horatzio/agent-skills | 71 |
| [plan-critiquer](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | Harsh red-team critique of strategic documents and plans. | copy `skills/plan-critiquer/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 71 |
| [qa-lead](https://github.com/Ibrahim-3d/orchestrator-supaconductor) | QA consultation: coverage requirements, quality gates, testing strategy. | copy `skills/leads/qa-lead/` into `.claude/skills/` | Ibrahim-3d/orchestrator-supaconductor | 71 |
| [qa-reviewer](https://github.com/joogy06/agent-foundry) | Systematic code review methodology with regression testing and the gate. | copy `skills/qa-reviewer/` into `.claude/skills/` | joogy06/agent-foundry | 71 |
| [claudex-loop](https://github.com/chaseai-yt/claudex-loop) | Harden a plan with independent Claude/Codex review; build and cross-inspect. | copy `skills/claudex-loop/` into `.claude/skills/` | chaseai-yt/claudex-loop | 70 |
| [consensus-engine](https://github.com/krzemienski/shannon) | Multi-validator agreement gate with 5-state synthesis and debate rounds. | copy `skills/consensus-engine/` into `.claude/skills/` | krzemienski/shannon | 70 |
| [handover-loop](https://github.com/javrasya/skills) | Delegate, adversarially review on the main agent, re-delegate until done. | copy `skills/productivity/handover-loop/` into `.claude/skills/` | javrasya/skills | 70 |

## Manage context across the run

| Skill | What to use it for | How to load | Source | Fit |
|---|---|---|---|---:|
| [context-compression](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Compression, structured summarisation, durable handoffs; Cap 7 core. | copy `skills/context-compression/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 93 |
| [context-engineering](https://github.com/addyosmani/agent-skills) | Optimises agent context setup; the context hierarchy. | `npx skills add addyosmani/agent-skills --skill context-engineering` | addyosmani/agent-skills | 93 |
| [context-optimization](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Context budgeting, masking, KV-cache strategy, compaction. | copy `skills/context-optimization/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 93 |
| [self-managed-context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Self-managed context: the context window as an editable file. | copy `skills/self-managed-context/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 93 |
| [claude-compaction-restore](https://github.com/mvschwarz/openrig) | Rebuild the working picture after compaction; restore classes, read-depth audit. | copy `packages/daemon/assets/plugins/openrig-core/skills/claude-compaction-restore/` into `.claude/skills/` | mvschwarz/openrig | 90 |
| [long-horizon-prompting](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | Launch prompt for long-running autonomous agents; persistence and the verification bottleneck. | copy `skills/long-horizon-prompting/` into `.claude/skills/` | muratcankoylan/Agent-Skills-for-Context-Engineering | 89 |
| [context-budget](https://github.com/ericrisco/rsc-harness) | Context budget: keep, offload, drop, or hand off; the four moves and a decision table. | copy `skills/context-budget/` into `.claude/skills/` | ericrisco/rsc-harness | 87 |
| [debugging-and-error-recovery](https://github.com/addyosmani/agent-skills) | Systematic root-cause debugging with the stop-the-line rule. | `npx skills add addyosmani/agent-skills --skill debugging-and-error-recovery` | addyosmani/agent-skills | 85 |
| [diagnosing-bugs](https://github.com/mattpocock/skills) | Diagnosis loop for hard bugs; build and tighten a feedback loop. | plugin install, invoke `/diagnosing-bugs` | mattpocock/skills | 84 |
| [n8n-error-handling](https://github.com/czlonkowski/n8n-skills) | Error handling so failures are loud, structured, recoverable; self-healing retry. | copy `skills/n8n-error-handling/` into `.claude/skills/` | czlonkowski/n8n-skills | 82 |
| [gsd-debug](https://github.com/open-gsd/gsd-core) | Systematic debugging with persistent state across context resets. | copy `skills/gsd-debug/` into `.claude/skills/` | open-gsd/gsd-core | 81 |
| [context-window-management](https://github.com/omer-metin/skills-for-antigravity) | Context-window strategies: summarisation, trimming, routing; 36 lines. | copy `skills/context-window-management/` into `.claude/skills/` | omer-metin/skills-for-antigravity | 76 |
| [anti-drift](https://github.com/joogy06/agent-foundry) | Drift checks and mid-session re-anchoring checkpoints. | copy `skills/anti-drift/` into `.claude/skills/` | joogy06/agent-foundry | 73 |
| [add-compact](https://github.com/sbusso/claudeclaw) | Adds a /compact command for manual context compaction; solves context rot. | copy `skills/add-compact/` into `.claude/skills/` | sbusso/claudeclaw | 72 |
