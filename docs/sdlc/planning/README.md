# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Members self-register and sign in with email and password; passwords are hashed and sessions end on sign-out, expiry, or deactivation.

Goal: secure self-registration and sign-in/out with hashed passwords and managed sessions so access ends when a member signs out or is deactivated.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

A seeded first librarian exists at setup; librarians can grant the librarian role to others, but it is never self-granted.

Goal: establish librarian role management -- seed the first librarian account, allow librarians to grant the role to existing users, and restrict librarian-only features to librarians.

**Related:** US-004, US-005, US-006

### EPIC-003 · approved · source: planning:EPIC-003

Librarians maintain the catalogue manually: add, edit, and remove books with title, author, ISBN, and total copies.

Goal: provide manual catalogue management (no bulk import or external ISBN lookup) covering add, edit, and remove operations.

**Related:** US-007, US-008, US-009

### EPIC-004 · approved · source: planning:EPIC-004

Members search the catalogue by title, author, or ISBN and see copy availability, with no holds/reservations/waitlists.

Goal: enable catalogue search and show per-book available-copy counts so members know what they can borrow now.

**Related:** US-010, US-011

### EPIC-005 · approved · source: planning:EPIC-005

Members borrow available books on fixed 14-day loans, capped at 3 at a time, blocked by overdue loans or outstanding fines.

Goal: implement core borrowing rules -- 14-day fixed loan term, 3-book fixed limit, and blocks for overdue loans or outstanding fines -- none of which are librarian-configurable.

**Related:** US-012, US-013

### EPIC-006 · approved · source: planning:EPIC-006

Members view their active loans, due dates, and outstanding fines on a dashboard.

Goal: give members a single dashboard view of active loans (with due dates and overdue marking) and any outstanding fines.

**Related:** US-014, US-015

### EPIC-007 · approved · source: planning:EPIC-007

Members return borrowed books, closing the loan and freeing a copy; late returns incur a fixed 0.50 USD/day fine.

Goal: process returns, closing loans and restoring availability, and calculate late fines at a fixed rate of 0.50 USD per day past due, display-only (no online payment).

**Related:** US-016, US-017

### EPIC-008 · approved · source: planning:EPIC-008

Librarians can mark a member's fine as paid or waived to clear outstanding balances and lift borrowing blocks.

Goal: allow librarians to resolve fines (mark paid or waived) since fines are tracked/displayed only with no online payment option.

**Related:** US-018

### EPIC-009 · approved · source: planning:EPIC-009

A daily scheduled job emails due-date reminders 2 days before a loan is due and overdue notices for past-due loans.

Goal: send automated reminder and overdue-notice emails via a transactional email service (API key required), with duplicate-send prevention per day and logged failures if the key is missing or invalid.

**Related:** US-019, US-020

### EPIC-010 · approved · source: planning:EPIC-010

Librarians view a report of all overdue loans to follow up with members.

Goal: provide librarians an overdue-loans report showing book, member, and days overdue, or a clear empty state when none exist.

**Related:** US-021

### EPIC-011 · approved · source: planning:EPIC-011

The product is a single responsive web app usable on phone and desktop browsers, with no native mobile app.

Goal: ensure all catalogue, dashboard, and form screens adapt responsively across phone and desktop browsers without a separate native app.

**Related:** US-022

### SPRINT-1 · approved · source: plan:Sprint 1

Sprint 1 builds member registration, sign-in/out and session handling, plus the seeded librarian and role-granting capability.

Goal: Member registration, sign-in/out and session handling, plus the seeded librarian and role-granting capability. Capacity: 20 points. Items: US-001 (5 pts, backend-agent), US-002 (5 pts, backend-agent), US-003 (3 pts, backend-agent), US-004 (3 pts, devops-agent), US-005 (3 pts, backend-agent) -- total 19 of 20 points; EPIC-001 and EPIC-002 listed as unassigned epic items with no points.

**Related:** EPIC-001, US-001, US-002, US-003, EPIC-002, US-004, US-005

### SPRINT-2 · approved · source: plan:Sprint 2

Sprint 2 delivers librarian-only access control and full book catalogue management.

Goal: Librarian-only access control and full book catalogue management (add/edit/remove/search). Capacity: 20 points. Items: US-006 (3 pts, security-agent), US-007 (5 pts, backend-agent), US-008 (3 pts, backend-agent), US-009 (2 pts, backend-agent) -- total 13 of 20 points; EPIC-002 and EPIC-003 listed as unassigned epic items with no points.

**Related:** EPIC-002, US-006, EPIC-003, US-007, US-008, US-009

### SPRINT-3 · approved · source: plan:Sprint 3

Sprint 3 covers core borrowing: available-copy visibility, borrowing rules/limits, loan dashboard and returns.

Goal: Core borrowing: available-copy visibility, borrowing rules/limits, loan dashboard and returns. Capacity: 20 points. Items: US-010 (5 pts, frontend-agent), US-011 (2 pts, frontend-agent), US-012 (5 pts, backend-agent), US-013 (5 pts, backend-agent), US-014 (3 pts, frontend-agent), US-015 (2 pts, frontend-agent), US-016 (5 pts, backend-agent) -- total 27 points listed against a 20-point capacity (capacity/points mismatch as given in the input); EPIC-004, EPIC-005, EPIC-006, EPIC-007 listed as unassigned epic items with no points.

**Related:** EPIC-004, US-010, US-011, EPIC-005, US-012, US-013, EPIC-006, US-014, US-015, EPIC-007, US-016

### SPRINT-4 · approved · source: plan:Sprint 4

Sprint 4 covers fines (calculation, display, resolution), scheduled reminder/overdue emails and the librarian overdue report.

Goal: Fines (calculation, display, resolution), scheduled reminder/overdue emails and the librarian overdue report. Capacity: 20 points. Items: US-017 (3 pts, backend-agent), US-018 (3 pts, backend-agent), US-019 (5 pts, integration-agent), US-020 (3 pts, integration-agent), US-021 (3 pts, backend-agent) -- total 17 of 20 points; EPIC-007, EPIC-008, EPIC-009, EPIC-010 listed as unassigned epic items with no points.

**Related:** EPIC-007, US-017, EPIC-008, US-018, EPIC-009, US-019, US-020, EPIC-010, US-021

### SPRINT-5 · approved · source: plan:Sprint 5

Sprint 5 delivers responsive polish across phone and desktop for all existing screens.

Goal: Responsive polish across phone and desktop for all existing screens. Capacity: 20 points. Items: US-022 (5 pts, frontend-agent) -- total 5 of 20 points; EPIC-011 listed as an unassigned epic item with no points.

**Related:** EPIC-011, US-022
<!-- sdlc:auto:end narrative -->
