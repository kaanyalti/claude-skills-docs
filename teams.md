# Teams

This setup defines **5 agent teams**. Every team follows a shared architecture:

- **Request up, spawn down** — leaders never call the `Agent` tool directly. They send structured SPAWN REQUESTs to their orchestrator, which spawns teammates onto the team.
- **SendMessage only** — inter-agent communication is exclusively via `SendMessage`; plain text output is invisible to teammates.
- **Delegation is absolute** — leaders never do domain work (no reading source, no writing code, no investigating).
- **Cross-team default through leaders** — direct teammate-to-teammate contact requires explicit leader authorization.

> Agents drawn with a **dashed border** are referenced by these teams but are not defined under `.claude/agents/` (project-configured, resolved at spawn time).

---

## Investigation Team

Entry point: [`investigation-orchestration`](./workflows.md#investigation-workflow) skill.

```mermaid
flowchart TB
    subgraph inv["Investigation Team"]
        leader["investigation-leader<br/>state machine, decomposes topics"]
        planner["investigation-planner<br/>builds investigation plans"]
        investigator["investigator<br/>executes plans, gathers evidence"]
        summarizer["investigation-summarizer<br/>writes SUMMARY.md"]

        leader --> planner
        planner --> investigator
        investigator --> summarizer
        investigator -.->|"≤3 rounds"| leader
    end
```

| Agent | Role | Skill | Description |
|---|---|---|---|
| `investigation-leader` | Leader | `investigation-leader` | Decomposes kickoff into topics, runs up to 3 rounds of parallel planning + investigation, gates on final SUMMARY.md |
| `investigation-planner` | Planner | `investigation-planner` | Reads document/topic, gathers context, writes one or more plan files |
| `investigator` | Investigator | `investigate` | Executes plans, fans out one sub-agent per plan, produces proc-doc + result |
| `investigation-summarizer` | Summarizer | `investigation-summary` | Reads all artifacts, produces self-contained SUMMARY.md |

**Protocol:** leader-mediated. Parallel planners (one per topic) and parallel investigators (one per plan) are spawned in single messages. **Iteration limit: 3 rounds** — remaining items are documented rather than triggering a 4th round.

---

## Implementation Team

Entry point: [`implementation-orchestration`](./workflows.md#implementation-workflow) skill. The largest team; pulls in the investigation, debug, and version-control teams.

```mermaid
flowchart TB
    subgraph impl["Implementation Team"]
        leader["implementation-leader<br/>9-state machine"]
        inv_leader["investigation-leader<br/>mandatory pre-plan"]
        planner["implementation-planner<br/>detailed plan + code specs"]
        implementor["implementor<br/>executes plan + tests"]
        dbg_leader["debug-leader<br/>investigation-only on failure"]
        vc_leader["version-control-leader<br/>commits validated work"]

        ut["cloudgrid-unit-test-planner"]:::ext
        it["cloudgrid-integration-test-planner"]:::ext
        et["cloudgrid-e2e-test-planner"]:::ext
        mt["manual-test-planner"]:::ext
        mb["manual-test-builder"]:::ext

        leader --> inv_leader
        leader --> planner
        planner --> ut
        planner --> it
        planner --> et
        planner -.->|conditional| mt
        leader --> implementor
        implementor -.->|"failure, ≤5 iters"| dbg_leader
        dbg_leader -.-> planner
        implementor --> mb
        leader --> vc_leader
    end
    classDef ext stroke-dasharray: 5 5
```

| Agent | Role | Skill | Description |
|---|---|---|---|
| `implementation-leader` | Leader | `implementation-leader` | 9-state lifecycle: investigation → planning → tests → implementation → debug loop → commits |
| `investigation-leader` | Pre-plan investigator | (investigation team) | Mandatory codebase investigation before every planning cycle |
| `implementation-planner` | Planner | `implementation-plan` | Dry-run plan with code specs; spawns all 3 test planners |
| `cloudgrid-unit-test-planner` | Test planner (ext) | — | Unit test strategy (mandatory) |
| `cloudgrid-integration-test-planner` | Test planner (ext) | — | Integration test strategy (mandatory) |
| `cloudgrid-e2e-test-planner` | Test planner (ext) | — | E2E test strategy (mandatory) |
| `manual-test-planner` | Test planner (ext) | — | Manual test plan (conditional: API-visible / multi-service / migration) |
| `implementor` | Implementor | `implementation` | Executes plan + all test plans; emits error report on failure |
| `manual-test-builder` | Test builder (ext) | — | Builds and runs manual tests post-implementation |
| `debug-leader` | Debug (investigation-only) | `debug-leader` | RCA on validation failures |
| `version-control-leader` | VC leader | `commit-workflow` | Chunks and commits validated changes |

**Protocol:** leader-mediated. **Worktree isolation (`isolation: worktree`) is mandatory** for every planner and implementor — enforced by the orchestrator even if omitted from the request. **Iteration limits: 5 debug-implement iterations, 3 investigation sub-rounds.** Mandatory rules: investigation always precedes planning; all 3 cloudgrid test planners run per feature, no exceptions.

---

## Debug Team

Entry point: [`debugging`](./workflows.md#debug-workflow) skill. Operates in two modes.

```mermaid
flowchart TB
    subgraph dbg["Debug Team"]
        leader["debug-leader<br/>7-state machine, two modes"]
        planner["debug-planner<br/>hypothesis-driven plans"]
        executor["debug-executor<br/>evidence at file:line"]

        impl_planner["implementation-planner<br/>full-lifecycle fix"]
        implementor["implementor<br/>full-lifecycle fix"]

        leader --> planner
        planner --> executor
        executor -.->|"≤3 re-investigation rounds"| leader
        leader -.->|"full-lifecycle only"| impl_planner
        impl_planner --> implementor
        implementor -.->|"≤5 iters"| leader
    end
```

| Agent | Role | Skill | Description |
|---|---|---|---|
| `debug-leader` | Leader | `debug-leader` | 7-state machine; coordinates RCA → fix → validate |
| `debug-planner` | Planner | `debug-plan` | 2–4 testable hypotheses, file:line specificity |
| `debug-executor` | Executor | `debug-execution` | Runs plan, returns Confirmed/Eliminated/Partial/Inconclusive verdicts with evidence |
| `implementation-planner` / `implementor` | Fix cycle (full-lifecycle) | (implementation team) | Borrowed for the fix loop when debug-leader runs full-lifecycle |

**Modes:**
- **Full-lifecycle** (entered via `debugging` or direct user invocation): runs all 7 states, writes `RESOLUTION.md`, coordinates implementation-team members for the fix.
- **Investigation-only** (spawned by `implementation-leader` in its debug loop): runs states 1–4, returns the RCA path.

**Protocol:** request-up/spawn-down; debug-leader never uses the `Agent` tool. **Iteration limits: 5 debug-implement iterations; up to 3 re-investigation rounds within RCA.**

---

## PR Team

Entry point: [`pr-orchestration`](./workflows.md#pr-workflow) skill. Three workflow modes. **Never posts to GitHub** — all output is local artifacts for manual review.

```mermaid
flowchart TB
    subgraph pr["PR Team"]
        leader["pr-leader<br/>3 modes, state machines"]
        reviewer["pr-reviewer<br/>diff + metadata review"]
        analyzer["pr-comment-analyzer<br/>classifies all comments"]
        master["pr-master<br/>per-PR SME"]

        leader --> reviewer
        leader --> analyzer
        leader --> master
    end

    impl_o["implementation-orchestration<br/>standalone, own team"]
    inv_l["investigation-leader<br/>deeper research"]

    leader -.->|"ORCHESTRATION REQUEST"| impl_o
    leader -.->|"SPAWN REQUEST"| inv_l
```

| Agent | Role | Skill | Description |
|---|---|---|---|
| `pr-leader` | Leader | `pr-leader` | Routes REVIEW / COMMENT_REACTION / COMMENT_ANALYSIS modes; verifies artifacts |
| `pr-reviewer` | Reviewer | `pr-review` | Fetches diff/metadata; behavior differs for Kaan-authored vs other PRs |
| `pr-comment-analyzer` | Analyzer | `pr-comment-analysis` | Classifies every comment (Code Change / Clarification / Acknowledgment) |
| `pr-master` | Specialist (SME) | `pr-mastery` | Reads review artifacts, answers evidence-backed questions |

**Protocol:** leader-mediated for review work. Implementation is delegated via **ORCHESTRATION REQUEST** — the orchestrator spawns a standalone `general-purpose` agent running `implementation-orchestration` with its own separate team (it does **not** join the PR team). Hard constraints: every comment addressed, nitpicks count as code changes, evidence-backed claims only.

---

## Version-Control Team

Entry point: [`commit-workflow`](./workflows.md#version-control-workflow) skill or the `version-control-leader` agent.

```mermaid
flowchart TB
    subgraph vc["Version-Control Team"]
        leader["version-control-leader<br/>commit-workflow + git-rebase"]
        chunker["commit-chunker<br/>logical chunks + patches"]
        executor["commit-executor<br/>stages + commits in order"]

        leader --> chunker
        chunker --> executor
    end
```

| Agent | Role | Skill | Description |
|---|---|---|---|
| `version-control-leader` | Leader | `commit-workflow`, `git-rebase` | Produces clean local commits; runs rebases; never pushes |
| `commit-chunker` | Chunker | `commit-chunking` | Groups uncommitted changes into logical chunks, supports partial-file staging via patches |
| `commit-executor` | Executor | `commit-execution` | Stages (full/patch/new/deleted) and commits in order; never pushes, amends, or skips hooks |

**Protocol:** unlike the other teams, `commit-workflow` is a **direct coordinator** — it spawns chunker then executor directly rather than via request-up/spawn-down. **Fast path:** single cohesive change committed directly. **Standard path:** chunker → review → executor. Every commit carries the `Co-Authored-By` trailer; nothing is ever pushed.

---

## Standalone Agents

Two defined agents do not belong to any team:

```mermaid
flowchart TB
    subgraph standalone["Standalone Agents"]
        docs["claude-docs-generator<br/>scans .claude/, writes docs"]
        rfc["rfc-impl-comparator<br/>RFC vs implementation"]
    end

    inv["Investigation Team"]
    prr["pr-reviewer"]

    rfc -.->|"requests review"| prr
    rfc -.->|"requests research"| inv
```

| Agent | Role | Skill | Connects to |
|---|---|---|---|
| `claude-docs-generator` | Documentation specialist | `claude-docs-generator` | None — self-contained scan + generate |
| `rfc-impl-comparator` | Comparator | `rfc-impl-compare` | Requests `pr-reviewer` and investigation-team members via its supervisor when PR links are provided |
