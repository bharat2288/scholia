# Scholia — Local-First Research Knowledge System

FastAPI + SQLite (FTS5) backend and React 18 + Vite + Tailwind frontend for reading, highlighting, and connecting ideas across PDFs, EPUBs, web clips, threads, videos, and GitHub repos.

## Specs

The homes every workflow skill asks for. They resolve through this repo's `specs/` junction.

- **Issue tracker** — `specs/tickets/` (one folder per effort, `issues/NN-slug.md`); dialect and mint template in `specs/tracker.md`.
- **Decisions** — `specs/decisions.md`, the sole ADR home.
- **Glossary** — `specs/glossary.md`, if present; read before changing vocabulary.
- **Rulings** — `specs/rulings.md`, created at first ruling (ADR-031). House rulings: `house-rulings.md` at the vault root.

`specs/` is a junction into the private specs vault (`specs/tracker.md` §Paths; run `python <cws>/scripts/specs_root.py specs` before any write).

## Read First

- `docs/PRINCIPLES.md` — timeless product taste, UI invariants, and calibrated threat model
- `specs/scholia-home.md` — `## Now` is the current state
- `specs/decisions.md` — why things are the way they are
- `specs/design.md` — architecture and current scope

## Structure

```text
backend/        FastAPI app (server.py, port 8200), SQLite/FTS5 (database.py), routers/, services/
frontend/       React 18 + Vite + Tailwind SPA (port 5176): Library, Reader, Editor, Knowledge, Research
bhaforge-ocr/   Remote LAN GPU OCR service (dots-ocr)
eval/           Model comparison experiment framework
data/           Local SQLite DBs + extracted texts (gitignored)
```

## Commands

```bash
cd backend && python -m uvicorn server:app --reload --port 8200   # Backend API (loopback)
cd frontend && npm run dev                                        # Vite frontend (port 5176, loopback only)
```

## Don't

- Don't expose the Vite dev server (`allowedHosts`) or unauthenticated local routes to public tunnels (`86492c2`).
- Don't widen `RLM-v2` `SAFE_BUILTINS` with filesystem, import, subprocess, or network primitives.
- Don't commit `.env`, `*.db`, or `data/` files.
