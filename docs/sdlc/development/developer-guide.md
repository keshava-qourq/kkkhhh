# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `fdb4c1c` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
kkkhhh is a generated "Library Book Lending" application split into two independently-run apps in one repo. The frontend is a Vite + React 19 single-page app whose screens were already designed and approved, and it currently runs against seeded sample data rather than live API calls. The backend is a FastAPI 0.115 service, generated from an API spec but with no approved architecture yet, so every route besides /health and the auth endpoints is a typed stub. The backend uses SQLAlchemy models with Alembic migrations (run automatically on startup) and defaults to a local SQLite file, while PostgreSQL 16 is the approved production database (also used via docker-compose for local parity and backend tests).
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 / Playwright tooling)
- npm
- Python 3.12
- pip
- Docker and docker-compose (for a local PostgreSQL instance)
- PostgreSQL 16 (only required for backend pytest; SQLite is used by default otherwise)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. Copy .env.example to .env and fill in values as needed.
3. cd frontend && npm install
4. cd backend && pip install -r requirements.txt
5. (Optional, for backend tests needing PostgreSQL) from the repo root run: docker compose up -d
6. Start the backend: cd backend && uvicorn app.main:app --reload
7. Start the frontend in another shell: cd frontend && npm run dev
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `npm run dev` | Starts the Vite dev server for the React SPA (run from frontend/). |
| frontend build | `npm run build` | Bundles the app with Vite; does not typecheck. |
| frontend preview | `npm run preview` | Serves the production build locally. |
| frontend typecheck | `npm run typecheck` | Runs tsc --noEmit to typecheck the frontend. |
| backend dev | `uvicorn app.main:app --reload` | Starts the FastAPI app with auto-reload (run from backend/); runs Alembic migrations and seeds users on startup. |
| generate API client | `npm run gen:api` | Exports the backend's OpenAPI spec and regenerates frontend/src/api/schema.ts from it (run from frontend/). |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `.devcontainer/` | Dev container configuration for the repository. |
| `.quorq/` | Quorq platform metadata (handoff.json) for this generated project. |
| `backend/` | FastAPI service: app code, Alembic migrations, scripts, and tests. |
| `backend/app/` | Application package: entrypoint (main.py), database setup, SQLAlchemy models, Pydantic schemas, auth, routers, and seeding. |
| `backend/alembic/` | Alembic migration environment and versioned migration scripts that define the database schema. |
| `backend/tests/` | Pytest unit and integration tests for the backend. |
| `backend/scripts/` | Utility scripts: exporting the OpenAPI spec and a smoke test. |
| `frontend/` | Vite + React SPA: approved screens, API client, and tests. |
| `frontend/src/` | Application source: entry point, API client/schema, shared lib (ui, icons, navigation), styles. |
| `frontend/e2e/` | Playwright end-to-end acceptance tests. |
| `docker-compose.yml` | Local PostgreSQL 16 service for development/testing. |
| `README.md / TESTING.md` | Top-level project and testing documentation. |
| `sonar-project.properties` | SonarQube static analysis configuration. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models extend a shared ApiModel base so JSON request/response fields use camelCase (app/schemas.py).
- One FastAPI router per architecture component that owns endpoints, included into the app in main.py.
- Unimplemented endpoints return a typed StubResponse rather than erroring, keeping the service startable and its OpenAPI doc complete before handlers are written.
- Database schema is managed exclusively through Alembic migrations (backend/alembic/versions/), never SQLAlchemy create_all; the app runs migrations automatically on startup (app/main.py).
- DATABASE_URL defaults to a local SQLite file so the backend runs with no external database; deployments/tests override it via the environment.
- CORS allowed origins are controlled via the ALLOWED_ORIGINS environment variable, defaulting to the local Vite dev server origins.
- Frontend screens live one module per approved screen under src/screens/, with shared UI/icon vocabulary in src/lib/ui.tsx and src/lib/icons.tsx, and routing in App.tsx.
- Frontend API calls go exclusively through the generated client in src/api/client.ts (produced by npm run gen:api), not raw fetch.
- Session/auth token is stored in localStorage (frontend/src/lib/api.ts) and sent as a bearer token on API calls, alongside a shared project-id bearer baked in at build/deploy time.
- Vitest component tests live beside the components they test under src/, while Playwright e2e specs live in the separate e2e/ directory.
- All test runners (pytest, Vitest, Playwright) write JUnit XML reports to fixed reports/junit paths for the platform's test dashboard.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `npm run test` | Runs Vitest component tests under frontend/src/. |
| frontend e2e tests | `npm run test:e2e` | Runs Playwright acceptance tests in frontend/e2e/ (boots the backend and a built frontend preview locally unless E2E_BASE_URL is set); run npm run test:e2e:install first to fetch the Chromium browser. |
| frontend lint | `npm run lint` | Runs ESLint over the frontend app (CI gate). |
| backend tests | `pytest` | Runs backend unit and integration tests (requires PostgreSQL; see TESTING.md), writing a JUnit report to reports/junit/pytest.xml. |
| backend lint | `ruff check .` | Lints the backend Python code (run from backend/). |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails on startup with an error about alembic.ini being missing. | Ensure alembic.ini and the alembic/ directory sit beside backend/app/ (the Dockerfile copies both into the image); don't remove them from a local checkout. |
| Frontend cannot reach the backend API or CORS errors appear in the browser console. | Confirm the backend is running and that ALLOWED_ORIGINS (if set) includes the frontend's origin; in local dev the defaults already allow http://localhost:5173. |
| pytest fails or cannot connect to a database. | Backend tests require PostgreSQL rather than the default SQLite; start it with docker compose up -d and see TESTING.md for the expected connection details. |
| Playwright e2e tests fail to start or time out. | Run npm run test:e2e:install once to fetch the Chromium browser; ensure nothing else is already bound to ports 8000/4173, since the config boots the backend and a frontend preview locally when E2E_BASE_URL is not set. |
| npm run build succeeds but the app has type errors. | Run npm run typecheck (tsc --noEmit) separately, since build does not typecheck. |
<!-- sdlc:auto:end troubleshooting -->
