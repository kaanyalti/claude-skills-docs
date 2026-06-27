# Skill ↔ Agent Map

How project skills bind to the 18 defined agents. (User-level skills are capabilities invoked inline by any agent and are catalogued in [skills-catalog.md](./skills-catalog.md); they are not bound to specific agents.)

## Assignment Matrix

Each agent is the executor of exactly one phase skill, and leaders/team skills layer on top.

```mermaid
flowchart LR
    subgraph inv_skills["Investigation skills"]
        s_il["investigation-leader"]
        s_ip["investigation-planner"]
        s_iv["investigate"]
        s_is["investigation-summary"]
    end
    subgraph inv_agents["Investigation agents"]
        a_il["investigation-leader"]
        a_ip["investigation-planner"]
        a_iv["investigator"]
        a_is["investigation-summarizer"]
    end
    s_il --> a_il
    s_ip --> a_ip
    s_iv --> a_iv
    s_is --> a_is

    subgraph impl_skills["Implementation skills"]
        s_pl["implementation-plan"]
        s_im["implementation"]
    end
    subgraph impl_agents["Implementation agents"]
        a_pl["implementation-planner"]
        a_im["implementor"]
    end
    s_pl --> a_pl
    s_im --> a_im

    subgraph dbg_skills["Debug skills"]
        s_dp["debug-plan"]
        s_de["debug-execution"]
        s_dl["debug-leader"]
    end
    subgraph dbg_agents["Debug agents"]
        a_dp["debug-planner"]
        a_de["debug-executor"]
        a_dl["debug-leader"]
    end
    s_dp --> a_dp
    s_de --> a_de
    s_dl --> a_dl
```

```mermaid
flowchart LR
    subgraph pr_skills["PR skills"]
        s_pr["pr-review"]
        s_pc["pr-comment-analysis"]
        s_pm["pr-mastery"]
        s_prl["pr-leader"]
    end
    subgraph pr_agents["PR agents"]
        a_pr["pr-reviewer"]
        a_pc["pr-comment-analyzer"]
        a_pm["pr-master"]
        a_prl["pr-leader"]
    end
    s_pr --> a_pr
    s_pc --> a_pc
    s_pm --> a_pm
    s_prl --> a_prl

    subgraph vc_skills["VC skills"]
        s_cw["commit-workflow"]
        s_cc["commit-chunking"]
        s_ce["commit-execution"]
        s_gr["git-rebase"]
    end
    subgraph vc_agents["VC agents"]
        a_vl["version-control-leader"]
        a_ck["commit-chunker"]
        a_ex["commit-executor"]
    end
    s_cw --> a_vl
    s_gr --> a_vl
    s_cc --> a_ck
    s_ce --> a_ex

    subgraph misc_skills["Standalone skills"]
        s_rfc["rfc-impl-compare"]
        s_docs["claude-docs-generator"]
    end
    subgraph misc_agents["Standalone agents"]
        a_rfc["rfc-impl-comparator"]
        a_docs["claude-docs-generator"]
    end
    s_rfc --> a_rfc
    s_docs --> a_docs
```

## Skill Catalog (by type)

| Skill | Type | Bound agent(s) |
|---|---|---|
| `investigation-orchestration` | orchestration | (spawns investigation-leader) |
| `implementation-orchestration` | orchestration | (spawns implementation-leader) |
| `debugging` | orchestration | (spawns debug-leader) |
| `pr-orchestration` | orchestration | (spawns pr-leader) |
| `commit-workflow` | orchestration | version-control-leader |
| `rfc-impl-compare-orchestration` | orchestration | (coordinates code masters, pr-reviewer, investigation) |
| `claude-docs-workflow` | orchestration | (spawns claude-docs-generator) |
| `git-rebase` | workflow | version-control-leader |
| `investigation-team` | team-definition | all investigation agents |
| `implementation-team` | team-definition | all implementation agents |
| `debug-team` | team-definition | all debug agents |
| `pr-team` | team-definition | all PR agents |
| `version-control-team` | team-definition | all VC agents |
| `investigation-leader` | leader | investigation-leader |
| `implementation-leader` | leader | implementation-leader |
| `debug-leader` | leader | debug-leader |
| `pr-leader` | leader | pr-leader |
| `investigation-planner` | phase | investigation-planner |
| `investigate` | phase | investigator |
| `investigation-summary` | phase | investigation-summarizer |
| `implementation-plan` | phase | implementation-planner |
| `implementation` | phase | implementor |
| `debug-plan` | phase | debug-planner |
| `debug-execution` | phase | debug-executor |
| `pr-review` | phase | pr-reviewer |
| `pr-comment-analysis` | phase | pr-comment-analyzer |
| `pr-mastery` | capability | pr-master |
| `commit-chunking` | phase | commit-chunker |
| `commit-execution` | phase | commit-executor |
| `rfc-impl-compare` | capability | rfc-impl-comparator |
| `claude-docs-generator` | capability | claude-docs-generator |
| `pr-description-template` | capability | (version-control-leader, optional) |
| `excalidraw-diagram` | capability | (any agent) |
| `error-report` | reference | (cross-team template) |

## Agent Catalog

All 18 defined agents share `permissionMode: acceptEdits`; none pins a `model:` in frontmatter.

| Agent | Team | Role | Skill(s) | Spawns / requests |
|---|---|---|---|---|
| `investigation-leader` | Investigation | Leader | investigation-leader, investigation-team | planner, investigator, summarizer (via orch) |
| `investigation-planner` | Investigation | Planner | investigation-planner | sub-agents (parallelize) |
| `investigator` | Investigation | Investigator | investigate | one sub-agent per plan |
| `investigation-summarizer` | Investigation | Summarizer | investigation-summary | sub-agents (parallelize) |
| `implementation-leader` | Implementation | Leader | implementation-leader, implementation-team | inv-leader, planner, implementor, debug-leader, vc-leader, test planners (via orch) |
| `implementation-planner` | Implementation | Planner | implementation-plan | test planners, investigation team |
| `implementor` | Implementation | Implementor | implementation, error-report | investigation-team teammates on blockers |
| `debug-leader` | Debug | Leader | debug-leader, debug-team, error-report | debug-planner, debug-executor; impl-planner + implementor (full-lifecycle) |
| `debug-planner` | Debug | Planner | debug-plan | code masters (ext) |
| `debug-executor` | Debug | Executor | debug-execution | code masters (ext) |
| `pr-leader` | PR | Leader | pr-leader, pr-team | pr-reviewer, pr-comment-analyzer, pr-master; impl-orchestration (request) |
| `pr-reviewer` | PR | Reviewer | pr-review | sub-agents; investigation team |
| `pr-comment-analyzer` | PR | Analyzer | pr-comment-analysis | sub-agents; investigation team |
| `pr-master` | PR | Specialist | pr-mastery | none |
| `version-control-leader` | Version-Control | Leader | commit-workflow, git-rebase | commit-chunker, commit-executor |
| `commit-chunker` | Version-Control | Chunker | commit-chunking | none |
| `commit-executor` | Version-Control | Executor | commit-execution | none |
| `claude-docs-generator` | Standalone | Specialist | claude-docs-generator | none |
| `rfc-impl-comparator` | Standalone | Comparator | rfc-impl-compare | pr-reviewer, investigation team (via supervisor) |

### Referenced external agents (not defined under `.claude/agents/`)

`cloudgrid-code-master`, `dapr-code-master`, `cloudgrid-unit-test-planner`, `cloudgrid-integration-test-planner`, `cloudgrid-e2e-test-planner`, `manual-test-planner`, `manual-test-builder`. Named by the implementation/debug/PR skills but resolved at spawn time from project configuration.
