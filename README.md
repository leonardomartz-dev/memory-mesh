# Memory Mesh

Memory Mesh is a notes-first project memory system for working with AI agents. The vault is the source of truth. Agents read and update concise Obsidian notes so you can switch between Claude, Codex, Gemini, or other tools without losing project context.

## What this gives you

- One standard folder per project
- Short context notes for fast agent startup
- Session logs for handoffs between tools and models
- Scratchpads for temporary planning without polluting permanent context
- A clean split between project memory and app code

## How it works

Agents do not rely on chat memory. When you name a project, the root protocol files tell the agent to read that project's context notes in order:

1. `Projects/<ProjectName>/context/hub.md`
2. `Projects/<ProjectName>/context/current-state.md`
3. `Projects/<ProjectName>/context/next-actions.md`
4. `Projects/<ProjectName>/sessions/last-session.md`, if it exists
5. `Projects/<ProjectName>/agent-config-<projectname>.md`, if it exists

At the end of meaningful work, the agent updates the current state, next actions, and session logs.

## Quick start

1. Open this folder as an Obsidian vault.
2. Copy `Projects/_example/` to `Projects/<Your Project Name>/`.
3. Rename `_example.md` to `<Your Project Name>.md`.
4. Rename `agent-config-_example.md` to `agent-config-<your-project-name>.md`.
5. Replace placeholder content in the copied `context/` files.
6. Add the project to the `## Projects` and `## Project instructions` sections in `CLAUDE.md` and `AGENTS.md`.
7. Start your agent from the vault root and say which project you are working on.

## Two-layer architecture

Memory Mesh is for notes, decisions, handoffs, and project state.

Application source code belongs in normal Git repositories. Link those repositories from the relevant project notes. This keeps the vault portable and keeps remote coding agents working from GitHub instead of private local folders.

## Repository contents

```text
.
|-- AGENTS.md
|-- CLAUDE.md
|-- Projects/
|   `-- _example/
|       |-- _example.md
|       |-- agent-config-_example.md
|       |-- context/
|       |-- scratchpad/
|       `-- sessions/
`-- README.md
```

## Customize before serious use

Edit the generic standards in `CLAUDE.md` and `AGENTS.md` for your environment. Remove anything that does not match how you deploy, sync, or secure projects.

