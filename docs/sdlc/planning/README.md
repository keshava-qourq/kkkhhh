# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Member Accounts & Authentication: members self-register and sign in with email and password; passwords are hashed and sessions end on sign-out or deactivation.

Goal: members self-register and sign in with email and password. Passwords are stored hashed and sessions are managed securely so that access ends when a member signs out or their account is deactivated.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Librarian Roles & Account Management: a seeded first librarian exists at setup; librarians can grant the role to others (never self-granted); librarian features are restricted.

Goal: a first librarian is seeded at setup. Librarians can grant the librarian role to existing users; the role is never self-granted. Only librarians can reach librarian features.

**Related:** US-004, US-005, US-006

### EPIC-003 · approved · source: planning:EPIC-003

Book Catalogue Management: librarians add, edit and remove books manually, entering title, author, ISBN and total copies; no bulk import or external lookup.

Goal: librarians maintain the catalogue by adding, editing and removing books manually with title, author, ISBN and total copies. There is no bulk import or external ISBN/catalogue lookup.

**Related:** US-007, US-008, US-009

### EPIC-004 · approved · source: planning:EPIC-004

Catalogue Search & Availability: members search by title/author/ISBN and see per-book copy availability; no holds/reservations/waitlists.

Goal: members search the catalogue by title, author or ISBN and see how many copies of each book are available. When all copies are out the book shows as unavailable; there are no holds, reservations or waitlists.

**Related:** US-010, US-011

### EPIC-005 · approved · source: planning:EPIC-005

Borrowing & Loans: members borrow up to 3 books on fixed 14-day loans; blocked if at the limit, overdue, or carrying an unresolved fine.

Goal: members borrow available books on 14-day loans, up to 3 at a time. A member who already holds 3 books, has an overdue loan, or has an outstanding fine is blocked from borrowing more until resolved. The 3-book limit and 14-day period are fixed, not configurable.

**Related:** US-012, US-013

### EPIC-006 · approved · source: planning:EPIC-006

Member Dashboard: members see their active loans, due dates and any outstanding fines in one place.

Goal: members see their active loans, due dates and any outstanding fines on a dashboard.

**Related:** US-014, US-015

### EPIC-007 · approved · source: planning:EPIC-007

Returns & Fines: members return books and see any resulting late fine (0.50 USD/day), tracked and displayed only, no online payment.

Goal: members return books and see any resulting fine. Late returns incur a fixed fine of 0.50 USD per day, calculated on the day of return. Fines are tracked and displayed only; there is no online payment.

**Related:** US-016, US-017

### EPIC-008 · approved · source: planning:EPIC-008

Fine Management by Librarian: a librarian can mark a fine paid or waived to clear a member's outstanding balance offline.

Goal: fines are display/track-only with no online payment. A librarian can mark an individual fine as paid or waived to resolve a member's outstanding balance.

**Related:** US-018

### EPIC-009 · approved · source: planning:EPIC-009

Email Reminders & Overdue Notices: a daily job sends due-date reminders and overdue notices via a transactional email service.

Goal: a daily scheduled job sends due-date reminders 2 days before a loan is due and overdue notices for past-due loans, via a transactional email service that requires an API key.

**Related:** US-019, US-020

### EPIC-010 · approved · source: planning:EPIC-010

Librarian Overdue Report: librarians view a report of overdue books to follow up with members.

Goal: librarians view a report of overdue books to follow up with members who have not returned books.

**Related:** US-021

### EPIC-011 · approved · source: planning:EPIC-011

Responsive Web Platform: the product is delivered as a single responsive web app for phone and desktop, with no native mobile app.

Goal: the product is delivered as a single responsive web application usable on phone and desktop browsers; there is no native mobile app.

**Related:** US-022
<!-- sdlc:auto:end narrative -->
