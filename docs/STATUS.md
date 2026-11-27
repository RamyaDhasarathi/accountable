# Status

Planning in progress. No code yet, so there is nothing to run.

## What's done

- `docs/intent.md` — the MVP's scope, users, constraints and success criteria, agreed through an interview round on 2026-11-27.
- `docs/spec.md` — the requirements and the design that build the intent: data model, API shape, page layouts, interaction patterns, test coverage and sample data.
- `.claude/skills/brand/SKILL.md` — fonts, colors, surfaces and tone, applied through the spec's visual design section.
- `docs/TECH_STACK.md` — the agreed stack (React/Vite/TypeScript frontend, FastAPI/SQLAlchemy Core backend, SQLite file, Vitest/pytest/Playwright tests, npm scripts at the repo root).

## What's next

Build the repo skeleton: `package.json` with `frontend/` as an npm workspace, `backend/` with `pyproject.toml` and `uv.lock`, and the three npm scripts.

- `npm run dev` — start backend and frontend together.
- `npm test` — run every test and fail if any fails.
- `npm run seed` — reset the database to the sample data (asks for confirmation; `--force` skips).

## How to run the app

Not yet. This section will be filled in once `npm run dev` works end to end.
