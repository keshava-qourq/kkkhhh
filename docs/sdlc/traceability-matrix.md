# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Member self-registration | US-001 | 1 | POST /auth/register, api, members, web | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-002 | EPIC-001 | Member and librarian sign-in | US-002 | 1 | GET /me, POST /auth/login, api, members, sessions, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-003 | EPIC-001 | Sign out and session expiry | US-003 | 1 | GET /me, POST /auth/logout, api, members, sessions | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-004 | EPIC-002 | Seeded first librarian | US-004 | 1 | api, db, members | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-002 | Grant librarian role to a user | US-005 | 1 | POST /librarians/grant, POST /members/{id}/deactivate, api, members | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-002 | Restrict librarian features to librarians | US-006 | 2 | DELETE /books/{id}, GET /reports/overdue, POST /books, POST /fines/{id}/resolve, POST /librarians/grant, PUT /books/{id}, api, members, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-007 | EPIC-003 | Add a book | US-007 | 2 | POST /books, api, books, db, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-008 | EPIC-003 | Edit a book | US-008 | 2 | PUT /books/{id}, api, books, loans, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | Remove a book | US-009 | 2 | DELETE /books/{id}, api, books, loans, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-004 | Search the catalogue | US-010 | 2 | GET /books, api, books, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-011 | EPIC-004 | See available copies | US-011 | 3 | GET /books, api, books, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-005 | Borrow an available book | US-012 | 3 | POST /loans, api, books, db, loans, members | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-013 | EPIC-005 | Borrowing limits and blocks | US-013 | 3 | POST /loans, api, fines, loans, members | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-014 | EPIC-006 | View active loans and due dates | US-014 | 3 | GET /me/loans, api, loans, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-006 | See outstanding fines on the dashboard | US-015 | 4 | GET /me/fines, api, fines, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-007 | Return a book | US-016 | 3 | POST /loans/{id}/return, api, books, db, loans | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-007 | Late-return fine calculation | US-017 | 4 | POST /loans/{id}/return, api, fines, loans | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-018 | EPIC-008 | Mark a fine paid or waived | US-018 | 4 | POST /fines/{id}/resolve, api, fines, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-019 | EPIC-009 | Due-date reminder email | US-019 | 4 | email, loans, members, notice_log, scheduler | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-020 | EPIC-009 | Overdue notice email | US-020 | 4 | email, loans, members, notice_log, scheduler | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-021 | EPIC-010 | View overdue books report | US-021 | 4 | GET /reports/overdue, api, loans, members, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-022 | EPIC-011 | Responsive use on phone and desktop | US-022 | 5 | web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
<!-- sdlc:auto:end matrix -->
