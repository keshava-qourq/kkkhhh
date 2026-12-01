<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQLite

## Decision Outcome

Chosen option: PostgreSQL 16, because Enforces the relational integrity between members, books, loans and fines, and reliably derives available copies so a copy is never lent twice; case-insensitive citext gives unique emails and simple ILIKE covers title/author/ISBN search.

## Consequences

Needs a managed instance (RDS) rather than a file DB, but gives accurate counts, backups and encryption at rest for a few hundred members.
<!-- sdlc:auto:end adr -->