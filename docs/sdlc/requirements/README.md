# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology-stack

Technology stack approved by the product owner for this project; must be designed against exactly as specified.

Backend: FastAPI 0.115 -- implements borrowing rules (3-book limit, 14-day loans, 0.50 USD/day fines), overdue/fine blocking, seeding and granting the librarian role, login/password-hashing, and the daily reminder job. Cloud: AWS -- hosts one small always-on web app, its database and a once-a-day reminder job, reachable from any phone or desktop browser. Database: PostgreSQL 16 -- relational storage for members, books, copies, loans, fines and roles, enforcing referential integrity (a copy cannot be lent twice, fines total correctly), sized for a few hundred members. Frontend: React 19 -- single responsive web app with catalogue search, member dashboard, and librarian book-management forms.

### REQ-SERVICES · approved · source: requirements:services

One external runtime service is approved: SendGrid for transactional email.

Email: SendGrid (SaaS, env var SENDGRID_API_KEY) -- sends due-date reminders 2 days before a loan is due and overdue notices from the daily job, reliably and avoiding spam filters. Required API key: SENDGRID_API_KEY (value must be set as <your-api-key> placeholder, never a real credential in documentation).

### REQ-SCOPE · approved · source: requirements:scope

Defines what this delivery (lightweight scope, requirements v1) includes and explicitly excludes.

In scope: member self-registration and login with hashed passwords; catalogue search by title/author/ISBN; available-copies count per book; borrowing up to 3 books on 14-day loans; member dashboard of active loans and due dates; book return with same-day late-fine calculation (0.50 USD/day); fine amount displayed to member (no online payment); book catalogue entry (title, author, ISBN, total copies) entered by hand with no bulk import or ISBN lookup; single responsive web app for phone and desktop, no native app; fixed 3-book limit, 14-day loan, 0.50 USD/day fine (none configurable). Out of scope -- not designed or built: book holds/reservations/waitlists; online fine payment/card processing.

### REQ-FEAT-SIGNIN · approved · source: requirements:feature:Sign-in & accounts

Covers member self-registration, sign-in and sign-out/session-expiry behavior.

Member self-registration: account created only if email is valid, password not blank, and no existing account uses that email; new user gets member role only. Sign in: registered member or librarian signs in with email and password and is taken to their dashboard, seeing role-appropriate features. Sign out and session expiry: a signed-in user can sign out to end session; sessions also end on expiry; once a librarian deactivates an account, the user can no longer use it.

### REQ-FEAT-LIBROLES · approved · source: requirements:feature:Librarian roles

Covers the seeded first librarian and the ability to grant the librarian role.

Seeded first librarian: a single first librarian account exists after setup, with a credential placeholder such as <set-at-first-login> that must be set before use; this librarian has full permissions including granting the librarian role to others. Grant the librarian role: a signed-in librarian can grant the role to an existing user, who gains librarian permissions on their next session; the change is recorded; the role is never self-granted.

### REQ-FEAT-SEARCH · approved · source: requirements:feature:Catalogue search

Covers searching the catalogue and seeing per-book available-copies counts.

Search the catalogue: signed-in member searches by title, author or ISBN and sees matching books with details; a search with no matches shows a clear no-results message. See available copies: each book shows how many copies are currently available; when every copy is on loan, the book shows as unavailable with zero copies available and offers no hold, reservation or waitlist.

### REQ-FEAT-BORROW · approved · source: requirements:feature:Borrowing & returns

Covers borrowing an available book, borrowing limits/blocks, returning a book, and late-fine calculation.

Borrow an available book: a member within the rules can borrow a book with an available copy; loan created with due date 14 days from today (fixed, not configurable), available copies count drops by one. Borrowing limits and blocks: refused when member already holds 3 active loans, has an overdue loan, or has an outstanding fine, until resolved (3-book limit fixed, not configurable). Return a book: loan closed, available copies count increases by one; on-time return creates no fine and shows confirmation. Late-return fine calculation: a 0.50 USD/day fine (fixed, not configurable) is calculated on day of return and recorded against the member; confirmation shows the USD amount and notes it must be settled with a librarian.

### REQ-FEAT-DASHBOARD · approved · source: requirements:feature:Member dashboard

Covers the member's view of active loans/due dates and outstanding fines.

View active loans and due dates: dashboard lists each borrowed book with its due date, clearly marking any past-due loan; when there are no active loans, a message says so. See outstanding fines: dashboard shows outstanding fines in USD and the total owed; when there are no fines, none is shown.

### REQ-FEAT-BOOKMGMT · approved · source: requirements:feature:Book management

Covers librarian add/edit/remove of catalogue books, entered manually.

Add a book: librarian enters title, author, ISBN and total copies (1 or more); all copies start available; missing required fields or copies below 1 are rejected with a validation message; no bulk import or automatic ISBN lookup. Edit a book: librarian edits title, author, ISBN or total copies and catalogue reflects the change; reducing total copies below the number currently on loan is rejected. Remove a book: librarian removes a book with no copies on loan, after which it no longer appears in catalogue or search; removal refused while any copy is on loan.

### REQ-FEAT-FINES · approved · source: requirements:feature:Fines

Covers librarian clearing of a member's outstanding fine as paid or waived.

Mark a fine paid or waived: librarian marks a member's outstanding fine as paid or waived, clearing it from the member's balance and dashboard; once resolved, the fine-related borrowing block no longer applies. No online payment; fines are settled offline.

### REQ-FEAT-REMINDERS · approved · source: requirements:feature:Reminders & reports

Covers the daily reminder/overdue email job and the librarian overdue-books report.

Due-date reminder email: daily scheduled job emails each member a reminder 2 days before a loan is due, with book title and due date. Overdue notice email: daily job emails a member an overdue notice when a loan is past due, identifying the book. Overdue books report: librarian opens a report of all overdue loans showing book, member and days overdue; when nothing is overdue, a message says so.

### NFR-001 · approved · source: requirements:NFR-001

[security] Passwords are never stored in plain text; only a hash is kept and verified at sign-in.

Member and librarian passwords are never stored in plain text; only a hash is kept, and each sign-in verifies the entered password against that stored hash.

### NFR-002 · approved · source: requirements:NFR-002

[security] Sessions end on sign-out, expiry, or account deactivation.

A signed-in session ends when the user signs out, when it expires after its idle or active period, or when a librarian deactivates the account; once ended, the user must sign in again before using any member or librarian feature.

### NFR-003 · approved · source: requirements:NFR-003

[security] Sign-in failures show a generic error that does not reveal which field was wrong.

When sign-in fails, the user sees a generic error that does not reveal whether the email or the password was the part that did not match.

### NFR-004 · approved · source: requirements:NFR-004

[security] Librarian-only features are restricted to the librarian role; the role can never be self-granted.

Adding, editing and removing books, the overdue report, fine actions and role grants are reachable only by users with the librarian role, and the librarian role can never be granted to oneself.

### NFR-005 · approved · source: requirements:NFR-005

[privacy] Members can see only their own loans and fines.

A member can view only their own active loans, due dates and fines; another member's borrowing or fine details are never shown to them.

### NFR-006 · approved · source: requirements:NFR-006

[scalability] The app supports one small community or school library without degrading.

The app supports one small community or school library, serving its members and their loan and fine history without degrading. Target: up to a few hundred members.

### NFR-007 · approved · source: requirements:NFR-007

[compatibility] Single responsive web app works on both phone and desktop browsers, no native app needed.

The product is a single responsive web application whose catalogue, dashboard and forms adapt to the screen size and remain fully usable on both phone and desktop browsers, with no native app required. Target: phone and desktop browsers.

### NFR-008 · approved · source: requirements:NFR-008

[availability] Reminder and overdue emails are sent reliably and without duplicates.

Due-date reminders and overdue notices are sent through a transactional email service so they are delivered reliably and are not treated as spam, and the daily job does not send a member duplicate notices for the same day.

### NFR-009 · approved · source: requirements:NFR-009

[maintainability] Email send failures are logged rather than silently lost.

If the email service API key is missing or invalid, a failed send is logged rather than silently lost so the problem can be found and fixed.

### NFR-010 · approved · source: requirements:NFR-010

[usability] Empty states (no search results, no active loans, no overdue loans) show a clear message, never an error or blank screen.

When a catalogue search matches nothing, a dashboard has no active loans, or the overdue report has no overdue loans, the user sees a clear message saying so rather than an error or a blank screen.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-01

**Capabilities in scope:** Member self-registration and login with hashed passwords, Catalogue search by title, author or ISBN, Available-copies count shown for each book, Borrowing up to 3 books at a time on 14-day loans, Member dashboard of active loans and due dates, Book return with same-day late-fine calculation (0.50 USD/day), Fine amount displayed to the member, Book catalogue entry (title, author, ISBN, total copies), Fines are shown only, with no online payment, Books entered by hand, no bulk import or ISBN lookup, One responsive web app for phone and desktop, no native app, Fixed 3-book limit, 14-day loan, 0.50 USD/day fine

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The rules of your library — borrow up to 3, 14-day loans, 0.50 USD/day fines, blocking members with overdues or unpaid fines, seeding and granting the librarian role — all live in the backend. FastAPI is a clean, modern Python framework that handles these rules, the login/password-hashing, and the daily reminder job in one codebase, and is the option this platform builds. |
| cloud | AWS | You need somewhere dependable to run one small always-on web app, its database and a once-a-day reminder job, reachable from any phone or desktop browser. AWS covers all of this and is the platform's default target, giving a single library a hosting home that won't be outgrown and that most IT support people can work with. |
| database | PostgreSQL | Your data is naturally relational — members, books, copies, loans, fines and roles all reference each other — and borrowing must be accurate (a copy can't be lent twice at once, fines must total correctly). PostgreSQL enforces these relationships and counts copies reliably, and comfortably handles a few hundred members and their loan history. It is also the database this platform builds on. |
| frontend | React | Your product is one responsive web app that must work on both phones and desktop browsers, with interactive screens like catalogue search, a member dashboard of active loans and due dates, and librarian book-management forms. React is well suited to these dynamic, logged-in screens and is the standard choice this platform builds, so you get a maintainable, widely-supported app for a small two-role library. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Member Accounts & Authentication

Members self-register and sign in with email and password. Passwords are stored hashed and sessions are managed securely so that access ends when a member signs out or their account is deactivated.

### US-001: Member self-registration

**Priority:** critical

> As a prospective library member, I want to register with my email and a password, so that I can access the catalogue and borrow books.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the registration page and no account exists for my email | I submit a valid email and a password | a member account is created, my password is stored only as a hash (never in plain text), and I am signed in or directed to sign in |
| AC-002 | an account already exists for the email I enter | I submit the registration form | registration is rejected with a message that the email is already in use and no duplicate account is created |
| AC-003 | I enter an invalid email or leave the password blank | I submit the registration form | registration is rejected with a validation message and no account is created |
| AC-004 | I register with no role chosen | my account is created | I am assigned the member role only, never the librarian role |

### US-002: Member and librarian sign-in

**Priority:** critical

> As a registered user, I want to sign in with my email and password, so that I can use the features available to my role.

| ID | Given | When | Then |
|---|---|---|---|
| AC-005 | I have a registered account | I sign in with the correct email and password | I am granted an authenticated session and taken to my dashboard |
| AC-006 | I enter an email or password that does not match an account | I attempt to sign in | sign-in is refused with a generic error and no indication of which field was wrong |
| AC-007 | my password is checked at sign-in | the system verifies it | it is compared against the stored hash and the plain-text password is never stored |

### US-003: Sign out and session expiry

**Priority:** high

> As a signed-in user, I want my session to end when I sign out or after it expires, so that others cannot use my account from my device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I am signed in | I choose to sign out | my session is ended and I must sign in again to access member or librarian features |
| AC-009 | my session has been idle or active beyond its expiry period | I next make a request | the expired session is rejected and I am required to sign in again |
| AC-010 | my account has been deactivated by a librarian | I attempt to use any existing session or sign in | access is refused |

## EPIC-002: Librarian Roles & Account Management

A first librarian is seeded at setup. Librarians can grant the librarian role to existing users; the role is never self-granted. Only librarians can reach librarian features.

### US-004: Seeded first librarian

**Priority:** high

> As a library administrator setting up the app, I want a first librarian account to exist at setup, so that someone can manage the catalogue and grant roles before any member registers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | the application is set up for the first time | setup completes | exactly one seeded librarian account exists with a credential placeholder such as <set-at-first-login> that must be set before use |
| AC-012 | the seeded librarian signs in | they access the app | they have full librarian permissions including granting the librarian role to others |

### US-005: Grant librarian role to a user

**Priority:** medium

> As a librarian, I want to grant the librarian role to an existing user, so that other trusted people can help manage the library.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am a signed-in librarian viewing an existing member account | I grant that user the librarian role | the user gains librarian permissions on their next session and the change is recorded |
| AC-014 | I am a member without the librarian role | I attempt to grant myself or anyone the librarian role | the action is refused because the role is never self-granted |

### US-006: Restrict librarian features to librarians

**Priority:** high

> As a library, I want librarian-only features to be reachable only by librarians, so that members cannot manage the catalogue, fines or roles.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I am signed in as a member | I try to open a librarian feature (add/edit/remove books, overdue report, fine actions, role grants) | access is refused |
| AC-016 | I am signed in as a librarian | I open a librarian feature | access is granted |

## EPIC-003: Book Catalogue Management

Librarians maintain the catalogue by adding, editing and removing books manually with title, author, ISBN and total copies. There is no bulk import or external ISBN/catalogue lookup.

### US-007: Add a book

**Priority:** critical

> As a librarian, I want to add a book with its title, author, ISBN and total copies, so that members can find and borrow it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am a signed-in librarian on the add-book form | I enter a title, author, ISBN and a total copies count of 1 or more and save | the book is added to the catalogue with all copies initially available |
| AC-018 | I leave a required field blank or enter total copies below 1 | I try to save | the book is not added and I see a validation message |
| AC-019 | I am adding a book | I look for a bulk import or automatic ISBN/catalogue lookup option | none is offered because books are entered manually one at a time |

### US-008: Edit a book

**Priority:** high

> As a librarian, I want to edit a book's details and total copies, so that the catalogue stays accurate.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I am a signed-in librarian viewing an existing book | I change its title, author, ISBN or total copies and save | the catalogue reflects the updated details |
| AC-021 | copies of a book are currently on loan | I reduce the total copies to fewer than the number currently on loan | the change is rejected with a message so that on-loan copies are never lost |

### US-009: Remove a book

**Priority:** medium

> As a librarian, I want to remove a book from the catalogue, so that books no longer held are not shown to members.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | I am a signed-in librarian viewing a book with no copies on loan | I remove it | the book no longer appears in the catalogue or search results |
| AC-023 | a book has one or more copies currently on loan | I try to remove it | removal is refused with a message until the loans are returned |

## EPIC-004: Catalogue Search & Availability

Members search the catalogue by title, author or ISBN and see how many copies of each book are available. When all copies are out the book shows as unavailable; there are no holds, reservations or waitlists.

### US-010: Search the catalogue

**Priority:** critical

> As a member, I want to search books by title, author or ISBN, so that I can find a book I want to borrow.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | I am a signed-in member on the catalogue search | I search by a title, author or ISBN term | I see the matching books with their details |
| AC-025 | my search term matches no books | I run the search | I see a clear no-results message rather than an error |

### US-011: See available copies

**Priority:** high

> As a member, I want to see how many copies of each book are available, so that I know whether I can borrow it now.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | a book has one or more copies not on loan | I view it in search results or its detail | I see the count of available copies and can borrow it |
| AC-027 | all copies of a book are currently on loan | I view the book | it shows as unavailable with 0 copies available and offers no hold, reservation or waitlist option |

## EPIC-005: Borrowing & Loans

Members borrow available books on 14-day loans, up to 3 at a time. A member who already holds 3 books, has an overdue loan, or has an outstanding fine is blocked from borrowing more until resolved. The 3-book limit and 14-day period are fixed, not configurable.

### US-012: Borrow an available book

**Priority:** critical

> As a member, I want to borrow an available book, so that I can read it and return it later.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | I am a signed-in member within the borrowing rules and a book has an available copy | I borrow it | a loan is created with a due date 14 days from today and the available copies count decreases by one |
| AC-029 | a book shows 0 copies available | I try to borrow it | the borrow is refused with a message that it is unavailable |
| AC-030 | the 14-day loan period is a fixed value | a loan is created | its term is always 14 days and cannot be changed per loan or configured by a librarian |

### US-013: Borrowing limits and blocks

**Priority:** high

> As a library, I want to block borrowing when a member holds 3 books, has an overdue loan, or has an outstanding fine, so that books circulate fairly and obligations are resolved.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | I already have 3 active loans | I try to borrow another book | the borrow is refused with a message that I have reached the 3-book limit |
| AC-032 | I have a loan that is past its due date | I try to borrow a book | the borrow is refused until the overdue loan is returned |
| AC-033 | I have an outstanding (unpaid, unwaived) fine | I try to borrow a book | the borrow is refused until the fine is resolved by a librarian |
| AC-034 | the 3-book limit is a fixed value | the limit is applied | it is always 3 and is not a librarian-configurable setting |

## EPIC-006: Member Dashboard

Members see their active loans, due dates and any outstanding fines on a dashboard.

### US-014: View active loans and due dates

**Priority:** high

> As a member, I want to see my active loans and their due dates, so that I know what I have borrowed and when to return it.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I am a signed-in member with active loans | I open my dashboard | I see each borrowed book with its due date |
| AC-036 | one of my loans is past its due date | I view my dashboard | that loan is clearly marked as overdue |
| AC-037 | I have no active loans | I open my dashboard | I see a message that I have no books on loan |

### US-015: See outstanding fines on the dashboard

**Priority:** medium

> As a member, I want to see any fines I owe, so that I know what I need to resolve to borrow again.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | I have one or more outstanding fines | I open my dashboard | I see the fine amounts in USD and the total outstanding |
| AC-039 | I have no fines | I open my dashboard | no outstanding fine is shown |

## EPIC-007: Returns & Fines

Members return books and see any resulting fine. Late returns incur a fixed fine of 0.50 USD per day, calculated on the day of return. Fines are tracked and displayed only; there is no online payment.

### US-016: Return a book

**Priority:** critical

> As a member, I want to return a book I borrowed, so that it becomes available again and my loan is closed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-040 | I have an active loan | I return the book | the loan is closed and the book's available copies count increases by one |
| AC-041 | I return a book on or before its due date | the return is processed | no fine is created and I see a confirmation |

### US-017: Late-return fine calculation

**Priority:** high

> As a member, I want to see any late fine when I return a book late, so that I know what I owe.

| ID | Given | When | Then |
|---|---|---|---|
| AC-042 | I return a book after its due date | the return is processed on that day | a fine of 0.50 USD for each day past the due date is calculated and recorded against my account |
| AC-043 | a late fine has just been calculated | the return confirmation is shown | I see the fine amount in USD and that it must be settled with a librarian, as there is no online payment |
| AC-044 | the fine rate is a fixed value | a late fine is calculated | it is always 0.50 USD per day and is not a librarian-configurable setting |

## EPIC-008: Fine Management by Librarian

Fines are display/track-only with no online payment. A librarian can mark an individual fine as paid or waived to resolve a member's outstanding balance.

### US-018: Mark a fine paid or waived

**Priority:** medium

> As a librarian, I want to mark a member's fine as paid or waived, so that the member's outstanding balance is cleared and they can borrow again.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | I am a signed-in librarian viewing a member's outstanding fine | I mark it paid or waived | the fine is no longer outstanding and the member's dashboard reflects the change |
| AC-046 | a member's only outstanding fine is marked paid or waived | the member next tries to borrow | the fine-related borrowing block no longer applies |
| AC-047 | I am viewing fines | I look for an online payment option | none is offered because fines are tracked and displayed only and settled offline |

## EPIC-009: Email Reminders & Overdue Notices

A daily scheduled job sends due-date reminders 2 days before a loan is due and overdue notices for past-due loans, via a transactional email service that requires an API key.

### US-019: Due-date reminder email

**Priority:** medium

> As a member, I want to receive an email reminder 2 days before a book is due, so that I can return it on time and avoid a fine.

| ID | Given | When | Then |
|---|---|---|---|
| AC-048 | I have an active loan due in exactly 2 days | the daily scheduled job runs | a reminder email is sent to my registered email with the book title and due date |
| AC-049 | the transactional email service API key is configured with a placeholder such as <your-email-api-key> | the job attempts to send email | email is sent through that service, and if the key is missing or invalid the failure is logged rather than silently lost |

### US-020: Overdue notice email

**Priority:** low

> As a member, I want to receive an email when my loan becomes overdue, so that I know to return the book and that a fine is accruing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-050 | I have a loan that is now past its due date | the daily scheduled job runs | an overdue notice email is sent to my registered email identifying the overdue book |
| AC-051 | the daily job has already processed a given day | it runs again the same day | members are not sent duplicate reminders or overdue notices for that day |

## EPIC-010: Librarian Overdue Report

Librarians view a report of overdue books to follow up with members.

### US-021: View overdue books report

**Priority:** medium

> As a librarian, I want to see a report of all overdue loans, so that I can follow up with members who have not returned books.

| ID | Given | When | Then |
|---|---|---|---|
| AC-052 | there are loans past their due date | I open the overdue report | I see each overdue loan with the book, the member and how many days it is overdue |
| AC-053 | there are no overdue loans | I open the overdue report | I see a message that no books are currently overdue |

## EPIC-011: Responsive Web Platform

The product is delivered as a single responsive web application usable on phone and desktop browsers; there is no native mobile app.

### US-022: Responsive use on phone and desktop

**Priority:** medium

> As a user, I want the app to work well on both phone and desktop browsers, so that I can use it from whatever device I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-054 | I open the app in a mobile browser | I navigate the catalogue, dashboard and forms | the layout adapts to the small screen and all actions are usable |
| AC-055 | I open the app in a desktop browser | I use the same features | the layout adapts to the larger screen and all actions are usable |
| AC-056 | I want to use the product | I look for a native mobile app | none is required because the single responsive web app serves both phone and desktop |
<!-- sdlc:auto:end epics -->
