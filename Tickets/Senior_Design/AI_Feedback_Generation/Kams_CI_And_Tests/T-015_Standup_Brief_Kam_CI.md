# T-015 Standup Brief: Kam, the dashboard's first CI pipeline

Kam sets up the coaching dashboard's first automatic test run on GitHub, so every pull request shows a green check or a red X before it can merge.

---

## The big picture

- **A test** is code that runs your code with a known input and checks the output. It says *pass* or *fail*.
- **CI** (Continuous Integration) is a robot, GitHub Actions, that runs the tests on a fresh machine for every PR. If they fail, the PR shows red, so broken code doesn't reach `main`.

Today the coaching dashboard has **no CI at all**: no `.github/workflows/` folder. "Tests pass before merging" is on the honor system, and five people are about to work in the same repo.

| Phase | What | Output |
|-------|------|--------|
| P0 | Learn the loop | Kam can explain a test and CI in their own words |
| P1 | First unit test | A passing test, then one broken on purpose |
| P2 | First CI workflow | A green check on GitHub, then a red one |
| P3 | Grow it a little | Lint + more tests in CI |
| P4 | Make it the rule | A red PR can't merge into `main` |

---

## Why we follow Carlos's setup

- Carlos's branch already has **103 server tests** in `server/tests/` using **Node's built-in test runner** (`node:test` and `node:assert/strict`). No extra test library is needed.
- **They all pass with no Firebase login and no network** (checked 2026-10-26), so CI runs real tests from day one, not only Kam's.
- It already has a health route (`/healthz` in `server/app.js`), so there's no need to add one.
- The old frontend tests in `src/__tests__/` sign in to the **live** Firebase project and can't fail, so CI doesn't start with them.

---

## P0: Learn the loop (no code)

**Goal:** understand what a test and CI are before writing one.

- Clone the repo on `dashboard-dev-data-switch`, run `npm ci`, then run Carlos's tests: `node --test "server/tests/*.test.*"`. Expect 103 passing.
- Read one small test file, like `server/tests/dateRangeCache.test.mjs`.
- Read the Node test runner docs (`node:test`) and GitHub's "Understanding GitHub Actions".

**Why:** Kam is new to testing. Seeing a real test in this repo first makes P1 make sense.

**Done when:** Kam can explain both in two sentences (written in the P1 PR).

---

## P1: Your first unit test

**Goal:** one small test that passes, and that Kam has seen fail.

- Test `id()` in `server/http/validation.js`. It checks that an id is valid: not empty, no spaces around it, no `/`, not too long.
- That's an easy first target: a plain function, input in, answer out, nothing to fake. For example, `id("abc")` returns `"abc"`, and `id("")` throws a 400 error.
- **Break it on purpose:** change the function, watch the test fail, read the error, and fix it.
- Add a `test:server` script to `package.json` so one command runs Carlos's tests and Kam's together.

**Why:**
- A test you've never seen fail might not be checking anything.
- `id()` guards every route, Henry's new ones included, so this test protects real code.

**Done when:** `npm run test:server` passes (103 + Kam's), and Kam has seen it fail once.

---

## P2: Your first CI workflow

**Goal:** GitHub runs the tests on every PR.

- Add `.github/workflows/ci.yml`: on every pull request and every push to `main`, check out the code, set up **Node 22**, install, and run `npm run test:server`. Node 22 is needed because the test-file pattern doesn't work on Node 20.
- A comment above every step says what it does, in Kam's own words.
- Push a commit that breaks the test, watch the check go **red**, screenshot it, and revert.

**Why:** this is the actual safety net. From here on, nobody's PR can hide a broken test.

**Done when:** the PR shows a green check, and the red screenshot is in the PR description.

---

## P3: Grow it a little

**Goal:** CI checks a bit more.

- Run `npm run lint` locally first. If it passes, add it as a CI step before the tests. If it fails on other people's code, Kam doesn't fix it here; Kam lists the errors in the PR and asks Matthew whether to add lint now or later.
- Add 1-2 more small, pure-function tests (for example `string()` in `validation.js`, or `readConfig()`).
- Add a short "Running tests" section to the README, with the Actions badge.

**Why:** lint catches mistakes before review, and the README tells the team how to run the same checks locally.

**Done when:** CI runs lint (or the PR explains why not yet) and the tests, and it's green.

---

## P4: Make it the rule

**Goal:** a failing PR can't be merged.

- The **repo admin** turns on branch protection for `main`, requiring the CI check. Matthew has write access but isn't an admin, so Matthew asks the admin after the first green run.
- Prove it: open a test PR with a failing test and check that Merge is blocked.
- Kam writes a short write-up: what Kam built, what they learned, and what they'd test next.

**Why:** without this, CI is only advice. With it, it's a rule.

**Done when:** a red PR can't merge into `main`.

---

## How it connects to the other tickets

```
Kam (T-015)    ->  the test runner + CI
Haley (T-014)  ->  later: tests for Haley's coachInsights module
Henry (T-017)  ->  later: tests for Henry's data-quality check (one per edge case)
```

Haley and Henry **don't write tests**. That's Kam's area, and Kam's CI is what will run those tests.

## What Kam does NOT do

- Live Firebase, the emulator, or network calls in tests
- Deployment: the team deploys to its own servers at the end of the semester
- Fixing the old frontend login tests (a good second ticket later)

## Blockers today

- **None to start.** Base branch: `dashboard-dev-data-switch` (Carlos's PR #52), or `main` once it merges.
- P4 needs the repo admin.

---

## Related Notes

- [[T-015_Dashboard_CI_Pipeline]]
- [[T-014_Standup_Brief_Haley_Schema]]
- [[T-017_Standup_Brief_Henry_Athlete_Info]]
