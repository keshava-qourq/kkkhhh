# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:87` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /books/{id}
- GET /books
- GET /me
- GET /me/fines
- GET /me/loans
- GET /reports/overdue
- POST /auth/logout
- POST /auth/register
- POST /books
- POST /fines/{id}/resolve
- POST /librarians/grant
- POST /loans
- POST /loans/{id}/return
- POST /members/{id}/deactivate
- PUT /books/{id}

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `fdb4c1c`
<!-- sdlc:auto:end source -->
