<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because Builds the responsive catalogue search, member dashboard and librarian forms as a single SPA served from CloudFront, reading the API base URL from VITE_API_BASE_URL and sending a Bearer token on every call.

## Consequences

A client-rendered SPA on a separate origin means auth is a Bearer token rather than cookies; adequate and simpler for a small two-role library.
<!-- sdlc:auto:end adr -->