# Zotero Plugin Maintenance & Version Control

- Local plugin & Git repo: `C:\Users\PPF\.gemini\config\plugins\zotero`
- Remote GitHub repo (public): `https://github.com/PPF10083/zotero-antigravity-plugin`
- Workflow: When the user asks to modify or update this plugin, automatically handle versioning and Git:
  1. Bump `version` in `plugin.json` (semver) and record changes in `CHANGELOG.md`.
  2. Verify `plugin.json` / `mcp_config.json`, MCP server tools, and Antigravity reload (`RefreshMcpServers` if needed).
  3. Commit with a clear message, tag `v<version>`, and run `git push origin main --tags`.
- Safety: Never commit `local-api-keys.json`, tokens, credentials, or temporary test data. Preserve `LICENSE` and `dist/THIRD_PARTY_NOTICES.txt`.
