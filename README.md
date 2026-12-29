# Ticket Desk QA

A local ticket-management application and automated test suite for sign-in, access control and support-ticket workflows.

[Try the browser simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/ticket-desk.html?mode=try) · [Verification](docs/VERIFICATION.md) · [Test plan](docs/test-plan.md)

## What it demonstrates

- Playwright API and browser testing for authentication, ownership, CSRF and validation.
- Isolated test state and sanitized diagnostic reports.
- CI verification with locked dependencies and pinned actions.

## Engineering evidence

The predecessor project passed **32/32 API/Chromium tests locally** without skips or retries. This standalone portfolio copy independently passed GitHub Actions run **Ticket Desk QA #1** at commit `40b82ab` on October 29, 2026. Its local application tests were not rerun. Evidence and limitations are documented in [VERIFICATION.md](docs/VERIFICATION.md).

**Stack:** TypeScript · Node.js 24 · Express · Zod · Playwright · GitHub Actions.

## Run locally

Requires Node.js 24.x and Windows PowerShell. Run `npm.cmd ci --ignore-scripts` and `npm.cmd start`, then open the printed localhost address with `/login`.

[Setup and testing](docs/TESTING.md) · [Engineering reference](ENGINEERING_REFERENCE.md)

## Scope and license

Synthetic localhost demo; memory-only data and sessions. No production authentication guarantee, security certification or accessibility certification. Developed with AI assistance. [MIT license](LICENSE) · [Attribution](docs/LICENSING.md) · [Third-party notices](docs/THIRD-PARTY-NOTICES.txt).
