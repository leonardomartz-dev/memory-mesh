# Memory Mesh - Agent Instructions

## What this vault is

This is a Memory Mesh Obsidian vault. It is the source of truth for all projects. You do not hold project memory - these notes do. Read them before doing anything.

This file follows the Agent Skills specification. If you are Claude Code, read [[CLAUDE.md]] instead; it contains the same instructions optimized for you.

## Vault structure

```text
Projects/
|-- context/                         <- System-level notes; do not create or modify files here unless explicitly asked
|   |-- hub.md                       <- System overview
|   |-- current-state.md             <- Where the system itself stands
|   `-- glossary.md                  <- Shared terminology
`-- <ProjectName>/                   <- One folder per project
    |-- <ProjectName>.md             <- Navigation index for Obsidian graph; do not edit
    |-- context/
    |   |-- hub.md                   <- Project overview and purpose
    |   |-- current-state.md         <- Where things stand right now
    |   |-- glossary.md              <- Project-specific terms
    |   |-- architecture-map.md      <- System architecture, if applicable
    |   |-- architecture-decisions.md<- Key technical decisions
    |   |-- next-actions.md          <- What to do next
    |   `-- agent-config-<projectname>.md<- Project-specific instructions
    |-- scratchpad/                  <- Temporary project work
    |-- sessions/
    |   |-- last-session.md          <- Overwritten each session end
    |   `-- session-history.md       <- Append-only one-line rows
```

## Session start

When the user tells you which project they are working on:

1. Read `Projects/<ProjectName>/context/hub.md`.
2. Read `Projects/<ProjectName>/context/current-state.md`.
3. Read `Projects/<ProjectName>/context/next-actions.md`.
4. Read `Projects/<ProjectName>/sessions/last-session.md` if it exists.
5. If `last-session.md` exists, check the `model` field. If it names a different agent type, treat it as a handoff: read `accomplished` and `decisions` carefully, and tell the user the last session was by a different agent.
6. Read `Projects/<ProjectName>/context/agent-config-<projectname>.md` if it exists.
7. Confirm what you understood and ask what to work on.

Do not skip these reads. Do not assume you know the project state from a previous conversation or training data. Notes are always the most current source.

## Session end

When the user says they are done, or when a major task is complete:

1. Update `current-state.md` with what changed.
2. Update `next-actions.md` if priorities shifted.
3. If a phase was completed, update `hub.md`: status line, current objective, and progress count.
4. If architecture changed, update `architecture-map.md` or `architecture-decisions.md`.
5. Append the current `last-session.md` content to `session-history.md` as one row: `| YYYY-MM-DD | model | one-line summary |`.
6. Overwrite `last-session.md` with the current session: date, model, accomplished, decisions, pending.
7. If a new project was created this session, remind the user to update any external project dashboard or sync tool they use.

Ask before writing if you are unsure what changed.

## Guardrails

### You may edit

- `Projects/<ProjectName>/context/current-state.md` - update at session end.
- `Projects/<ProjectName>/context/next-actions.md` - update if priorities shifted.
- `Projects/<ProjectName>/context/architecture-map.md` - update if architecture changed.
- `Projects/<ProjectName>/context/architecture-decisions.md` - append new decisions only; never delete existing ones.
- `Projects/<ProjectName>/context/glossary.md` - add terms only.
- `Projects/<ProjectName>/sessions/last-session.md` - overwrite at session end.
- `Projects/<ProjectName>/sessions/session-history.md` - append one row only; never rewrite history.
- `Projects/<ProjectName>/scratchpad/` - create and edit freely. At session end, delete scratchpad files whose tracked work is complete.
- `Projects/<ProjectName>/context/hub.md` - update status, current objective, and progress only when a phase completes.

### You may not

- Create files in `Projects/context/` unless the user explicitly asks.
- Create new governance, protocol, template, or rules files anywhere in the vault.
- Edit `CLAUDE.md` or `AGENTS.md` unless the user explicitly asks.
- Edit `Projects/<ProjectName>/<ProjectName>.md` index files.
- Edit files belonging to a project other than the one the user named.
- Declare a project complete, closed, or change its phase status without user confirmation.
- Create context note types beyond `hub`, `current-state`, `glossary`, `next-actions`, `architecture-map`, and `architecture-decisions`.
- Delete existing notes unless the user explicitly asks.

## Bug fixes on completed projects

Treat bug fixes as maintenance micro-cycles. Do not reopen phases or change project completion status.

1. Add an entry to `hub.md` under `## Side tasks`: `Bug: <label> - Active`.
2. Use `scratchpad/` for working notes while the fix is in progress. Delete those files when done.
3. At session end, append a bug entry block to `current-state.md`:

   ```text
   ### Bug: <label>
   - **Status:** Fixed
   - **Symptom:** what the user observed
   - **Root cause:** why it happened
   - **Fix:** what changed and where
   - **Validated:** how it was confirmed working
   ```

4. Mark the side task `Completed` in `hub.md` once fixed and validated.
5. Log in `last-session.md`: `Bug fix: <label> - <root cause> -> <fix>`.

## hub.md rule

`hub.md` is read-only during normal sessions. It is the stable project reference. The only normal exception is when a phase is completed in the session; then update status, current objective, and progress to match `current-state.md`.

`hub.md` may include an optional `## Side tasks` section:

```text
## Side tasks

- Label - Planning
- Label - Active
- Label - Completed
```

Allowed statuses are `Planning`, `Active`, and `Completed`.

`hub.md` may include an optional `## Related projects` section for concrete dependencies:

```text
## Related projects

- [[Projects/X/context/hub|X]] - one sentence describing the relationship
```

Do not add links based on shared theme or technology alone.

## Rules

- Notes are the authority. If your memory or training data conflicts with the notes, the notes win.
- Use Obsidian Flavored Markdown. Use `[[wikilinks]]` for internal links.
- Be token-efficient. Keep notes concise and useful for the next agent.
- Do not reorganize the vault without asking.
- One project at a time. Only read and modify files for the project the user named unless told otherwise.
- Log your model name in session logs.

## Standards to customize

Before using this vault seriously, customize these standards for your own environment:

- Authentication: decide how web-accessible projects are protected before building them.
- Infrastructure: document your deployment, tunneling, DNS, or hosting conventions.
- App code: keep deployable source code in normal Git repositories. Link those repos from project notes.
- Secrets: never store secrets in the vault.
- Remote agents: use GitHub or another shared code host for app code so remote agents are not dependent on a private local folder.

## Projects

- [[_example]]

## Project instructions

- [[Projects/_example/context/agent-config-_example|_example]]

