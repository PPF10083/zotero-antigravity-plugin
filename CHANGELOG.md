# Changelog

All notable changes to this plugin are documented in this file.

## [0.2.3] - 2026-12-06

### Changed
- Redesigned `assets/logo.svg` in the classic Zotero 7/8 style (stacked notebook page with colorful index tabs, curled corner with highlighted lines, and chamfered crimson Z).

## [0.2.2] - 2026-12-06

### Changed
- Replaced bundled PNG icon with a standalone original vector icon (`assets/logo.svg`).
- Cleaned up `README.md` and `LICENSE` descriptions accordingly.

## [0.2.1] - 2026-12-06

### Added
- Packaged local Zotero Desktop MCP server (`dist/server.mjs` + `dist/pdfjs/`) as a native Antigravity plugin (`plugin.json`, `mcp_config.json`, `skills/zotero/SKILL.md`, `rules/AGENTS.md`).
- Added `get_pdf_path` tool to resolve any item or attachment key to its local disk PDF path, filename, size, and existence status.
- Added cross-session maintenance rule in `rules/AGENTS.md` for automated versioning and GitHub sync.

### Changed
- Stripped ZCode-only side-panel UI bindings (`_meta.ui`, `open_item`, `show_items`, `panel_*`, and `ui://` resources) for clean tool-first execution in Antigravity.
- Allowed explicit absolute `.bib` / PDF paths in `export_bib` and `attach_pdf` so the plugin works across any active workspace.
- Updated Zotero 8 write-authorization app name to `Antigravity`.
