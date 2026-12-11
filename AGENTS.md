# Project Rules: CGVR Game Jam Display System

## Fixed Tech Stack (do not swap frameworks)
- Frontend: React + Vite
- Backend: Node.js + Express + Socket.IO + SQLite
- Storage: Uploaded media files saved on disk (`uploads/`); metadata and state in SQLite
- Deployment: Later packaged into a single Docker container

## Scope & Coding Rules
- Phase 1 (MVP): Only the 17 MUST requirements (FR-01–FR-06, FR-08–FR-09, FR-11–FR-15, FR-18–FR-21) + simple deadline countdown (FR-07).
- Phase 2 (Later): SHOULD features (scheduling, custom item order/duration, offline caching, stale-client detection, theme colors).
- Keep code simple, modular, and clearly commented in English so the author understands every component.
- Never hardcode passwords, tokens, or personal data; use `.env` (gitignored).
- Log major AI-assisted tasks and manual verification in `AI_DIARY.md`.
