# Project Rules: CGVR Game Jam Display System

## Reference Documents
- Full functional requirements: `docs/REQUIREMENTS.md`
- AI usage log (append 1 row after major tasks): `AI_DIARY.md`

## Fixed Tech Stack (do not swap frameworks)
- Frontend: React + Vite
- Backend: Node.js + Express + Socket.IO + SQLite
- Storage: Uploaded media files on disk (`uploads/`); metadata in SQLite
- Deployment: Later packaged as a single Docker container

## Scope & Coding Rules
- Phase 1 (MVP): Implement ONLY the 17 MUST requirements (FR-01–FR-06, FR-08–FR-09, FR-11–FR-15, FR-18–FR-21) + simple deadline countdown (FR-07).
- Phase 2 (Later): SHOULD features (scheduling, custom item order/duration, offline caching, stale-client detection, theme colors).
- Keep code simple, modular, and commented in English so the author understands every file.
- Never hardcode passwords, tokens, or personal data; use `.env` (gitignored).
