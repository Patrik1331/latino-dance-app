# Latino Dance App

A calendar of Latin dance events (salsa, bachata, kizomba, zouk) for the dance community.
Dancers browse and filter events, sign in to mark which ones they go to and bookmark them.
Organizers' redactors keep their own events up to date, and a scheduled Claude scanner
finds new events on Facebook, Instagram and organizer websites and puts them in an
approval queue for the admin.

> Status: Phase 0 (project skeleton). See the roadmap epic issue for the full plan.

## How it fits together

| Part | Tech | Runs on |
| --- | --- | --- |
| `frontend/` | Angular (standalone components, mobile first) | Cloudflare Pages |
| `backend/` | Node.js + Express + TypeScript, Drizzle ORM | Docker on a DigitalOcean droplet, behind Cloudflare |
| Database | PostgreSQL | PROD: own database in the CRM's PostgreSQL container; DEV/E2E: own container |
| `scanner/` | Claude Code CLI + Playwright MCP, run by Windows Task Scheduler | The admin's PC |
| `e2e/` | Playwright end-to-end tests (desktop and mobile) | Local Docker E2E stack, CI |
| `docker/` | Compose files for DEV and E2E stacks | Local |

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Getting started

The DEV and E2E stacks arrive with the Docker issue in Phase 0. Until then the repository
holds only docs and templates.

## How work flows

Every change starts as a GitHub issue with a plan, is built on its own `feature/*` branch
off `develop`, ships with tests, and is tested by hand by the admin before it merges.
The full process is in [CLAUDE.md](CLAUDE.md).

## Roadmap

| Phase | Version | Content |
| --- | --- | --- |
| 0 | v0.0.0 | Skeleton: repo, API, frontend, Docker, CI |
| 1 | v0.1.0 | Public agenda, mobile layout, import from the original artifact |
| 2 | v0.2.0 | Admin and redactor sign-in, organizers, redactors, app settings |
| 3 | v0.3.0 | Scanner API with keys, signed requests and approval queue |
| 4 | v0.4.0 | Scanner on the admin's PC |
| 5 | v0.5.0 | Production on DigitalOcean + Cloudflare |
| 6 | v0.6.0 | Dancer accounts, going / not going, bookmarks, email via Resend |

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md). The code is public: anyone may read it, learn from it
and use it for noncommercial purposes. Commercial use needs a separate license from the copyright
holder. Every package in this repository (`backend/`, `frontend/`, `scanner/`, `e2e/`) uses the
same license (`"license": "PolyForm-Noncommercial-1.0.0"` in each `package.json`).

Third-party dependencies keep their own licenses. Only dependencies with permissive licenses
(MIT, Apache-2.0, BSD, ISC, PostgreSQL and similar) are allowed; CI blocks copyleft licenses such as GPL.
