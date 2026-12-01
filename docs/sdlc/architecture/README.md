# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Overall approved architecture for a single-library book-lending system: React 19 SPA, FastAPI 0.115 backend, PostgreSQL 16, and a once-a-day SendGrid reminder job. Enforces a 3-book borrow limit, fixed 14-day loans, 0.50 USD/day fines, and blocks on overdue/unpaid members.

Version 1, status approved. Lending rules (borrow up to 3 books, 14-day loans, 0.50 USD/day late fines, blocking members with overdues or unpaid fines) are enforced server-side by the API, with a seeded librarian account and role grants. Authentication uses server-side sessions with an opaque bearer token because the SPA and API are served from different origins. Explicitly out of scope: online fine payment and holds/reservations.

### ARCH-COMP-WEB · approved · source: architecture:component:web

Library Web App (SPA) built in React 19: a responsive single-page app covering registration, sign-in, catalogue search, member dashboard, borrow/return actions, and librarian management screens.

Serves both members and librarians. Covers: registration, sign-in, catalogue search, member dashboard of loans and fines, borrow/return actions, and librarian book-management, fine, role-grant and overdue-report screens. Reads the API base URL from the VITE_API_BASE_URL environment variable and sends an Authorization: Bearer <token> header on every API call.

**Related:** ARCH-PATH-REG, ARCH-PATH-BORROW, ARCH-PATH-RETURN, ARCH-API-001

### ARCH-COMP-API · approved · source: architecture:component:api

Lending API built on FastAPI 0.115: the sole holder of all business rules for authentication, catalogue management, borrowing/returns, fines, and role grants.

Responsibilities: password hashing and opaque-token session auth; role-based access control (member vs librarian); catalogue CRUD; available-copies counting; borrowing limits and blocks; 14-day loan terms; same-day 0.50 USD/day fine calculation; fine paid/waived workflow; seeded librarian and role grants; overdue report generation.

**Related:** ARCH-PATH-REG, ARCH-PATH-BORROW, ARCH-PATH-RETURN, ARCH-DATA-001, ARCH-API-001

### ARCH-COMP-SCHEDULER · approved · source: architecture:component:scheduler

Daily Reminder Job, a FastAPI 0.115 Python job using APScheduler, run once per day to send due-date and overdue notices.

Runs once per day: sends due-date reminders 2 days before due and overdue notices for past-due loans via the email service; logs send failures; marks the day processed so no duplicate notices are sent on re-run.

**Related:** ARCH-PATH-JOB, ARCH-DEPLOY-JOB, ARCH-COMP-EMAIL

### ARCH-COMP-DB · approved · source: architecture:component:db

Relational Database on PostgreSQL 16 storing members, roles, sessions, books, copies, loans, fines and daily-job run records with referential integrity.

Enforces that a copy is never lent twice and that fines total correctly, via relational integrity constraints across members, sessions, books, loans, fines and notice/job-run records.

**Related:** ARCH-DATA-001, ARCH-DEPLOY-DB

### ARCH-COMP-EMAIL · approved · source: architecture:component:email

Transactional Email component using SendGrid to deliver reminder and overdue notices reliably and out of spam folders.

Sends reminder and overdue emails on behalf of the Daily Reminder Job, using a SendGrid API key, with emphasis on deliverability (avoiding spam folders).

**Related:** ARCH-COMP-SCHEDULER, ARCH-PATH-JOB

### ARCH-PATH-REG · approved · source: architecture:critical-path:registration-signin

Member registration and sign-in critical path: self-registration with bcrypt-hashed password, sign-in issuing an opaque session token, and server-side sign-out/deactivation revocation.

A prospective member registers with a valid email and non-blank password; rejected if the email is already used or invalid. The password is stored only as a bcrypt hash and the member role is assigned. Sign-in verifies the password against the hash, returning an opaque session token in the body on success, or a generic error on failure. Sign-out and account deactivation revoke the token server-side.

**Related:** ARCH-COMP-WEB, ARCH-COMP-API, ARCH-COMP-DB

### ARCH-PATH-BORROW · approved · source: architecture:critical-path:borrow

Borrow-a-book critical path: enforces the 3-active-loan limit, no-overdue and no-outstanding-fine blocks, and atomic availability decrement on a 14-day loan.

A signed-in member borrows an available copy. The API checks the member is not blocked (fewer than 3 active loans, no overdue loan, no outstanding fine) and that a copy is available, then atomically creates a loan with a due date 14 days from today and decrements availability. Refuses with a clear message otherwise.

**Related:** ARCH-COMP-API, ARCH-COMP-DB, ARCH-COMP-WEB

### ARCH-PATH-RETURN · approved · source: architecture:critical-path:return

Return-a-book critical path: closes the loan, frees a copy, and calculates a same-day 0.50 USD/day fine if returned late.

A member returns an active loan. The loan is closed and availability increases by one. If returned after the due date, a fine of 0.50 USD per day past due is calculated on the return day and recorded; the confirmation shows the amount and notes it is settled with a librarian.

**Related:** ARCH-COMP-API, ARCH-COMP-DB, ARCH-COMP-WEB

### ARCH-PATH-JOB · approved · source: architecture:critical-path:daily-job

Daily reminder and overdue email job critical path: finds loans due in 2 days or past due, sends notices via SendGrid, and prevents duplicate same-day sends.

Once a day the scheduler finds loans due in exactly 2 days and loans past due, sends a reminder or overdue email via SendGrid, logs any send failure, and records the run so re-running the same day sends no duplicates.

**Related:** ARCH-COMP-SCHEDULER, ARCH-COMP-EMAIL, ARCH-COMP-DB

### ARCH-DATA-001 · approved · source: architecture:entities

Relational data model covering members, sessions, books, loans, fines and a notice log.

members: id, email, password_hash, is_librarian, is_active, created_at. sessions: token, member_id, created_at, expires_at, revoked_at. books: id, title, author, isbn, total_copies, created_at. loans: id, book_id, member_id, borrowed_on, due_date, returned_on, status. fines: id, member_id, loan_id, amount_usd, status, created_at, resolved_at. notice_log: id, loan_id, notice_type, sent_for_day, send_status, created_at.

**Related:** ARCH-COMP-DB, ARCH-COMP-API

### ARCH-API-001 · approved · source: architecture:endpoints

Full REST API surface of the Lending API: auth, catalogue, loans, fines, librarian administration and reporting endpoints.

POST /auth/register - self-register a member, rejects duplicate/invalid email and blank password, assigns member role only. POST /auth/login - verifies password, returns opaque session token in body, generic error on failure. POST /auth/logout - revokes current session token server-side. GET /me - returns signed-in user's profile and role. GET /books - search catalogue by title/author/ISBN with available-copies count, clear no-results when empty. POST /books - librarian adds a book, total_copies must be >=1, all copies start available. PUT /books/{id} - librarian edits a book, rejects reducing total_copies below copies on loan. DELETE /books/{id} - librarian removes a book, refused while any copy is on loan. POST /loans - member borrows an available book, enforces under-3 active loans, no overdue, no outstanding fine, creates 14-day loan. POST /loans/{id}/return - member returns a loan, closes it, frees a copy, records 0.50 USD/day fine if late. GET /me/loans - member dashboard of active loans with due dates, overdue flags, empty-state when none. GET /me/fines - member dashboard of outstanding fines in USD and total owed. POST /fines/{id}/resolve - librarian marks a fine paid or waived, clearing balance and borrowing block. POST /librarians/grant - librarian grants librarian role to an existing user, never self-granted, change recorded. POST /members/{id}/deactivate - librarian deactivates an account, revokes its sessions. GET /reports/overdue - librarian overdue report listing book, member and days overdue per loan, empty-state when none.

**Related:** ARCH-COMP-API, ARCH-COMP-WEB, ARCH-DATA-001

### ARCH-DEPLOY-WEB · approved · source: architecture:deployment-node:web

SPA hosted as a static React 19 (Vite) build on Amazon S3 with CloudFront as CDN.

Deployment node: SPA Hosting, Amazon S3 + CloudFront, serving the static React 19 (Vite) production build.

**Related:** ARCH-COMP-WEB

### ARCH-DEPLOY-API · approved · source: architecture:deployment-node:api

Lending API deployed as a FastAPI 0.115 container on AWS App Runner, Python 3.12.

Deployment node: Lending API, AWS App Runner, running FastAPI 0.115 on Python 3.12 as a container.

**Related:** ARCH-COMP-API

### ARCH-DEPLOY-JOB · approved · source: architecture:deployment-node:scheduler

Daily Reminder Job triggered once a day via Amazon EventBridge Scheduler against an App Runner job trigger.

Deployment node: Daily Reminder Job, Amazon EventBridge Scheduler + App Runner job trigger, running the FastAPI 0.115 Python job (APScheduler-driven entrypoint).

**Related:** ARCH-COMP-SCHEDULER

### ARCH-DEPLOY-DB · approved · source: architecture:deployment-node:db

Database hosted on Amazon RDS for PostgreSQL 16.

Deployment node: Database, Amazon RDS for PostgreSQL 16.

**Related:** ARCH-COMP-DB

### ARCH-DEPLOY-EMAIL · approved · source: architecture:deployment-node:email

Email delivery provided as SaaS via SendGrid.

Deployment node: Email, SendGrid, SaaS transactional email.

**Related:** ARCH-COMP-EMAIL

### ARCH-TECH-FRONTEND · approved · source: architecture:technology-decision:frontend

Frontend technology chosen: React 19, over Vue and Svelte alternatives.

Builds the responsive catalogue search, member dashboard and librarian forms as a single SPA served from CloudFront, reading the API base URL from VITE_API_BASE_URL and sending a Bearer token on every call. Alternatives considered: Vue, Svelte.

**Related:** ARCH-COMP-WEB

### ARCH-TECH-BACKEND · approved · source: architecture:technology-decision:backend

Backend technology chosen: FastAPI 0.115, over Django REST Framework and Flask alternatives.

Holds all lending rules (3-book limit, 14-day loans, 0.50 USD/day fines, blocks, role grants, seeding), password hashing and opaque-token sessions, plus the daily email job, in one Python codebase. Alternatives considered: Django REST Framework, Flask.

**Related:** ARCH-COMP-API, ARCH-COMP-SCHEDULER

### ARCH-TECH-DB · approved · source: architecture:technology-decision:database

Database technology chosen: PostgreSQL 16, over MySQL and SQLite alternatives.

Enforces the relational integrity between members, books, loans and fines, and reliably derives available copies so a copy is never lent twice; case-insensitive citext gives unique emails and simple ILIKE covers title/author/ISBN search. Alternatives considered: MySQL, SQLite.

**Related:** ARCH-COMP-DB, ARCH-DATA-001

### ARCH-TECH-CLOUD · approved · source: architecture:technology-decision:cloud

Cloud provider chosen: AWS, over Azure and Google Cloud alternatives.

Runs the always-on API (App Runner), the PostgreSQL database (RDS) and the once-a-day job (EventBridge Scheduler), with the SPA on S3+CloudFront, all reachable from any browser. Alternatives considered: Azure, Google Cloud.

**Related:** ARCH-DEPLOY-WEB, ARCH-DEPLOY-API, ARCH-DEPLOY-JOB, ARCH-DEPLOY-DB
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | Library Web App (SPA) | React 19 | Responsive React single-page app for members and librarians: registration, sign-in, catalogue search, member dashboard of loans and fines, borrow/return actions, and librarian book-management, fine, role-grant and overdue-report screens. Reads the API base URL from VITE_API_BASE_URL and sends Authorization: Bearer <token> on every call. | api |
| api | Lending API | FastAPI 0.115 | FastAPI backend holding all business rules: password hashing and opaque-token session auth, role-based access (member vs librarian), catalogue CRUD, available-copies counting, borrowing limits and blocks, 14-day loans, same-day 0.50 USD/day fine calculation, fine paid/waived, seeded librarian and role grants, overdue report. | db, email |
| scheduler | Daily Reminder Job | FastAPI 0.115 (Python job using APScheduler) | Runs once per day to send due-date reminders 2 days before due and overdue notices for past-due loans via the email service, logging send failures and marking the day processed so no duplicate notices are sent. | db, email |
| db | Relational Database | PostgreSQL 16 | Stores members, roles, sessions, books, copies, loans, fines and daily-job run records with referential integrity, enforcing that a copy is never lent twice and fines total correctly. | — |
| email | Transactional Email | SendGrid | Sends reminder and overdue emails reliably and out of spam folders using an API key. | — |

```mermaid
graph TD
  c_web["Library Web App (SPA)"]
  c_api["Lending API"]
  c_scheduler["Daily Reminder Job"]
  c_db["Relational Database"]
  c_email["Transactional Email"]
  c_web --> c_api
  c_api --> c_db
  c_api --> c_email
  c_scheduler --> c_db
  c_scheduler --> c_email
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Member registration and sign-in

A prospective member registers with a valid email and non-blank password (rejected if the email is already used or invalid); the password is stored only as a bcrypt hash and the member role is assigned. Sign-in verifies the password against the hash, returns an opaque session token in the body on success, or a generic error on failure. Sign-out and deactivation revoke the token server-side.

- **Components:** web, api, db
- **Modules:** auth.routes, auth.service, auth.security, members.repository, sessions.repository
- **Key functions:** register(email, password), hash_password(password), verify_password(password, hash), authenticate(email, password), create_session(member_id), revoke_session(token), get_current_user(token)

```mermaid
sequenceDiagram
  participant U as Member
  participant W as Web App
  participant A as Lending API
  participant D as Database
  U->>W: Submit email and password
  W->>A: POST /auth/login
  A->>D: Fetch member by email
  D-->>A: Member with password_hash
  A->>A: verify_password against hash
  A->>D: Insert session with opaque token
  A-->>W: 200 token in body
  W->>W: Store token
  W->>A: GET /me with Bearer token
  A-->>W: 200 member profile and role
```

### Borrow a book with limits and blocks

A signed-in member borrows an available copy. The API checks the member is not blocked (fewer than 3 active loans, no overdue loan, no outstanding fine) and that a copy is available, then atomically creates a loan with a due date 14 days from today and decrements availability. Refuses with a clear message otherwise.

- **Components:** web, api, db
- **Modules:** loans.routes, loans.service, books.repository, fines.repository
- **Key functions:** borrow(member_id, book_id), assert_can_borrow(member_id), count_active_loans(member_id), has_overdue(member_id), has_outstanding_fine(member_id), reserve_available_copy(book_id)

```mermaid
sequenceDiagram
  participant M as Member
  participant W as Web App
  participant A as Lending API
  participant D as Database
  M->>W: Tap Borrow
  W->>A: POST /loans with Bearer token
  A->>D: Count active loans, overdue, fines
  D-->>A: Counts
  A->>A: assert_can_borrow - under 3, no overdue, no fine
  A->>D: Lock and claim an available copy
  D-->>A: Copy reserved
  A->>D: Insert loan due in 14 days
  A-->>W: 201 loan with due date
  W-->>M: Show due date and updated availability
```

### Return a book with same-day fine

A member returns an active loan. The loan is closed and availability increases by one. If returned after the due date, a fine of 0.50 USD per day past due is calculated on the return day and recorded; the confirmation shows the amount and notes it is settled with a librarian.

- **Components:** web, api, db
- **Modules:** loans.routes, loans.service, fines.service
- **Key functions:** return_loan(loan_id, member_id), calculate_fine(due_date, return_date), close_loan(loan_id), release_copy(copy_id), record_fine(member_id, amount)

```mermaid
sequenceDiagram
  participant M as Member
  participant W as Web App
  participant A as Lending API
  participant D as Database
  M->>W: Tap Return
  W->>A: POST /loans/{id}/return with Bearer token
  A->>D: Load loan and verify owner
  A->>A: calculate_fine - days late times 0.50
  A->>D: Close loan, release copy, record fine if late
  A-->>W: 200 confirmation with fine amount
  W-->>M: Show fine in USD - settle with librarian
```

### Daily reminder and overdue email job

Once a day the scheduler finds loans due in exactly 2 days and loans past due, sends a reminder or overdue email via SendGrid, logs any send failure, and records the run so re-running the same day sends no duplicates.

- **Components:** scheduler, db, email
- **Modules:** jobs.daily_notices, notifications.email_client, jobs.run_log.repository
- **Key functions:** run_daily_notices(today), find_due_in_two_days(today), find_overdue(today), send_email(to, subject, body), already_ran_today(today), mark_notified(loan_id, type, day)

```mermaid
sequenceDiagram
  participant S as Scheduler
  participant D as Database
  participant E as SendGrid
  S->>D: already_ran_today?
  D-->>S: No
  S->>D: Find loans due in 2 days and overdue loans
  D-->>S: Loan list with member emails
  loop Each loan not yet notified today
    S->>E: Send reminder or overdue email
    E-->>S: Accepted or error
    S->>D: Mark notified or log failure
  end
  S->>D: Record daily run complete
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Hosting | Amazon S3 + CloudFront | Static React 19 build (Vite) | CDN edge, static | dev |
| Lending API | AWS App Runner | FastAPI 0.115 on Python 3.12 (container) | 1 small always-on instance | dev |
| Daily Reminder Job | Amazon EventBridge Scheduler + App Runner job trigger | FastAPI 0.115 Python job (APScheduler-driven entrypoint) | Once per day | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | 1 small instance, encryption at rest and automated backups | dev |
| Email | SendGrid | SaaS transactional email | Managed | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Hosting | Lending API | HTTPS |
| Lending API | Database | PostgreSQL/TLS |
| Daily Reminder Job | Database | PostgreSQL/TLS |
| Lending API | Email | HTTPS |
| Daily Reminder Job | Email | HTTPS |

```mermaid
graph LR
  n_SPA_Hosting["SPA Hosting<br/>Amazon S3 + CloudFront"]
  n_Lending_API["Lending API<br/>AWS App Runner"]
  n_Daily_Reminder_Job["Daily Reminder Job<br/>Amazon EventBridge Scheduler + App Runner job trigger"]
  n_Database["Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Email["Email<br/>SendGrid"]
  n_SPA_Hosting -->|"HTTPS"| n_Lending_API
  n_Lending_API -->|"PostgreSQL/TLS"| n_Database
  n_Daily_Reminder_Job -->|"PostgreSQL/TLS"| n_Database
  n_Lending_API -->|"HTTPS"| n_Email
  n_Daily_Reminder_Job -->|"HTTPS"| n_Email
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
