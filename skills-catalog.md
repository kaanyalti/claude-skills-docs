# Skills Catalog

The complete inventory of every skill active in this setup — **54 total**: 34 project-level skills (`.claude/skills/`) plus 20 active user-level skills (`~/.claude/skills/`, excluding 2 `-workspace` iteration directories).

```mermaid
flowchart LR
    all["54 Skills"]
    proj["34 Project skills"]
    usr["20 User skills"]

    all --> proj
    all --> usr

    proj --> p_orch["Orchestration<br/>(8)"]
    proj --> p_team["Team-definition<br/>(5)"]
    proj --> p_lead["Leader<br/>(4)"]
    proj --> p_phase["Workflow-phase<br/>(13)"]
    proj --> p_cap["Standalone capability<br/>(4)"]

    usr --> u_disc["Operating Discipline<br/>(7)"]
    usr --> u_role["Role / Orchestration<br/>(3)"]
    usr --> u_rag["RAG & Knowledge<br/>(3)"]
    usr --> u_task["Task & Sync<br/>(2)"]
    usr --> u_dom["Domain / Deploy<br/>(2)"]
    usr --> u_ui["Writing & UI<br/>(2)"]
    usr --> u_find["Discovery<br/>(1)"]
```

---

## Project Skills (34)

These define the agent-team machinery. Each links to its team or workflow.

### Orchestration entry points (8)

| Skill | Drives | Notes |
|---|---|---|
| `investigation-orchestration` | [Investigation team](./teams.md#investigation-team) | Top-level only; creates `inv-*` team, enforces write boundary |
| `implementation-orchestration` | [Implementation team](./teams.md#implementation-team) | Creates `impl-*` team, enforces worktree isolation |
| `debugging` | [Debug team](./teams.md#debug-team) | Creates `debug-*` team |
| `pr-orchestration` | [PR team](./teams.md#pr-team) | Creates `pr-*` team; handles ORCHESTRATION REQUESTs |
| `commit-workflow` | [Version-Control team](./teams.md#version-control-team) | Direct coordinator (chunker → executor) |
| `rfc-impl-compare-orchestration` | ad-hoc (code masters + PR + investigation) | No strict state machine |
| `claude-docs-workflow` | `claude-docs-generator` agent | Validates git, spawns generator, reports |
| `git-rebase` | Version-Control (standalone) | Safe two-pass rebase |

### Team-definition skills (5)

| Skill | Team |
|---|---|
| `investigation-team` | Investigation |
| `implementation-team` | Implementation |
| `debug-team` | Debug |
| `pr-team` | PR |
| `version-control-team` | Version-Control |

### Leader skills (4)

| Skill | Agent |
|---|---|
| `investigation-leader` | `investigation-leader` |
| `implementation-leader` | `implementation-leader` |
| `debug-leader` | `debug-leader` |
| `pr-leader` | `pr-leader` |

### Workflow-phase / capability skills assigned to agents (13)

| Skill | Agent | Phase |
|---|---|---|
| `investigation-planner` | `investigation-planner` | Plan |
| `investigate` | `investigator` | Execute |
| `investigation-summary` | `investigation-summarizer` | Summarize |
| `implementation-plan` | `implementation-planner` | Plan |
| `implementation` | `implementor` | Execute |
| `debug-plan` | `debug-planner` | Plan |
| `debug-execution` | `debug-executor` | Execute |
| `pr-review` | `pr-reviewer` | Review |
| `pr-comment-analysis` | `pr-comment-analyzer` | Analyze |
| `pr-mastery` | `pr-master` | Q&A |
| `commit-chunking` | `commit-chunker` | Chunk |
| `commit-execution` | `commit-executor` | Commit |
| `rfc-impl-compare` | `rfc-impl-comparator` | Compare |

### Standalone capability / reference skills (4)

| Skill | Type | Description |
|---|---|---|
| `claude-docs-generator` | Capability | Scans `.claude/`, writes Mermaid docs (this skill) |
| `pr-description-template` | Capability | Generates `pr-description.md` from branch vs base |
| `excalidraw-diagram` | Capability | Generates validated `.excalidraw` JSON diagrams |
| `error-report` | Reference | Canonical error-report markdown template (cross-team artifact) |

---

## User Skills (20)

Active user-level skills layered over every project. Grouped by purpose.

### Operating Discipline (7) — quality gates

Each corrects a named failure mode by forcing a question before proceeding.

| Skill | The gate it enforces |
|---|---|
| `cheapest-falsification` | "What's the cheapest move that could prove me wrong — and have I made it?" Fires before any load-bearing assertion |
| `premise-check-before-execute` | "Is the thing I'm about to execute actually needed?" Fires before executing (perpendicular to falsification) |
| `verification-theater` | Before calling anything "tested", ensure the check can actually fail against reality |
| `verify-claims-before-writeup` | At a claim-dense document's publish gate, run falsification per claim |
| `scrutinize-the-frame` | Before "settled / out of scope", aim doubt at the load-bearing assumption itself |
| `first-principles-tool-fit` | 4-step checklist before recommending a tool/primitive; blocks narrative-coherence substitution |
| `simplest-path-first` | Minimum existing-vs-new fields? Is there a simpler path? Before any implementation |

### Role / Orchestration (3)

| Skill | Role |
|---|---|
| `agent-operating-principles` | **Mandatory pre-step for all engineering work.** 5 rules (rag-first, task-cli continuity, inbox checks, tier-aware routing, cheapest-falsification); defines kickoff sequence + spawn-preamble; routes to the orchestration skills |
| `director` | Team-lead role; talks to the user, queues tasks, spawns one PM per task, adjudicates cross-PM conflicts; does no tactical work |
| `project-manager` | PM agent (`pm-*`); owns one task end-to-end, reports up only milestones/blockers/adjudication; spawns its own tactical sub-agents |

### RAG & Knowledge (3)

| Skill | Status |
|---|---|
| `txtai` | **Sole RAG source of truth** (Kaan-mandated 2026-06-25); 3 partitions (notes :8001, cloudgrid :8002, external-docs :8003); query via `task rag` CLI only |
| `ragie` | **Deprecated** (retiring ~2026-06-29); body redirects to txtai; kept for historical reference |
| `event-log` | Log/query structured events to a per-project log; auto-triggers at milestones |

### Task & Sync (2)

| Skill | Purpose |
|---|---|
| `task-cli` | Unified `tasks` CLI (taskd daemon): tasks, features, goals, journal, plans, pomodoros, agent-bus. Sole task tracker for this repo |
| `sync-orchestrator` | Controls the `notes-sync` daemon (auto commit/push/RAG-sync); pause/resume with reference-counted tokens |

### Domain / Deploy (2)

| Skill | Purpose |
|---|---|
| `catalyst-deploy-ammp` | Operate the `catalyst-deploy ammp` Go CLI for all AWS Marketplace operations |
| `diagrid-cli-switcher` | Switch parallel stable/local `diagrid` CLI binaries |

### Writing & UI (2)

| Skill | Purpose |
|---|---|
| `humanizer` | Strip AI-writing patterns from developer-facing text; mandatory on PR/review/Slack text before posting |
| `impeccable` | Design, audit, polish production-grade frontend UI; pairs with `frontend-design` |

### Discovery (1)

| Skill | Purpose |
|---|---|
| `find-skills` | Discover and install skills from the open ecosystem when you ask "is there a skill for X" |

---

## Notes

- **Ignored:** `agent-operating-principles-workspace` and `cloudgrid-integration-testing-workspace` were skipped (directories ending in `-workspace` are skill-iteration scratch, not skill definitions).
- The user-level skill set also surfaces additional plugin/bundled skills in this session (caveman, ponytail, slack, firecrawl, frontend-design, etc.) that are not installed under `~/.claude/skills/` as standalone directories; this catalog documents the skills physically present in the scanned skill directories.
