# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Member registration, sign-in/out and session handling, plus the seeded librarian and role-granting capability

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Member self-registration | 5 | backend-agent | — |
| US-002 | Story | Member and librarian sign-in | 5 | backend-agent | US-001 |
| US-003 | Story | Sign out and session expiry | 3 | backend-agent | US-002 |
| US-004 | Story | Seeded first librarian | 3 | devops-agent | — |
| US-005 | Story | Grant librarian role to a user | 3 | backend-agent | US-002, US-004 |

## Sprint 2: Sprint 2

Librarian-only access control and full book catalogue management (add/edit/remove/search)

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-006 | Story | Restrict librarian features to librarians | 3 | security-agent | US-002, US-005 |
| US-007 | Story | Add a book | 5 | backend-agent | US-006 |
| US-008 | Story | Edit a book | 3 | backend-agent | US-007 |
| US-009 | Story | Remove a book | 2 | backend-agent | US-007 |
| US-010 | Story | Search the catalogue | 5 | frontend-agent | US-007 |

## Sprint 3: Sprint 3

Core borrowing: available-copy visibility, borrowing rules/limits, loan dashboard and returns

Capacity: 20 points · Committed: 20

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-011 | Story | See available copies | 2 | frontend-agent | US-007, US-010 |
| US-012 | Story | Borrow an available book | 5 | backend-agent | US-010, US-011, US-002 |
| US-013 | Story | Borrowing limits and blocks | 5 | backend-agent | US-012 |
| US-014 | Story | View active loans and due dates | 3 | frontend-agent | US-012 |
| US-016 | Story | Return a book | 5 | backend-agent | US-012 |

## Sprint 4: Sprint 4

Fines (calculation, display, resolution), scheduled reminder/overdue emails and the librarian overdue report

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-015 | Story | See outstanding fines on the dashboard | 2 | frontend-agent | US-017 |
| US-017 | Story | Late-return fine calculation | 3 | backend-agent | US-016 |
| US-018 | Story | Mark a fine paid or waived | 3 | backend-agent | US-017 |
| US-019 | Story | Due-date reminder email | 5 | integration-agent | US-012 |
| US-020 | Story | Overdue notice email | 3 | integration-agent | US-019 |
| US-021 | Story | View overdue books report | 3 | backend-agent | US-016, US-017 |

## Sprint 5: Sprint 5

Responsive polish across phone and desktop for all existing screens

Capacity: 20 points · Committed: 5

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-022 | Story | Responsive use on phone and desktop | 5 | frontend-agent | US-010, US-012, US-014 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
