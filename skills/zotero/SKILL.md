---
name: zotero
description: Connect to the user's local Zotero desktop library to search papers, locate local PDF files, read PDFs page by page, view and search the user's PDF highlights and annotations, format citations (BibTeX / BibLaTeX / CSL-JSON / RIS / CSL styles), export .bib files, and organize items (Zotero 8+ writes). Use when the user mentions Zotero, their paper library, finding a paper's PDF, viewing their highlights or annotations, citations, or references.bib.
---

# Zotero

Use this plugin's MCP tools to work with the user's local Zotero desktop library through Zotero's local API (`http://127.0.0.1:23119`). Never read or write `zotero.sqlite` or Zotero's `storage` folder directly.

Items are addressed by 8-character keys such as `7ERC5QFW`. A PDF is its own attachment item with its own key; PDF tools (`get_pdf_path`, `read_fulltext`, `find_in_pdf`, `highlight`) accept either the parent item key or the PDF attachment key.

## 1. Orient

- Call `list_collections` first in a conversation about the Zotero library. It checks whether Zotero is running, whether writes are available (Zotero 8+), and lists libraries, the collection tree, and saved searches.
- If Zotero is not running (`zotero_not_running`), ask the user to start Zotero desktop (v7+).
- If the local API is off (`local_api_disabled`), guide the user to enable **Edit -> Settings -> Advanced -> Allow other applications on this computer to communicate with Zotero** (macOS: **Zotero -> Settings -> Advanced**). Do not retry in a loop.

## 2. Find papers and locate PDFs

- `search_library`: searches titles, creators, and years by default; pass `mode: "everything"` to also search PDF full text, notes, and annotations. Filter by `collection` (key or name, `"Parent/Child"` for nested), `tag`, or `savedSearch`.
- `get_item`: returns full metadata, abstract, collections, tags, attachments, child notes, and the user's PDF annotations.
- `get_pdf_path`: resolves an item key (or attachment key) to the exact local PDF path on disk, filename, attachment key, and file size. Use this whenever the user asks to find or open a paper's PDF file.

## 3. View and search annotations

- `search_annotations`: searches the user's own PDF highlights, underlines, and page notes across the library by query words, `item`, `collection`, `color`, or `tag`. Use it for "what did I highlight / annotate about X".
- `get_item`: lists all user annotations (highlighted quote, comment, page label, color, tags) for a specific paper's PDFs.

## 4. Read and search PDF full text

- `read_fulltext`: extracts PDF text page by page with `--- page N ---` markers (physical page numbers; printed page labels are shown when they differ). Use `pages` (e.g. `"1-3"`, `"5"`, `"10-"`) for targeted reading instead of dumping entire long documents.
- `find_in_pdf`: locates a word or phrase inside a PDF and returns physical/printed page numbers with surrounding snippets.
- Always ground claims about a paper in text you actually read and cite the page number.

## 5. Citations and `.bib` files

- `cite`: returns BibTeX, BibLaTeX, CSL-JSON, RIS, or formatted citations in any CSL style (`format: "text"`, e.g. `style: "apa"`, `"ieee"`, `"chicago-author-date"`, optional `locale: "zh-CN"`).
- `export_bib`: writes a `.bib` (or BibLaTeX) file from a collection and/or item keys and returns the exact citation keys. Pass an absolute path inside the user's active workspace (e.g. `E:/project/references.bib`) so the file lands in the right project directory. Never invent citation keys.

## 6. Library writes (Zotero 8+ only)

Writes use Zotero's built-in authorization prompt (*Allow* / *Always Allow* / *Deny*). On `writes_unsupported`, explain that Zotero 8+ is required for writes; on `write_denied`, stop unless asked.

- `add_item`: import by DOI or arXiv ID (attaches arXiv PDF automatically) or create from metadata; optionally attach a PDF via `pdfUrl` or `pdfPath`.
- `attach_pdf`, `update_item`, `add_note`, `create_collection`: organize items, notes, tags, and collections.
- `highlight` / `save_highlights` / `clear_highlights`: locate an exact quote in a PDF and save it as a Zotero highlight annotation (`save: true` or `save_highlights`).
- `authorize_writes`: request write permission up front if needed.
- Always ask before bulk changes. The plugin never deletes items.
