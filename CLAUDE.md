# Project
Public Playwright + TypeScript suite testing our own copy of Documenso.
The flows to automate are not decided yet. I decide them.

# Standards
Read docs/playwright-standards.md before planning, writing, changing or reviewing any test, and follow it.
If a standard doesn't fit a case, say so and ask me. Don't quietly ignore it.

# Rules
- When a test fails, find the cause before editing anything: a real bug, an intended change or a faulty test.
- Never weaken an assertion, skip a test or add a retry to get a pass.

# Boundaries
- Only automate against our own copy of the app, never documenso.com.
- This repo is public: no secrets, employer code or client names.

# App notes
- Documenso starts without a signing certificate, but signing documents then fails.

# Commands
- Start the app and wait until it's ready: `docker compose up -d --wait` (app on localhost:3000, email inbox on localhost:8025)
- Stop it and keep the data: `docker compose down`
- Delete all local data: `docker compose down -v`

# Lessons
(One line each, added only after I approve it)
