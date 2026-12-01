<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-01

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- Google Cloud

## Decision Outcome

Chosen option: AWS, because Runs the always-on API (App Runner), the PostgreSQL database (RDS) and the once-a-day job (EventBridge Scheduler), with the SPA on S3+CloudFront, all reachable from any browser.

## Consequences

More moving parts than a single PaaS, but each piece is small and widely supported by typical IT staff.
<!-- sdlc:auto:end adr -->