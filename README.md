# Memory Mesh

Memory Mesh is a notes-first project memory system for AI-assisted work in Obsidian. The vault is the source of truth: agents read concise project notes before acting and update them after meaningful work, allowing clean handoffs between Claude, Codex, Gemini, and other tools.

## What it provides

- A canonical project structure and status schema
- A strict project -> subproject -> task hierarchy
- Fast project-first and area-first context loading
- Cross-agent session handoffs
- Temporary scratchpads separated from durable project memory
- Graph-aware Obsidian links and project indexes
- A clean boundary between vault context and application source code

## Quick start

1. Select **Use this template** on GitHub and create your own repository.
2. Clone it and open the repository root as an Obsidian vault.
3. Read `AGENTS.md` and customize its environment standards.
4. Copy `Projects/_example/` to `Projects/<Project Name>/`.
5. Rename `_example.md` and `agent-config-_example.md`.
6. Replace all `_example` values, dates, links, and placeholder text.
7. Register the project in `AGENTS.md`, `CLAUDE.md`, and the relevant `_Areas/` map.
8. Start your agent from the vault root and name the project.

The complete project-creation checklist and maintenance protocol are in `AGENTS.md`.

## How agents load context

For a named project, agents read:

1. `context/hub.md`
2. `context/current-state.md`
3. `context/next-actions.md`
4. `sessions/last-session.md`, when present
5. `context/agent-config-<projectname>.md`, when present

For broad or unclear requests, agents start from `_Areas/Areas.md`, use an area map to locate the correct project, and then follow the same project-first sequence.

## Repository structure

```text
.
|-- AGENTS.md
|-- CLAUDE.md
|-- LICENSE
|-- README.md
|-- .obsidian/                       # Sanitized, allowlisted starter settings
|-- _Areas/
|   |-- Areas.md                     # Broad-theme navigation
|   `-- Example Area/
|       `-- Example Area.md
|-- docs/
|   `-- obsidian-setup.md
`-- Projects/
    `-- _example/
        |-- _example.md              # Graph/navigation index
        |-- context/
        |   |-- hub.md
        |   |-- current-state.md
        |   |-- next-actions.md
        |   |-- glossary.md
        |   |-- architecture-map.md
        |   |-- architecture-decisions.md
        |   `-- agent-config-_example.md
        |-- scratchpad/
        |-- sessions/
        |   `-- session-history.md
        `-- subprojects/
            `-- _example-subproject/
                |-- _example-subproject.md
                |-- context/
                |   |-- hub.md
                |   |-- current-state.md
                |   `-- next-actions.md
                `-- _example-task/
                    |-- _example-task.md
                    `-- context/
                        |-- hub.md
                        `-- current-state.md
```

`last-session.md` is created after the first completed session.

## Canonical project rules

- `hub.md` contains machine-readable `status`, optional phase `progress`, and `dashboard.visible`.
- Subproject and task hubs include `parent:` frontmatter.
- Projects list recurring independent initiatives under `## Subprojects`.
- Subprojects list bounded child work under `## Tasks`.
- Tasks are direct children of subprojects and cannot have children.
- Every non-index project note links back to its project index.
- `next-actions.md` contains unchecked tasks only.
- Completed work moves to `current-state.md`.
- `architecture-decisions.md` is append-only.
- `scratchpad/` contains temporary work and is cleaned when work completes.
- Areas are maps; durable project memory belongs under `Projects/`.

## Two-layer architecture

Use Memory Mesh for project state, decisions, requirements, handoffs, and knowledge. Keep deployable application code in a normal Git repository, then record that repository URL in the project's `hub.md` and `current-state.md`.

Do not store secrets, API keys, certificates, private keys, or credentials in the vault.

## Obsidian configuration

The repository includes sanitized `.obsidian` defaults for app behavior, appearance, graph settings, core plugins, a community-plugin enable list, and one CSS snippet. It excludes workspace layouts, plugin binaries, Sync state, Local REST API data, secrets, and machine-specific paths.

Read [`docs/obsidian-setup.md`](docs/obsidian-setup.md) before committing additional Obsidian settings.

## License

Memory Mesh is available under the [MIT License](LICENSE).
