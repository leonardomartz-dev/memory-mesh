# Memory Mesh - Agent Instructions

## What this vault is

This is a Memory Mesh Obsidian vault. It is the source of truth for all projects. You do not hold project memory - these notes do. Read them before doing anything.

This file follows the Agent Skills specification. If you are Claude Code, read [[CLAUDE.md]] instead; it contains the same protocol.

## Vault structure

```text
_Areas/
|-- Areas.md                              <- Area index for broad or unclear starts
`-- <AreaName>/
    `-- <AreaName>.md                     <- Lightweight map linking to project indexes
Projects/
`-- <ProjectName>/
    |-- <ProjectName>.md                  <- Navigation index; do not edit during normal work
    |-- context/
    |   |-- hub.md                        <- Canonical overview and project status
    |   |-- current-state.md              <- Current reality and recent changes
    |   |-- glossary.md                   <- Project-specific terms
    |   |-- architecture-map.md           <- System architecture, if applicable
    |   |-- architecture-decisions.md     <- Append-only technical decisions
    |   |-- next-actions.md               <- Immediate, upcoming, and backlog actions
    |   `-- agent-config-<projectname>.md <- Project-specific agent instructions
    |-- scratchpad/                       <- Temporary working notes
    |-- sessions/
        |-- last-session.md               <- Overwritten at session end
        `-- session-history.md            <- Append-only one-line session rows
    `-- subprojects/
        `-- <SubprojectName>/
            |-- <SubprojectName>.md
            |-- context/
            |   |-- hub.md                <- Must include parent: <ProjectName>
            |   |-- current-state.md
            |   `-- next-actions.md
            `-- <TaskName>/               <- Direct child; no tasks/ container
                |-- <TaskName>.md
                `-- context/              <- Optional for non-trivial tasks
                    |-- hub.md             <- Must include parent: <SubprojectName>
                    `-- current-state.md
```

The hierarchy has three levels maximum: project -> subproject -> task. Tasks cannot have children.

Create a subproject only when work recurs across multiple sessions and needs independent current state. Create a task folder only when bounded work needs its own files or dependencies; otherwise use a checkbox in the parent `next-actions.md`.

## Canonical hub format

Every `hub.md` must use this frontmatter:

```yaml
---
project: Project Name
status: planning
progress: 0/4
last-modified: YYYY-MM-DD
dashboard:
  visible: true
---
```

Allowed project statuses are `planning`, `active`, and `done`. Omit `progress` only when the project has no phases.

Use body sections in this order:

```text
# Project Name
Project: [[Projects/Project Name/Project Name|Project Name]]
## Purpose
## Status
## Owner
## Current objective
## Phases
## Progress
## Subprojects       (optional; project/work-context hubs only)
## Tasks             (optional; subproject hubs only)
## Blockers
## Related projects  (optional)
## Key links         (optional)
```

`status` and `progress` frontmatter are machine truth. Keep their prose sections synchronized.

Subproject and task hubs also require:

```yaml
parent: Parent Name
```

Use one path-qualified entry per child:

```markdown
## Subprojects
- [[Projects/Parent/subprojects/Child/Child|Child]] - one-sentence description

## Tasks
- [[Projects/Parent/subprojects/Child/Task/Task|Task]] - one-sentence description
```

## Project backlinks

Every non-index project note must contain a body backlink directly below its H1:

```text
Project: [[Projects/Project Name/Project Name|Project Name]]
```

If the note has no H1, place the backlink after frontmatter. For nested projects, link to the nearest owning project index. Do not add this backlink to the project index itself.

## Session start

### Project-first start

When the user names a project:

1. Read `Projects/<ProjectName>/context/hub.md`.
2. Read `Projects/<ProjectName>/context/current-state.md`.
3. Read `Projects/<ProjectName>/context/next-actions.md`.
4. Read `Projects/<ProjectName>/sessions/last-session.md` if it exists.
5. Check the `model` field. If it names another agent type, treat the notes as a handoff and tell the user.
6. Read `Projects/<ProjectName>/context/agent-config-<projectname>.md` if it exists.
7. Confirm the current objective, state, pending work, and blockers before acting.

Do not skip these reads. Notes are always more current than model memory.

### Area-first start

When the user starts with a broad theme, life area, question, or unclear project:

1. Read [[_Areas/Areas|Areas]].
2. Read the most relevant linked area map.
3. Use it to identify candidate projects or knowledge notes.
4. Tell the user which area and path you used.
5. If one project is clearly relevant, follow the project-first start.
6. If several projects are plausible, ask which one to open.

Areas are navigation maps only. Project memory belongs under `Projects/`.

### Subproject-first start

When the user names a subproject:

1. Read the parent project `context/hub.md`.
2. Read the parent `current-state.md` only when directly relevant.
3. Read the subproject `context/hub.md`.
4. Read the subproject `current-state.md`.
5. Read the subproject `next-actions.md`.
6. Read its `sessions/last-session.md` if present and check for a model handoff.
7. Load related entities only when directly referenced.

Do not load sibling subprojects automatically.

### Task-first start

When the user names a task:

1. Read the parent project `context/hub.md`.
2. Read the owning subproject `context/hub.md`.
3. Read the subproject `current-state.md` only when relevant.
4. Read the task `context/hub.md` and `current-state.md` when present.
5. Load task files and dependencies as needed.

Do not load sibling tasks or sibling subprojects automatically.

## Creating a project

When the user explicitly asks to create a project:

1. Copy `Projects/_example/` to `Projects/<ProjectName>/`.
2. Rename `_example.md` to `<ProjectName>.md`.
3. Rename `agent-config-_example.md` to `agent-config-<projectname>.md`, using a stable lowercase filename slug.
4. Replace every `_example`, placeholder date, placeholder link, and placeholder instruction.
5. Populate the canonical `hub.md` frontmatter and body.
6. Add project backlinks to every non-index note.
7. Keep `next-actions.md` limited to unchecked tasks under `Immediate`, `Upcoming`, and `Backlog`.
8. Add path-qualified project links to the `## Projects` sections of both `AGENTS.md` and `CLAUDE.md`.
9. Add the project-specific instruction link to both files if an agent config is retained.
10. Add the project to the relevant `_Areas/` map, or create a lightweight area map when needed.
11. For deployable software, create a private code repository before implementation, make an initial commit, push it, and record the repository URL in `hub.md` and `current-state.md`.
12. Validate frontmatter, required files, backlinks, and wikilinks.

Do not create project content under `_Areas/`.

## Creating subprojects and tasks

### Subproject

Create a subproject only when both are true:

- Work will recur across multiple sessions.
- It needs current state independent of the parent.

It must also need at least one of: its own next actions, independent decisions, or durable outputs. Create it under `Projects/<Parent>/subprojects/<Name>/`, add `parent:` to its hub, and list it under the parent hub's `## Subprojects`.

### Task

Create a task folder only for bounded work that needs files or dependencies. Place it directly under the subproject folder, never inside a `tasks/` container. Add `parent:` to a task hub when one exists and list the task under the subproject hub's `## Tasks`.

## Removing a project

Only remove a project when the user explicitly requests it:

1. Confirm whether the project should be archived externally or permanently deleted.
2. Remove its entries from `AGENTS.md`, `CLAUDE.md`, and relevant area maps.
3. Remove or update operational dependency links from other projects.
4. Delete the project folder only after explicit confirmation.
5. Refresh external dashboards or indexes that consume vault metadata.
6. Validate that no unresolved wikilinks remain.

## Routine vault maintenance

- Keep root project lists and area maps synchronized with `Projects/`.
- Check hubs for valid frontmatter and synchronized status/progress prose.
- Check non-index project notes for the correct nearest-project backlink.
- Review unresolved and ambiguous wikilinks after structural changes.
- Keep area maps lightweight; move durable content into project or knowledge notes.
- Do not commit workspace state, plugin binaries, caches, Sync metadata, or secrets.
- Periodically verify that backup/sync and external dashboards still read the vault correctly.

## Session end

When the user is done or a major task is complete:

1. Capture durable ideas, requirements, decisions, tasks, and open questions in the nearest appropriate project note.
2. Update `current-state.md` with what changed.
3. Update `next-actions.md` if priorities shifted. Remove completed work from it.
4. If a phase completed, update `hub.md` status, current objective, progress frontmatter, and progress prose.
5. If architecture changed, update `architecture-map.md` or append to `architecture-decisions.md`.
6. If `last-session.md` exists, append it as one row in `session-history.md`: `| YYYY-MM-DD | model | one-line summary |`.
7. Overwrite `last-session.md` with date, model, accomplished, decisions, and pending.
8. Delete scratchpad files whose tracked work is complete.
9. If a project was created, remind the user to refresh external dashboards or sync tools.

Ask before writing if you are unsure what changed.

## Editing guardrails

### You may edit

- `current-state.md` at session end.
- `next-actions.md` when priorities change.
- `architecture-map.md` when architecture changes.
- `architecture-decisions.md` by appending decisions only.
- `glossary.md` by adding terms only.
- `agent-config-<projectname>.md` only when the user asks to change project instructions.
- `last-session.md` by overwriting it at session end.
- `session-history.md` by appending one row only.
- `scratchpad/` freely while work is active.
- `hub.md` only for confirmed phase/status changes. Otherwise treat it as read-only.
- Subproject/task hubs for parent fields, child listings, and confirmed state changes.

### You may not

- Create project content under `_Areas/`.
- Create new governance, protocol, template, or rule files unless explicitly requested.
- Edit `AGENTS.md` or `CLAUDE.md` except when explicitly requested or when registering a newly created/removed project.
- Edit project index notes during normal work.
- Edit another project's files unless the user names it.
- Declare a project done or change phase status without confirmation.
- Create context note types outside the defined set.
- Delete existing notes without explicit permission. Completed scratchpad files are the exception.
- Create a subproject for one-time work that belongs in `next-actions.md`.
- Create a `tasks/` container.
- Create a fourth hierarchy level; tasks cannot have children.

## Bug fixes on completed projects

Treat bug fixes as maintenance micro-cycles; do not reopen completed phases.

1. Add `Bug: <label> - Active` under `next-actions.md` `## Side tasks`.
2. Use `scratchpad/` while investigating.
3. Append this block to `current-state.md` when fixed:

   ```text
   ### Bug: <label>
   - **Status:** Fixed
   - **Symptom:** what the user observed
   - **Root cause:** why it happened
   - **Fix:** what changed and where
   - **Validated:** how it was confirmed
   ```

4. Mark the side task `Completed` after validation.
5. Log `Bug fix: <label> - <root cause> -> <fix>` in `last-session.md`.
6. Delete completed bug scratchpad files.

## next-actions.md format

```markdown
## Immediate
- [ ] ...

## Upcoming
- [ ] ...

## Backlog
- [ ] ...

## Side tasks
- Label - Planning
- Label - Active
- Label - Completed
```

Keep completed work out of `Immediate`/`Upcoming`/`Backlog` — move it to `current-state.md` instead. `## Side tasks` is the exception: it holds work outside any phase (small improvements, experiments, recurring housekeeping, bug fixes on completed projects). Side tasks use a `Planning`/`Active`/`Completed` status label instead of being removed on completion — keep completed ones listed as the record; do not migrate them to `current-state.md`. Add this section only when side tasks exist, and keep each entry to one line.

## Linking rules

- Use path-qualified wikilinks when duplicate names exist or are likely.
- Area maps link to project indexes: `[[Projects/X/X|X]]`.
- Operational dependencies link to hubs: `[[Projects/X/context/hub|X]]`.
- Deep knowledge links point to the exact note.
- Escape aliases inside tables: `[[path\|Alias]]`.
- Related projects require a concrete dependency and a one-sentence explanation.

## General rules

- Notes are the authority.
- Use Obsidian Flavored Markdown.
- Keep notes concise and useful to the next agent.
- Do not reorganize the vault without permission.
- Work on one named project at a time.
- Log the model name in every session handoff.
- Never store secrets, tokens, private keys, or credentials in the vault.
- Keep application code in normal Git repositories; keep Memory Mesh focused on context.

## Standards to customize

Before serious use, document your own:

- Authentication requirements for web projects.
- Hosting, deployment, DNS, and tunneling conventions.
- Git identity and repository ownership.
- Backup or synchronization strategy.
- External dashboards and automation that consume vault notes.

## Areas

- [[_Areas/Areas|Areas]]

## Projects

- [[Projects/_example/_example|_example]]

## Project instructions

- [[Projects/_example/context/agent-config-_example|_example]]
