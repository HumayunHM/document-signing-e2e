# Playwright standards

How tests are designed, written and trusted in this repo. Read this before planning or writing any test.

**Priorities, in order**
1. Every assertion proves behaviour, the way a careful manual check would.
2. Adding or changing a test is quick and touches one obvious place.
3. Locators are solid.

## 1. Test the behaviour, not the click

Write the manual check first: steps and expected results. The test must verify every expected result.

A test that changes data follows this pattern:
1. Act through the UI, as a user would.
2. Check the result the user sees, with exact values.
3. Confirm the data was really saved, by reading it through the API or reloading the page.

Where a mistake costs money or data, check through the API as well as on the page.

| Weak | Strong |
|---|---|
| A success message is visible | The record is in the list with the exact values entered |
| The list isn't empty | The list has exactly the expected rows |
| Clicked Save with no error | The change is still there after a reload |
| The page says "not allowed" | The server refused the request and the data is unchanged |

- One behaviour per test. The title reads like the manual check.
- Every `expect` has a message a non-technical reader understands.
- Use `test.step` to name each phase, so the report reads like a checklist.
- Never use an assertion that can't fail.

## 2. Prove every test can fail

A new test isn't finished until it has been seen failing for the right reason. Break the feature once, for example by changing a response with `page.route`, and record what was broken in `docs/coverage.md`.

`npm run prove` repeats this for every critical flow: it breaks the feature on purpose and shows the test failing.

## 3. Locators

Order of preference:
1. `getByRole` with a name
2. `getByLabel`
3. `getByTestId`
4. `getByText`, only for content being checked
5. CSS as a last resort, with a comment saying why

- No XPath. No `nth()` or `first()` unless scoped to a unique parent.
- When a page repeats the same button, find the row by something unique and look inside it. Otherwise the test can pass on the wrong row.
- Check that an element is visible, not only that it exists. Hidden elements can still be in the page.
- Locators live in screen files, never in tests.

## 4. Waiting

- Wait for a state, never for a time. `waitForTimeout` is banned.
- Use Playwright's own waiting assertions, and `expect.poll` for background work.
- For messages that disappear quickly, start watching before the click.
- Never use `force: true` to get past a problem. Find out what is blocking the click.

## 5. Structure

```
playwright.config.ts            one config
src/config/env.ts               checks settings, refuses unsafe targets
src/screens/<name>.screen.ts    locators and small actions for one screen
src/api/<name>.api.ts           sets up data and verifies results
src/data/factories.ts           test data with unique names
src/fixtures/index.ts           shared setup, clean-up and error capture
tests/<product-area>/*.spec.ts  grouped by product area, not test type
docs/coverage.md                flow, risk, test, how it was proved to fail
```

| What changed | The one place to edit |
|---|---|
| A button moved or was renamed | Its screen file |
| An API field changed | Its API file |
| A business rule changed | The test and the factory defaults |

- TypeScript in strict mode.
- Small helpers with one job each. Plain functions, no deep class inheritance.
- Each file opens with two short comment lines: what it does and any key limit.

## 6. Safe targets

- Refuse any address that isn't local unless it is explicitly allowed. A few lines in `env.ts` are enough.
- Stop at once with a clear message if a required setting or user is missing. Never skip tests silently, because the run then looks green with less coverage.

## 7. Test data

- Every test creates its own data with unique names and never depends on another test.
- Set up data through the API. Use the UI only for the behaviour being tested.
- A shared fixture tracks what each test creates and deletes it through the API afterwards.
- Keep test files small, with known contents, so tests can check exact numbers. Note where each one came from.

## 8. Users and login

- Give each role a clear name, such as owner, member and outsider.
- Log in once per role in a setup step and reuse the saved session.
- Tests about login always use the real login form.
- For two users in one test, use two separate browser contexts and confirm they really are different users.
- Test email flows against a real local inbox, with a unique address per run.
- Tests that change a password use a throwaway account.

## 9. Permission tests

1. Set up data as a user who is allowed to.
2. Try the action as a user who isn't, through the page and by direct request.
3. Check the server refused it.
4. Check the data is unchanged.

A hidden button proves nothing by itself. The server has to say no.

## 10. Unpredictable services

- Control slow, paid or random services, such as AI features, with `page.route` or `page.routeWebSocket`. The app's own code still runs, but the answer is known.
- Keep any test that uses the real service separate and clearly named.
- Never fake the thing being tested.

## 11. Catching what no test looks for

One shared fixture records console errors, page crashes and failed requests in every test, and attaches them to the report. Known harmless noise goes on a short list with a reason for each entry.

## 12. Failures

Find the cause before changing anything:
- **Real bug:** report it with evidence. The test stays as it is.
- **Intended change:** update the test in the same pull request, after approval.
- **Faulty test:** fix the test and say what was wrong with it.

Never weaken an assertion, skip a test or add a retry to get a pass.

## 13. Running and reporting

- Tests run in parallel, because each one owns its data.
- One retry on GitHub. A test that passes only on retry is reported as flaky, not as a pass.
- Keep a trace on the first retry and a video on failure.
- Pin the versions of the app, Playwright and its browser.
- Tag tests `@critical` (every pull request, under 5 minutes), `@regression` (nightly) or `@quarantine` (doesn't block, has an owner and a review date).
- Publish the HTML report so anyone can read it.
- Send a Slack or Discord alert only after the retry confirms the failure.

## 14. Secrets

- Settings come from environment variables. `.env.example` lists every name with a blank value.
- No passwords, keys or tokens in code, logs, error messages or screenshots.
- Traces and videos can contain session data. Publish them only for throwaway environments.

## 15. Deliberately left out

These suit very large systems and slow a small team down. Don't add them without asking:
- Video and trace for every passing test
- Zero retries, or running everything one test at a time
- Several configs for different suites
- Checks that evidence reached a test management tool
- Checks that the deployed version didn't change during a run
- Unit tests for the pipeline scripts
- Archiving test data, or reading back every clean-up to prove it worked
- Custom login code that bypasses Playwright's saved sessions
- Run logs and coverage files for each batch of work

## A test is done when

- [ ] The title and steps read like the manual check
- [ ] Every expected result is checked with exact values
- [ ] Saved data is confirmed
- [ ] It has been seen failing for the right reason
- [ ] It passes three times in a row
- [ ] It cleans up what it created
