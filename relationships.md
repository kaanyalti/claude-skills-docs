# Relationships

How the teams, agents, and orchestration layers connect.

## Cross-Team Communication

```mermaid
flowchart LR
    subgraph inv["Investigation Team"]
        inv_l["investigation-leader"]
    end
    subgraph impl["Implementation Team"]
        impl_l["implementation-leader"]
    end
    subgraph dbg["Debug Team"]
        dbg_l["debug-leader"]
    end
    subgraph pr["PR Team"]
        pr_l["pr-leader"]
    end
    subgraph vc["Version-Control Team"]
        vc_l["version-control-leader"]
    end

    impl_l -->|"mandatory pre-plan"| inv_l
    impl_l -->|"investigation-only RCA"| dbg_l
    impl_l -->|"after validation"| vc_l
    pr_l -->|"deeper research"| inv_l
    pr_l -.->|"ORCHESTRATION REQUEST (own team)"| impl_l
    dbg_l -->|"full-lifecycle fix borrows"| impl_l
```

Solid arrows are leader-mediated SPAWN REQUESTs (the requested team joins the caller's orchestration). The dashed PR→Implementation arrow is an **ORCHESTRATION REQUEST**: the orchestrator spawns a standalone `general-purpose` agent that runs `implementation-orchestration` with its **own** separate team; results are relayed back to `pr-leader`.

## Orchestration → Leader Spawn Graph

Every orchestration skill spawns exactly one leader, then services that leader's spawn requests.

```mermaid
flowchart TB
    user(["User Request"])
    aop["agent-operating-principles<br/>router"]

    inv_o["investigation-orchestration"]
    impl_o["implementation-orchestration"]
    dbg_o["debugging"]
    pr_o["pr-orchestration"]
    docs_o["claude-docs-workflow"]

    inv_l["investigation-leader"]
    impl_l["implementation-leader"]
    dbg_l["debug-leader"]
    pr_l["pr-leader"]
    docs_a["claude-docs-generator"]

    user --> aop
    aop -->|investigate| inv_o --> inv_l
    aop -->|implement| impl_o --> impl_l
    aop -->|debug| dbg_o --> dbg_l
    aop -->|PR| pr_o --> pr_l
    aop -->|document| docs_o --> docs_a
```

## Agent Spawn / Request Graph

Who creates or requests whom. Leaders "request up" to their orchestrator (shown collapsed); phase agents may fan out sub-agents.

```mermaid
flowchart TB
    director["director"]
    pm["project-manager (pm-*)"]

    director -->|spawns| pm

    pm -->|routes to| impl_l["implementation-leader"]
    impl_l -->|requests| inv_l["investigation-leader"]
    impl_l -->|requests| impl_p["implementation-planner"]
    impl_l -->|requests| implementor["implementor"]
    impl_l -->|requests| dbg_l["debug-leader"]
    impl_l -->|requests| vc_l["version-control-leader"]

    inv_l -->|requests| inv_p["investigation-planner"]
    inv_l -->|requests| investigator["investigator"]
    inv_l -->|requests| summarizer["investigation-summarizer"]

    dbg_l -->|requests| dbg_p["debug-planner"]
    dbg_l -->|requests| dbg_e["debug-executor"]

    vc_l -->|spawns| chunker["commit-chunker"]
    vc_l -->|spawns| executor["commit-executor"]

    impl_p -.->|fan-out| testplanners["test planners (ext)"]
    investigator -.->|"one per plan"| subagents["sub-agents"]
```

## Dependency Summary — Critical-Path Agents

Agents that many workflows depend on (high in-degree). A change to these ripples widely:

| Agent | Depended on by | Why it's critical |
|---|---|---|
| `investigation-leader` | Implementation, PR, Debug (full-lifecycle), RFC-compare | Investigation is the mandatory first move for implementation and a research dependency for PR and RFC-compare |
| `implementation-leader` | Debug (full-lifecycle), PR (orchestration delegation) | The fix cycle and PR code-change reactions both route through implementation |
| `debug-leader` | Implementation (every validation failure) | Dual-mode; the implementation debug loop calls it up to 5×/feature |
| `version-control-leader` | Implementation (post-validation), PR (post-impl) | Sole path to clean commits |
| `agent-operating-principles` | Every top-level request | The router + spawn-preamble source for all tiers |

**Shared invariants across the graph:**

1. Leaders never use the `Agent` tool — all spawning is request-up/spawn-down (except `commit-workflow`, a direct coordinator).
2. `isolation: worktree` is mandatory for every implementation/debug planner and implementor, enforced at the orchestrator regardless of the request.
3. `SendMessage` is the only inter-agent channel; plain text output is invisible to teammates.
4. Cross-team contact defaults through leaders; direct teammate contact needs explicit leader authorization.
5. Iteration ceilings: **5** debug-implement iterations, **3** investigation rounds, then escalate.
