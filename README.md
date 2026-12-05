# Zotero Plugin for Antigravity

An [Antigravity](https://antigravity.google/) plugin that connects your agent to your local **Zotero Desktop** library via Zotero's local API (`http://127.0.0.1:23119`).

核心能力：帮 Agent 链接你的本地 Zotero 文库——**定位本地 PDF、逐页阅读 PDF、查看与检索你的 PDF 高亮和注释、生成引用并导出 `.bib`**（Zotero 8+ 还支持导入论文、写笔记与整理分类）。

## Requirements

- **Node.js 24+** (`node` on `PATH`)
- **Zotero Desktop 7+** (read-only) or **Zotero Desktop 8+** (read & write)
- Local API enabled in Zotero Desktop:
  - Windows / Linux: **Edit → Settings → Advanced → Allow other applications on this computer to communicate with Zotero**
  - macOS: **Zotero → Settings → Advanced → Allow other applications on this computer to communicate with Zotero**

## Installation

Clone this repository directly into Antigravity's global plugins directory:

```bash
git clone https://github.com/PPF10083/zotero-antigravity-plugin.git ~/.gemini/config/plugins/zotero
```

On Windows PowerShell:

```powershell
git clone https://github.com/PPF10083/zotero-antigravity-plugin.git "$env:USERPROFILE\.gemini\config\plugins\zotero"
```

Antigravity discovers the plugin automatically (no build step and no restart required).

## Tools Provided (18)

| Category | Tools | Purpose |
| --- | --- | --- |
| **Search & Metadata** | `list_collections`, `search_library`, `get_item` | Check Zotero status, browse collections/tags/saved searches, search titles/authors/years or full text (`mode: "everything"`), and view full item metadata, notes, and PDF annotations |
| **PDFs** | `get_pdf_path`, `read_fulltext`, `find_in_pdf` | Resolve the local disk path of an item's PDF, read PDF text page by page (via bundled `pdf.js`), and search phrases with page numbers & snippets |
| **Annotations** | `search_annotations` | Search your PDF highlights, underlines, and comments across the entire library by keyword, item, collection, color, or tag |
| **Citations** | `cite`, `export_bib` | Format citations (BibTeX, BibLaTeX, CSL-JSON, RIS, or CSL styles such as APA/IEEE/Chicago) and write/sync `.bib` files |
| **Writes (Zotero 8+)** | `add_item`, `attach_pdf`, `update_item`, `add_note`, `create_collection`, `highlight`, `save_highlights`, `clear_highlights`, `authorize_writes` | Import by DOI/arXiv, attach PDFs, edit fields/tags/collections, add Markdown notes, and save PDF highlights (via Zotero's built-in permission prompt) |

## Privacy & Security

- Communicates only with local Zotero (`http://127.0.0.1:23119`; optional `ZOTERO_URL` accepts loopback addresses only).
- Zotero 8 write keys ("Always Allow") are stored outside this repository in Antigravity's per-plugin data directory (`${PLUGIN_DATA}/local-api-keys.json`).
- The plugin cannot delete items from Zotero.

## Credits & License

- MIT License — see [LICENSE](LICENSE).
- Core MCP server and bundled `pdf.js` assets adapted from ZCode's `zotero` plugin (`v0.2.1`, MIT License). Third-party package notices are preserved in [dist/THIRD_PARTY_NOTICES.txt](dist/THIRD_PARTY_NOTICES.txt).
- Plugin icon (`assets/icon.png`) from OpenAI's Codex `zotero` plugin (`v0.1.2`, MIT License).
- Adapted and maintained for Antigravity by [PPF10083](https://github.com/PPF10083).
