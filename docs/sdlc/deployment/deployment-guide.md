# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Hosting | Amazon S3 + CloudFront | Static React 19 build (Vite) | CDN edge, static | dev |
| Lending API | AWS App Runner | FastAPI 0.115 on Python 3.12 (container) | 1 small always-on instance | dev |
| Daily Reminder Job | Amazon EventBridge Scheduler + App Runner job trigger | FastAPI 0.115 Python job (APScheduler-driven entrypoint) | Once per day | dev |
| Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | 1 small instance, encryption at rest and automated backups | dev |
| Email | SendGrid | SaaS transactional email | Managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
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
<!-- sdlc:auto:end topology -->
