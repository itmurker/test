---
title: Milestones and Tasks
type: delivery-plan
status: active
tags:
  - helios
  - milestones
  - tasks
created: 2026-02-22
updated: 2026-02-23
---

# Milestones and Tasks

## Kanban Board Baseline

- Active board file default: [[01-Milestone]]
- Runtime selector source: `.helios/project.json -> active_milestone_file`
- Plugin: Obsidian Kanban (`obsidian-kanban`)
- Board mode marker in frontmatter:

```yaml
---
kanban-plugin: board
---
```

### Standard Columns

| Column | Purpose |
|---|---|
| `DRAFT` | Codex intake queue before PM normalization. |
| `TODO` | Next actionable tasks ready to start. |
| `INPROGRESS` | Tasks in active implementation flow. |
| `QA` | Tasks under QA validation. |
| `MERGE_READY` | QA-passed tasks waiting for TechLead merge. |
| `COMPLETED` | Finished tasks merged to `develop` and closed. |

### Card Format Rules

- Each column is a markdown heading (`## COLUMN_NAME`).
- Each card is a markdown task item under that heading.
- Card text SHOULD start with an ID when available (`M-###`, `FR-###`, `NFR-###`, `API-###`, `UI-###`, `TASK-####`).
- Card text SHOULD include at least one wiki-link to related specs in `Docs/<file-name>`.
- Optional inline metadata formats: `[key:: value]`, `(@YYYY-MM-DD)`, `(HH:mm)`.

Example:

```md
## TODO
- [ ] TASK-0003 Normalize draft intake items [[Docs/32-UI-Spec]] [owner:: pm]
- [ ] FR-012 Enforce max parallel tasks [[Docs/20-Functional-Requirements]]
```

### Board Settings Block

- Keep the Kanban settings block at the end of board files.

### Operating Rules

- `Vault/Docs` remains source of truth for requirements and behavior.
- Active milestone file is source of truth for task state.
- `.helios/tasks` stores execution runtime memory only.
- Codex writes new intake items to `DRAFT`; PM normalizes accepted items to `TODO`.
- Move task to `COMPLETED` only after TechLead squash merge into `develop` is recorded.
- Capacity gate uses active count in `INPROGRESS`, `QA`, and `MERGE_READY`.

### References

- [Obsidian Kanban Plugin: Markdown Format](https://publish.obsidian.md/kanban/Markdown+Format)
- [Obsidian Kanban Plugin: Metadata](https://publish.obsidian.md/kanban/Metadata)

## M-001 Bootstrap Shell Baseline

- State: Completed
- Scope: Desktop shell title and window baseline.
- Traceability: F-001 ([[Docs/11-Feature-Map]]), FR-001 ([[Docs/20-Functional-Requirements]]), NFR-001 ([[Docs/21-Non-Functional-Requirements]]), AC-001/AC-003 ([[Docs/60-Acceptance-Criteria]])


## M-002 Bootstrap Health Connectivity

- State: Rejected
- Scope: Retired bootstrap health-check feature (historical only).
- Traceability: F-002 ([[Docs/11-Feature-Map]]), FR-002 ([[Docs/20-Functional-Requirements]]), API-001 ([[Docs/50-API-Spec]]), AC-002 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [ ] Remove `Check Health` action from active UI workflow.
- [ ] Treat health-check docs as retired traceability only.

## M-003 User Feedback States for Health Check

- State: Rejected
- Scope: Removed together with retired health-check feature.
- Traceability: [[Docs/32-UI-Spec]], [[Docs/60-Acceptance-Criteria]]

### Tasks

- [ ] No active tasks. Entry kept for history.

## M-004 Project Bootstrap and Agent Workspace

- State: Planned
- Scope: Open project, initialize `.helios`, configure agents and active milestone binding.
- Traceability: F-003/F-004 ([[Docs/11-Feature-Map]]), FR-003/FR-004/FR-005/FR-006 ([[Docs/20-Functional-Requirements]]), AC-005/AC-006/AC-007/AC-008 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [ ] Implement project open flow with `.helios` bootstrap.
- [ ] Persist `active_milestone_file` in project config.
- [ ] Add agent CRUD UI and inspector settings.

## M-005 Automated Pipeline and Memory Timeline

- State: Planned
- Scope: Role pipeline transitions and append-only runtime memory files.
- Traceability: F-005/F-006 ([[Docs/11-Feature-Map]]), FR-007/FR-008/FR-009/FR-010 ([[Docs/20-Functional-Requirements]]), AC-009/AC-010/AC-011/AC-012 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [ ] Implement allowed task transitions and single-owner enforcement.
- [ ] Implement memory file writer with naming contract.
- [ ] Render memory timeline in task inspector.

## M-006 TechLead Git Control and Capacity Gate

- State: Planned
- Scope: TechLead-owned branch lifecycle and max parallel task enforcement.
- Traceability: F-007/F-008 ([[Docs/11-Feature-Map]]), FR-011/FR-012 ([[Docs/20-Functional-Requirements]]), AC-013/AC-014 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [ ] Implement TechLead start-task branch creation.
- [ ] Implement TechLead squash merge flow into `develop` and branch cleanup.
- [ ] Enforce `max_parallel_tasks` over `INPROGRESS + QA + MERGE_READY`.

## M-007 Codex Draft Intake and PM Normalization

- State: Implemented
- Scope: Codex-to-DRAFT intake with PM-managed normalization into execution-ready TODO tasks.
- Traceability: F-009 ([[Docs/11-Feature-Map]]), FR-013 ([[Docs/20-Functional-Requirements]]), AC-015/AC-026 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [x] Add draft intake ingestion path (source metadata: codex).
- [x] Implement PM normalization workflow from `DRAFT` to `TODO`.
- [x] Persist normalization decisions to runtime memory.

## M-008 Provider and Secret Integration

- State: Planned
- Scope: OpenAI/Anthropic execution with OS keychain credential resolution.
- Traceability: F-010 ([[Docs/11-Feature-Map]]), FR-014/FR-015 ([[Docs/20-Functional-Requirements]]), NFR-003/NFR-004/NFR-006/NFR-007 ([[Docs/21-Non-Functional-Requirements]]), AC-016/AC-017/AC-018/AC-020/AC-027 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [ ] Integrate provider clients and model catalog endpoints.
- [x] Resolve project-scoped credential refs through OS keychain.
- [ ] Implement retry/backoff and structured failure events.

## M-009 Cross-Session Governance and Context Handoff

- State: Implemented
- Scope: Shared markdown governance profile + deterministic session handoff/restore across Codex/local/cloud runs.
- Traceability: F-011 ([[Docs/11-Feature-Map]]), FR-017/FR-018 ([[Docs/20-Functional-Requirements]]), NFR-009 ([[Docs/21-Non-Functional-Requirements]]), AC-023/AC-024/AC-025 ([[Docs/60-Acceptance-Criteria]])

### Tasks

- [x] Define canonical governance markdown file path and schema.
- [x] Load governance profile and handoff summary at session bootstrap.
- [x] Persist end-of-session handoff artifact with governance hash.
