# Workflows

Eight orchestration workflows drive this setup. Each is triggered by a class of user request and routed (via `agent-operating-principles`) to an entry-point skill that spins up a team or runs a self-contained capability.

| Workflow | Entry skill | Team | Trigger |
|---|---|---|---|
| [Investigation](#investigation-workflow) | `investigation-orchestration` | Investigation | "investigate / figure out how X works" |
| [Implementation](#implementation-workflow) | `implementation-orchestration` | Implementation | "build / implement / test X" |
| [Debug](#debug-workflow) | `debugging` | Debug | error reports, failures, "why is this broken" |
| [PR](#pr-workflow) | `pr-orchestration` | PR | a PR URL + "review / address comments" |
| [Version Control](#version-control-workflow) | `commit-workflow` | Version-Control | "commit my changes" |
| [Git Rebase](#git-rebase-workflow) | `git-rebase` | Version-Control | "rebase onto main" |
| [RFC ↔ Impl Compare](#rfc-impl-compare-workflow) | `rfc-impl-compare-orchestration` | (ad-hoc) | "compare this RFC to its implementation" |
| [Claude Docs](#claude-docs-workflow) | `claude-docs-workflow` | (standalone) | "document my .claude setup" |

BPMN legend: `([rounded])` = start/end event · `["rect"]` = task · `{"diamond"}` = exclusive gateway · `-->` = sequence flow · `-.->` = message/cross-team flow · arrow back = iteration loop.

---

## Investigation Workflow

**Trigger:** user wants to understand how something works or research a topic. Top-level only — subagents request investigation from their orchestrator instead.

```mermaid
flowchart TB
    start(["Investigation request"])
    decompose["Leader: DECOMPOSE into topics"]
    fork{" "}
    plan_a["Planner (topic A)"]
    plan_b["Planner (topic B)"]
    review_plans["Leader: REVIEW_PLANS"]
    fork2{" "}
    inv_a["Investigator (plan A)"]
    inv_b["Investigator (plan B)"]
    review{"New items<br/>and round < 3?"}
    summarize["Summarizer: SUMMARY.md"]
    done(["SUMMARY.md delivered"])

    start --> decompose --> fork
    fork --> plan_a --> review_plans
    fork --> plan_b --> review_plans
    review_plans --> fork2
    fork2 --> inv_a --> review
    fork2 --> inv_b --> review
    review -->|yes| decompose
    review -->|no| summarize --> done
```

**Narrative:** the leader decomposes the kickoff into topics, spawns parallel planners (one per topic), reviews their plans, then spawns parallel investigators (one per plan). Results feed a review gate that may trigger another round. After at most **3 rounds**, the summarizer produces a self-contained `SUMMARY.md`.

**Iteration limit:** 3 rounds. Remaining items in round 3 are documented, not re-investigated.

---

## Implementation Workflow

**Trigger:** user wants to build, implement, prototype, or test something (from a spec, RFC, bug report, or description).

```mermaid
flowchart TB
    start(["Implementation request"])

    subgraph impl_lane["Implementation Team"]
        decompose["DECOMPOSE"]
        delegate_plan["DELEGATE_PLANNING (worktree)"]
        tests["REQUEST tests: unit + integration + e2e"]
        implement["DELEGATE_IMPLEMENTATION (worktree)"]
        validate{"Validation<br/>passed?"}
        iter{"Iteration<br/>< 5?"}
        commits["DELEGATE_COMMITS"]
        report(["Validated changes"])
    end

    subgraph inv_lane["Investigation Team"]
        investigate["Mandatory investigation"]
    end

    subgraph dbg_lane["Debug Team"]
        debug["debug-leader (investigation-only): RCA"]
    end

    escalate(["Escalate to orchestrator"])

    start --> decompose
    decompose -.->|"mandatory"| investigate
    investigate -.-> delegate_plan
    delegate_plan --> tests --> implement --> validate
    validate -->|yes| commits --> report
    validate -->|no| iter
    iter -->|yes| debug
    iter -->|no| escalate
    debug -.-> delegate_plan
```

**Narrative:** investigation is always the first move. The planner produces a dry-run plan and spawns all three cloudgrid test planners in parallel. The implementor executes in an isolated worktree. On validation failure, the debug team runs an investigation-only RCA, then the cycle re-plans and re-implements. After validation passes, the version-control team commits.

**Iteration limit:** 5 debug-implement iterations, then escalate. 3 investigation sub-rounds. Worktree isolation mandatory for every planner and implementor.

---

## Debug Workflow

**Trigger:** an error report, stack trace, failing CI run, crash, or "why is X broken".

```mermaid
flowchart TB
    start(["Error report"])
    capture["CAPTURE_ERROR"]
    plan["debug-planner: hypotheses"]
    execute["debug-executor: gather evidence"]
    enough{"Evidence<br/>sufficient?"}
    rca["SYNTHESIZE_RCA (leader)"]
    mode{"Full-lifecycle?"}
    fix["DELEGATE_FIX (impl-planner + implementor)"]
    fixed{"Fix validated?"}
    iter{"Iteration<br/>< 5?"}
    resolve["VALIDATE_AND_RESOLVE → RESOLUTION.md"]
    return_rca(["Return RCA path"])
    escalate(["Escalate"])
    done(["RESOLUTION.md"])

    start --> capture --> plan --> execute --> enough
    enough -->|"no, < 3 rounds"| plan
    enough -->|yes| rca --> mode
    mode -->|"no (investigation-only)"| return_rca
    mode -->|yes| fix --> fixed
    fixed -->|yes| resolve --> done
    fixed -->|no| iter
    iter -->|yes| plan
    iter -->|no| escalate
```

**Narrative:** the planner formulates 2–4 testable hypotheses; the executor gathers file:line evidence and returns verdicts. The leader synthesizes an RCA. In **investigation-only mode** (called by the implementation team) it stops here and returns the RCA path. In **full-lifecycle mode** it delegates a fix, validates, and writes `RESOLUTION.md`.

**Iteration limit:** 5 debug-implement iterations; up to 3 re-investigation rounds within RCA.

---

## PR Workflow

**Trigger:** a PR URL plus intent to review, analyze comments, or react to feedback. The leader picks one of three modes.

```mermaid
flowchart TB
    start(["PR URL + intent"])
    classify{"Mode?"}

    subgraph review_mode["REVIEW (R1-R5)"]
        r_review["pr-reviewer: artifacts"]
        r_master["pr-master: build mastery"]
        r_report(["Review report"])
        r_review --> r_master --> r_report
    end

    subgraph reaction_mode["COMMENT_REACTION (CR1-CR6)"]
        cr_analyze["pr-comment-analyzer"]
        cr_verify{"Verify: nit scan +<br/>category consistency"}
        cr_impl["ORCHESTRATION REQUEST → implementation"]
        cr_answers["generate answers"]
        cr_report(["Answers + changes"])
        cr_analyze --> cr_verify -->|ok| cr_impl --> cr_answers --> cr_report
    end

    subgraph analysis_mode["COMMENT_ANALYSIS (CA1-CA4)"]
        ca_analyze["pr-comment-analyzer"]
        ca_verify{"Verify"}
        ca_report(["comment-analysis.md"])
        ca_analyze --> ca_verify -->|ok| ca_report
    end

    start --> classify
    classify -->|review| r_review
    classify -->|react| cr_analyze
    classify -->|analyze| ca_analyze
```

**Narrative:** REVIEW fetches the diff and produces review artifacts plus a PR SME. COMMENT_REACTION classifies comments, verifies (mandatory nitpick-keyword scan + category consistency), then delegates code changes to a standalone implementation workflow and generates suggested answers. COMMENT_ANALYSIS stops at classification. **Never posts to GitHub** — output is local files for manual posting.

**Iteration limit:** none at PR level; the implementation sub-workflow keeps its 5-iteration limit.

---

## Version-Control Workflow

**Trigger:** "commit my changes", "chunk my commits".

```mermaid
flowchart TB
    start(["Commit request"])
    assess["ASSESS: git status / diff / log"]
    validate{"Validations<br/>provided + pass?"}
    triage{"Single cohesive<br/>change?"}
    fast["Fast path: stage + commit directly"]
    chunk["commit-chunker: logical chunks"]
    review["Review chunks"]
    exec["commit-executor: commit in order"]
    done(["Clean local commits"])
    stop(["Stop + report failure"])

    start --> assess --> validate
    validate -->|no| stop
    validate -->|yes| triage
    triage -->|yes| fast --> done
    triage -->|no| chunk --> review --> exec --> done
```

**Narrative:** assess the working tree, run any provided validations (stop on failure), then triage. A single cohesive change is committed directly; otherwise the chunker decomposes it (with partial-file patches), and after review the executor commits each chunk in order. Never pushes; every commit carries `Co-Authored-By`.

**Iteration limit:** none. Stops on any error.

---

## Git Rebase Workflow

**Trigger:** "rebase onto main", "sync with main", "bring my branch up to date".

```mermaid
flowchart TB
    start(["Rebase request"])
    gather{"Working tree<br/>clean?"}
    update["Update main (upstream if exists)"]
    backup["Create backup branch"]
    rebase_b["Rebase backup"]
    val_b{"Backup validates?"}
    plan["Write rebase plan doc"]
    rebase_r["Rebase real feature branch"]
    val_r{"Real branch validates?"}
    cleanup["Delete backup"]
    done(["Rebased branch"])
    stop(["Stop, keep backup"])

    start --> gather
    gather -->|no| stop
    gather -->|yes| update --> backup --> rebase_b --> val_b
    val_b -->|no| stop
    val_b -->|yes| plan --> rebase_r --> val_r
    val_r -->|no| stop
    val_r -->|yes| cleanup --> done
```

**Narrative:** a safe two-pass rebase. The backup branch is rebased and validated first (unit + integration + linter); only then is the real branch rebased and re-validated. The backup is deleted only after all validations pass. Never squashes (all original commits preserved), never pushes. Conflict principle: feature-branch intent wins.

**Iteration limit:** none; stops and keeps the backup on any failure.

---

## RFC ↔ Impl Compare Workflow

**Trigger:** "compare this RFC to its implementation and flag drift".

```mermaid
flowchart TB
    start(["RFC + implementation locations"])
    coordinate["rfc-impl-compare-orchestration (leader)"]
    fork{" "}
    cg["cloudgrid-code-master"]
    dapr["dapr-code-master"]
    rev["pr-reviewer"]
    inv["investigation team"]
    compare["rfc-impl-comparator: comparison doc"]
    done(["Alignment + drift, 3 options each"])

    start --> coordinate --> fork
    fork --> cg --> compare
    fork --> dapr --> compare
    fork --> rev --> compare
    fork --> inv --> compare
    compare --> done
    coordinate -.->|"shut down members"| done
```

**Narrative:** a lighter orchestration with no strict state machine. The leader coordinates code masters, a PR reviewer, and the investigation team to gather context, then the comparator documents each drift point with three resolution options (update RFC / update implementation / change both).

**Iteration limit:** none defined; leader explicitly shuts down all members when done.

---

## Claude Docs Workflow

**Trigger:** "document my .claude setup", "diagram my teams", "generate docs" (this very workflow).

```mermaid
flowchart TB
    start(["Docs request"])
    gate{".claude/ in<br/>git repo?"}
    spawn["Spawn claude-docs-generator agent"]
    change{"Metadata exists +<br/>no changes?"}
    scan["Scan agents + skills"]
    analyze["Analyze teams, workflows, relationships"]
    generate["Generate .claude/docs/ + Mermaid diagrams"]
    uptodate(["Report: up to date"])
    done(["Report: files + counts, first-time vs incremental"])
    fail(["Stop: not a git repo"])

    start --> gate
    gate -->|no| fail
    gate -->|yes| spawn --> change
    change -->|yes| uptodate
    change -->|no| scan --> analyze --> generate --> done
```

**Narrative:** a lightweight wrapper that validates the git prerequisite, spawns the `claude-docs-generator` agent, and reports results. The generator does change detection (via `.generation-metadata.json`), scans agents/skills, builds the relationship model, and writes the docs. Skips `-workspace` directories.

**Iteration limit:** none.
