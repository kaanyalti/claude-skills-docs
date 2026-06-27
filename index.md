# Claude Code Setup — Documentation

> **Generated:** 2026-06-27T19:48:45Z
> **Commit:** `596445351a6b4ee9a2ba230e32cddb58051b6361`
> **Mode:** First-time generation (full scan)
> **Visualization backend:** Mermaid

Living documentation of this project's Claude Code setup — every skill, agent, team, and workflow discovered under `.claude/` (project scope) and the active user-level skills under `~/.claude/skills/`.

## Summary Statistics

| Metric | Count |
|---|---|
| **Skills** | 54 (34 project + 20 user) |
| **Agents (defined)** | 18 |
| **Agents (referenced, external)** | 7 |
| **Teams** | 5 |
| **Orchestration workflows** | 8 |

The 7 referenced-but-undefined agents (`cloudgrid-code-master`, `dapr-code-master`, `cloudgrid-unit-test-planner`, `cloudgrid-integration-test-planner`, `cloudgrid-e2e-test-planner`, `manual-test-planner`, `manual-test-builder`) are named by skills/agents in this repo but their definition files are not present under `.claude/agents/`. They are project-configured and resolved at spawn time. They appear with dashed borders in diagrams.

## High-Level Architecture

```mermaid
flowchart TB
    user(["User Request"])

    subgraph discipline["Operating Discipline (user skills)"]
        aop["agent-operating-principles<br/>mandatory pre-step / router"]
    end

    subgraph orch["Orchestration Entry Points (skills)"]
        inv_o["investigation-orchestration"]
        impl_o["implementation-orchestration"]
        dbg_o["debugging"]
        pr_o["pr-orchestration"]
        vc_o["commit-workflow"]
    end

    subgraph teams["Agent Teams"]
        inv["Investigation Team"]
        impl["Implementation Team"]
        dbg["Debug Team"]
        pr["PR Team"]
        vc["Version-Control Team"]
    end

    subgraph standalone["Standalone Agents / Skills"]
        docs["claude-docs-generator"]
        rfc["rfc-impl-comparator"]
    end

    user --> aop
    aop --> orch
    inv_o --> inv
    impl_o --> impl
    dbg_o --> dbg
    pr_o --> pr
    vc_o --> vc

    impl -.->|"mandatory pre-plan"| inv
    impl -.->|"on failure"| dbg
    impl -.->|"after validation"| vc
    pr -.->|"deeper research"| inv
    pr -.->|"orchestration delegation"| impl
    dbg -.->|"full-lifecycle fix"| impl
```

## Navigation

| Document | Contents |
|---|---|
| [skills-catalog.md](./skills-catalog.md) | **Full catalog of all 54 skills** grouped by category (the primary skills reference) |
| [teams.md](./teams.md) | The 5 agent teams — composition diagrams, member tables, communication protocols |
| [workflows.md](./workflows.md) | BPMN-style workflow diagrams for each orchestration workflow |
| [skill-agent-map.md](./skill-agent-map.md) | Skill-to-agent assignment matrix + agent catalog |
| [relationships.md](./relationships.md) | Cross-team communication, agent spawn graph, critical-path dependencies |

## The Three-Tier Delegation Model

Above the teams sits a role hierarchy defined by user-level skills:

```mermaid
flowchart TB
    director["director<br/>talks to user, queues tasks"]
    pm["project-manager (pm-*)<br/>owns one task end-to-end"]
    tac["tactical sub-agents<br/>planners, implementors, investigators"]

    director -->|"spawns one PM per task"| pm
    pm -->|"spawns + routes to orchestration"| tac
    pm -.->|"reports milestones/blockers up"| director
```

`agent-operating-principles` is the entry gate for all tiers — it defines the spawn-preamble (variant A for tactical agents, variant B for PM/leader agents) and routes top-level requests to the correct orchestration skill.
