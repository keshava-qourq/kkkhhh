<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Holds all lending rules (3-book limit, 14-day loans, 0.50 USD/day fines, blocks, role grants, seeding), password hashing and opaque-token sessions, plus the daily email job in one Python codebase.

## Consequences

No built-in admin or ORM; pairs with SQLAlchemy and Alembic from the scaffold, which is fine at this scale.
<!-- sdlc:auto:end adr -->