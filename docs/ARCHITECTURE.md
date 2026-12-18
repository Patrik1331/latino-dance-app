# Architecture

## Components

| Component | Responsibility |
| --- | --- |
| Frontend (Angular) | Public agenda, filters, calendar, month rail; user, redactor and admin pages |
| API (Express) | Public events API, auth, user marks and bookmarks, admin and redactor actions, scanner API |
| PostgreSQL | Events, organizers, brands, venues, users, marks, sources, scanner keys, audit log |
| Scanner (PC) | Windows Task Scheduler -> script -> `claude -p` with Playwright MCP -> scanner API |
| Cloudflare | Pages for the frontend, DNS, WAF and edge rate limits for the API |

## Roles

| Role | Can do |
| --- | --- |
| Visitor | Browse, filter, open events |
| User | Going / not going, bookmarks, own list |
| Redactor | Create and edit events of one organizer (an organizer can own several brands) |
| Admin | Everything, incl. approving scanner suggestions and managing scanner keys |

## Scanner API

| Endpoint | Purpose | Limit per key |
| --- | --- | --- |
| `GET /api/scanner/sources` | Pages and allowed domains to scan | 6 calls/day |
| `GET /api/scanner/events` | Known events (next 120 days, max 500) for duplicate checks | 6 calls/day |
| `POST /api/scanner/events` | Submit up to 30 events / 200 KB into the approval queue | 3 calls/day, 15/week |

Protection: Cloudflare WAF + edge rate limit, hashed revocable scanner keys, HMAC-signed
requests with a 5-minute window and replay protection, strict schemas, domain allowlist for
URLs, audit log with alerts. Submitted events are never published without admin approval.

## Environments

| Environment | Where | Deployed when |
| --- | --- | --- |
| DEV | Local Docker | Any time while building |
| E2E | Local Docker, disposable | After Gate 1; owner's manual test (Gate 2) happens here |
| PROD | DigitalOcean droplet + Cloudflare | Tag on `main` + approval in the GitHub `production` environment |
