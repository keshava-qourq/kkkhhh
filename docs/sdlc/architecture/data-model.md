# Data Model

<!-- sdlc:auto:start entities -->
### members

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext | False | — | False |
| password_hash | text | False | — | False |
| is_librarian | boolean | False | — | False |
| is_active | boolean | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| token | text | True | — | False |
| member_id | uuid | False | members.id | False |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### books

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| title | text | False | — | False |
| author | text | False | — | False |
| isbn | text | False | — | False |
| total_copies | integer | False | — | False |
| created_at | timestamptz | False | — | False |

### loans

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| book_id | uuid | False | books.id | False |
| member_id | uuid | False | members.id | False |
| borrowed_on | date | False | — | False |
| due_date | date | False | — | False |
| returned_on | date | False | — | True |
| status | text | False | — | False |

### fines

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| member_id | uuid | False | members.id | False |
| loan_id | uuid | False | loans.id | False |
| amount_usd | numeric(6,2) | False | — | False |
| status | text | False | — | False |
| created_at | timestamptz | False | — | False |
| resolved_at | timestamptz | False | — | True |

### notice_log

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| loan_id | uuid | False | loans.id | False |
| notice_type | text | False | — | False |
| sent_for_day | date | False | — | False |
| send_status | text | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| members | sessions | one-to-many |
| members | loans | one-to-many |
| members | fines | one-to-many |
| books | loans | one-to-many |
| loans | fines | one-to-many |
| loans | notice_log | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  members {
    uuid id PK
    citext email
    text password_hash
    boolean is_librarian
    boolean is_active
    timestamptz created_at
  }
  sessions {
    text token PK
    uuid member_id FK
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  books {
    uuid id PK
    text title
    text author
    text isbn
    integer total_copies
    timestamptz created_at
  }
  loans {
    uuid id PK
    uuid book_id FK
    uuid member_id FK
    date borrowed_on
    date due_date
    date returned_on
    text status
  }
  fines {
    uuid id PK
    uuid member_id FK
    uuid loan_id FK
    numeric_6_2_ amount_usd
    text status
    timestamptz created_at
    timestamptz resolved_at
  }
  notice_log {
    uuid id PK
    uuid loan_id FK
    text notice_type
    date sent_for_day
    text send_status
    timestamptz created_at
  }
  members ||--o{ sessions : "one-to-many"
  members ||--o{ loans : "one-to-many"
  members ||--o{ fines : "one-to-many"
  books ||--o{ loans : "one-to-many"
  loans ||--o{ fines : "one-to-many"
  loans ||--o{ notice_log : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
