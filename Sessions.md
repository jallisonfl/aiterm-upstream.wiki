# Sessions

## Sidebar
Every session from every engine, grouped by project or by date, full-text searchable. Star, rename (or rename by drag), fork, preview, trash with restore. Rest the pointer on a row for the hover card: opening ask, last exchange, duration, model, mode, context used, tools, files.

## Home dashboard
When nothing is open: a prompt box with engine, model, and effort. Type, press Enter, and the session opens already working. Below it, the **Fleet board** lists every session ranked by how much it wants from you right now: blocked on a permission, mid-tool, how long the turn has been open.

## File tabs
A browser-style tab strip. The terminal sits locked on the left; files from the explorer (or an artifacts list) open beside it in a CodeMirror editor with syntax highlighting, search, and Ctrl+S. A conflict guard means an agent's concurrent write is never silently clobbered.

**Previews:** Markdown renders live from the buffer. HTML previews as the real page in a sandboxed iframe, reloading on save. PDFs render page by page.

## Panels
Explorer, git (branches, log, per-file diffs refreshed on filesystem events), and an agent panel with tasks and artifacts across engines.

## Bring in a crew
Pull a second agent into a live session: any engine, API or local model. Choose how long it stays and whether the first agent proceeds as approved. The five relay prompts are editable in Settings → Bring in.

## Librarian
A cheap model names the sessions the engine didn't. Runs on an installed CLI's print mode (no extra spend) or an API provider; manual or automatic. Hand-set names always win.

## Attention
Bell in-app, desktop notifications in the session's own words, taskbar badge count, and a tray alert menu when aiterm is behind another window.

## Changes ledger
Every file an agent created, modified, or deleted, attributed to the session that did it. Survives restarts. Read by the desktop agent panel and the phone's Files view.
