# Latino Dance App - CLAUDE.md

Rules for anyone (human or Claude) working in this repository. The process follows the
owner's personal-crm lifecycle.

## Language
- Conversation with the owner: the owner's language. Code, comments, docs, commits: English.

## Owner notes
- Every note the owner gives about a task goes into that GitHub issue: as a comment marked
  **Owner note (date)**, or by adjusting the description. Notes about future tasks are added the same way.

## Branches
- `main`: releases only, tagged `v0.N.0` (Phase N).
- `develop`: integration. Features merge here first.
- `feature/<key>`: one branch per issue, created from `develop`. The key is in the issue's Branch section.
- `hotfix/*`: emergency fixes from `main`.
- Never commit directly to `develop` or `main` (the very first initial commit is the only exception).
- Push every commit right away.

## Commits
`<type>(<scope>): <description> (#N)`
- Types: feat, fix, refactor, style, docs, test, chore, security
- Scopes: repo, backend, frontend, db, api, auth, admin, user, scanner, scanner-api, docker, ci, infra, security
- Use `Refs #N` in commit bodies. `Closes #N` goes only in the PR body.

## Issue cycle (one issue at a time per branch)
1. Plan lives in the issue (Goal, Scope, Acceptance criteria, Tests, Depends on, Branch).
   Larger work also gets `docs/ROADMAP-*.md`, shown to the owner before it is committed.
2. Create the branch `feature/<key>` from `develop` (a worktree is fine).
3. Implement and write the tests for this issue. Unit tests may run any time.
4. **Gate 1:** the owner approves the code output before tests run against a deployed environment (DEV or E2E).
5. Run the full test suite against the approved environment. All must pass.
6. **Gate 2:** the owner tests by hand on the E2E stack. Changes requested -> back to step 3.
7. Open the PR into `develop` with the manual test checklist. Assign the owner.
8. **Gate 3:** the owner reviews and merges. Then delete the branch; leftover uncommitted changes are never committed without approval.

Nothing is deployed or merged into `develop` without the owner's manual test and approval.
When several issues of one wave are ready and don't overlap, the owner may test them together on one E2E build
(each keeps its own branch and PR).

## End of phase
1. Rebuild the E2E stack; owner approves visually.
2. UX critic review (WCAG 2.1 AA, axe, Lighthouse, mobile 360 px and 390 px). Fixes only with approval.
3. Full unit + E2E run.
4. The phase's security audit issue: threat model update, OWASP ASVS checklist, scanner triage,
   ZAP baseline. No open high or critical findings.
5. Update README, docs and `package.json` versions.
6. PR `develop` -> `main`, tag `v0.N.0` after approval.

## Pull requests
- Body starts with the attribution lines, links the issue, and has a **Manual test checklist**:
  environment + URL, then per feature: where to go, what to do, what to expect, as checkboxes.
  Security changes list the attack input to try and the expected "no exploit" result.
- Same milestone and labels as the issue.

## Tests
- Every issue ships with tests. Backend and frontend: Vitest. End-to-end: Playwright,
  desktop and mobile projects.
- Tests are additive: never remove or reshape an existing step to make a test pass; fix the cause.
- Use retrying Playwright assertions (`expect(locator).toHaveText(...)`), not one-shot text reads.

## Security (every feature)
- Validate every input with Zod; reject unknown fields.
- Parameterized queries only (Drizzle); never build SQL from strings.
- No secrets, tokens or personal data in code, logs, URLs or API responses.
- Rate limit every endpoint; stricter on auth and scanner routes.
- Strip HTML from text inputs.
- Role checks on the server for every admin, redactor and user action.
- `.env` files are never committed; `.env.example` files are.
- Config comes from `.env` files and compose files, never from OS environment variables set by hand.

## Data model
- `docs/DATA-MODEL.md` is the source of truth for every table. Change it in the same PR as the migration.
- Parallel branches: before opening a PR, rebase on `develop` and renumber a new migration if another
  branch merged one with the same number first.

## Data safety
- Never delete database data or volumes outside DEV/E2E. PROD is never torn down.
- Schema changes ship as new Drizzle migrations; migrations run on boot.
- The original "Latin Dance Events" artifact is not changed until the owner approves go-live.

## Code style
- TypeScript strict, `const` by default, `async/await`.
- Comments explain why and describe current behavior, never change history.
- No component over 500 lines; extract sub-components.
- Mobile first: design for 360 px, then widen.
