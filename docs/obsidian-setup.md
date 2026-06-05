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

- Minimal Theme and Minimal Theme Settings
- Style Settings
- Iconize
- Linter
- Templater
- Omnisearch
- Graph Presets
- Hider
- Advanced URI
- Auto Link Title
- Commander
- Folder Notes
- Highlightr
- Hover Editor
- Image Converter
- Meta Bind
- Mind Map
- Note Refactor
- Outliner
- Paste URL into selection

Avoid committing plugin folders or Local REST API data files. If you use a plugin that stores credentials, keep its `.obsidian/plugins/<plugin-id>/data.json` out of Git.
