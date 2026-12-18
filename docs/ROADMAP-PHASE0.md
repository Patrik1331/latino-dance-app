# Roadmap - Phase 0 (v0.0.0): Skeleton

Goal: a repository where every later feature can be built, tested and reviewed the same way.

## Issues

| Issue | Branch | Depends on | Content |
| --- | --- | --- | --- |
| #1 Bootstrap repo | `feature/boot` | - | Layout, README, CLAUDE.md, docs, PR and issue templates |
| #2 API skeleton | `feature/be` | #1 | Express + TS + Drizzle + PostgreSQL, health endpoint, Dockerfile, Vitest |
| #3 Frontend skeleton | `feature/fe` | #1 | Angular standalone, design tokens from the artifact, API client, nginx image |
| #4 DEV + E2E stacks | `feature/docker` | #2, #3 | Compose files, `scripts/e2e-fresh.sh`, Playwright desktop + mobile |
| #5 CI gates | `feature/ci` | #2, #3 | Tests, type checks, gitleaks, Semgrep, Trivy, Dependabot |
| #31 Data model design | `feature/datamodel` | #1 | Full ERD for all phases in `docs/DATA-MODEL.md`, approved before #6 |
| #30 Shared PostgreSQL design | `feature/shareddb` | #1 | One database + role per app on the CRM's PostgreSQL in PROD, clean own DB in DEV/E2E, `docs/PROD-SHARED-POSTGRES.md` guide |
| #32 Phase 0 security audit | `feature/audit-phase0` | all above | Threat model, ASVS checklist, CI gates proven, repo settings |

#2, #3, #30 and #31 run in parallel once #1 is merged. #32 (Phase 0 security audit) runs last. #4 and #5 run in parallel once #2 and #3 are merged.

## Decisions
- Stack mirrors personal-crm: Angular, Node 24 + Express, PostgreSQL, Drizzle, Docker, Vitest, Playwright.
- The frontend is hosted on Cloudflare Pages; the API runs on the existing droplet.
- PROD uses its own database and role inside the CRM's existing PostgreSQL container; DEV and E2E get their own clean PostgreSQL container.

## Done when
- All issues merged, including the security audit #32, to `develop` after manual testing.
- End-of-phase cycle passed, `develop` merged to `main`, tagged `v0.0.0`.
