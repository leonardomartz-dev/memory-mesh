# Obsidian Setup

This template includes a small, sanitized `.obsidian` baseline so a new Memory Mesh vault opens with the intended shape across operating systems.

## Included

- Core app defaults in `.obsidian/app.json`
- Theme selection and snippet enablement in `.obsidian/appearance.json`
- Core plugin toggles in `.obsidian/core-plugins.json`
- A safe community plugin enable list in `.obsidian/community-plugins.json`
- Generic graph defaults in `.obsidian/graph.json`
- One CSS snippet: `.obsidian/snippets/hide-system-folders.css`

## Not Included

- Real vault notes or project data
- `.obsidian/workspace.json` or other device layout files
- Plugin binaries under `.obsidian/plugins/`
- Local REST API tokens, certificates, private keys, or other secrets
- Obsidian Sync state
- Machine-specific paths, caches, or pinned graph positions

## Recommended Plugins

Install only the plugins you want to use. The enable list is safe to keep in the repo; missing plugins simply do not load until installed.

- Advanced Tables
- Advanced URI
- Auto Link Title
- Banners
- BRAT
- Buttons
- Commander
- Easy Typing
- Folder Notes
- Graph Presets
- Hider
- Highlightr
- Hover Editor
- Iconize
- Image Converter
- Linter
- Meta Bind
- Mind Map
- Minimal Theme and Minimal Theme Settings
- Note Refactor
- Omnisearch
- Outliner
- Paste URL into selection
- Quick Switcher++
- Style Settings
- Templater

The template does not require every plugin. Remove unwanted IDs from `.obsidian/community-plugins.json` or leave them absent; Obsidian will simply skip plugins that are not installed.

## Safe configuration policy

The `.gitignore` file treats `.obsidian/` as denied by default and allowlists only reviewed starter files. Before allowlisting another file:

1. Confirm it contains no tokens, certificates, private paths, personal vault data, workspace state, or device-specific values.
2. Prefer stable app/theme behavior over transient UI state.
3. Never commit `.obsidian/plugins/`, `.obsidian/workspace*.json`, `.obsidian/sync.json`, or Local REST API data.
4. Review the staged diff before every settings commit.

When adding a plugin that stores credentials, keep its entire plugin directory ignored. Do not make exceptions for its `data.json`.
