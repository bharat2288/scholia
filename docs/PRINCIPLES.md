# Scholia — Product, Design & Security Principles

Timeless invariants for `scholia`, a single-user, local-first research knowledge system for reading, annotating, and cross-linking PDFs, EPUBs, web articles, threads, videos, and code repositories. Full architecture and decisions live in `specs/design.md` and `specs/decisions.md`.

## Product Taste

- **Reading and marginalia live in one system.** Every source (PDF, EPUB, web clip, thread, YouTube transcript, GitHub repo) normalizes into unified navigable sections stored in local SQLite + FTS5; highlights, notes, and tags are first-class linkable objects (`gluons`) with bidirectional backlinks.
- **Offset-based annotations, append-only preservation.** Highlights anchor to character offsets rather than brittle text matching. Pulling additional files into an ingested repo appends sections so existing highlight offsets never shift or break.
- **Documents stay outside LLM context windows (`RLM-v2`).** Multi-document Research Sessions keep raw sources in a Python exploration namespace (Sonnet writes exploration code, Haiku handles sub-LLM passage checks, Opus synthesizes findings) with force-exploration safeguards and visible evidence traces — never ungrounded summaries or naive RAG chunking.
- **Explicit processing control.** PDF OCR routing (`dots-ocr`) is explicitly remote-only (`bhaforge` LAN GPU or opt-in RunPod with resumable persisted pages); ingestion triage and preset analysis (`Analyze`, `Summarize`, `Critique`) remain transparent and cost-tracked.

## Design Invariants

- **Three-pane reading focus.** Desktop pairs custom resizable panes (`ToC | Reading Content | Sidebar`) with persistent widths and reading-position memory; mobile (`< 640px`, foldable-friendly) uses a bottom navigation bar and fixed highlight bar coexisting with native text selection.
- **Honest rendering & navigation.** Section Editor uses CodeMirror 6 for accurate caret/scroll mapping on large (600K+ char) texts; video reading keeps phrase-level SRT karaoke sync and clickable seek timestamps; Research Sessions surface live tool/code execution traces beside synthesized answers.
- **Keyboard-first, clutter-free library.** Keep fast search (FTS5), grid/row toggles, clickable keyword filters, and backlinks over complex visual graph toys.

## Calibrated Threat Model

### Real Threats & Hard Controls

- **Never expose unauthenticated local servers to the internet:** Scholia has no user authentication by design. The Vite dev server (`:5176`) must stay loopback-only (`allowedHosts` must never allow public tunnel hostnames — commit `86492c2` / CVE-2026-140097); FastAPI OpenAPI docs (`/docs`, `/openapi.json`) stay disabled unless `DEBUG` is set; any public webhook (e.g., WhatsApp capture) must verify provider signatures before writing.
- **Contain LLM-authored code execution (`RLM-v2`):** `backend/services/rlm_v2_engine.py` executes model-generated Python via `exec()` restricted to `SAFE_BUILTINS`, `BLOCKED_CODE_PATTERNS`, code-size caps, and `MAX_STDOUT_LENGTH = 3000`. Treat ingested PDFs, web pages, and external GitHub repos as potential prompt-injection carriers: never widen `SAFE_BUILTINS` with file I/O, `import`, subprocess, or network access.
- **Untrusted ingested content:** Bound fetch/file sizes when clipping external URLs or repositories, sanitize rendered HTML/Markdown against XSS in the Reader, and keep local file paths inside the managed `data/` boundary.
- **API keys & personal library privacy:** LLM, GitHub, RunPod, and webhook secrets load from gitignored `.env` files only — never committed to git, never bundled into `frontend/`, never logged, and never stored in `library.db` / `scholia.db`. User databases (`data/`, `*.db`) stay gitignored.

### Explicit Non-Threats (Calibrate Reviews)

- **Multi-user auth & RBAC:** Single-user personal workstation research app — do not add user accounts, login flows, tenant isolation, or role hierarchies on localhost reading/annotation routes.
- **Internet-scale concurrency & SaaS abuse:** SQLite single-writer semantics, local loopback CORS (`localhost:5176` / `127.0.0.1:5176`), and absence of public SaaS rate-limiting are intentional for local-first single-user operation.
