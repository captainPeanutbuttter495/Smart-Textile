---
id: T-021-P1
title: "Coaching Dashboard: tests for Haley's save/read module (CoachInsights)"
area: Coaching Dashboard / Testing
priority: High
status: Draft (starts when PR #67 is merged with Haley's review fixes)
assignee: Kam (QA/Testing), with Matthew
github_issue: —
created: 2026-11-25
updated: 2026-11-25
---

# T-021 P1: Tests for Haley's save/read module

This is phase 1 of [[T-021_Kam_AI_Feature_Tests]], written out in full now that Haley's module has been reviewed.

## User story

> When anyone changes the code that saves a coach's AI insight, and the change would save a broken insight or lose a saved one, the "Server tests" check turns red before the change is merged.

## What you're testing

Haley's PR #67 adds one file: `server/integrations/firebase/coachInsights.js`. It gives the server three functions.

| Function | What it does |
|---|---|
| `toCoachInsightDoc(input)` | Checks the insight's shape and builds the document. It **throws** on a bad shape |
| `saveCoachInsight(athleteUid, windowEnd, input)` | Builds the document and saves it at `Users/{athleteUid}/CoachInsights/{windowEnd}` |
| `getCoachInsight(athleteUid, windowEnd)` | Returns the saved document, or `null` if there isn't one |

An insight is either **generated** (Claude wrote it) or **blocked** (not enough data, so Claude was never called). The rules are in `docs/backend/coach-insights-schema.md` on `main`. Read sections 2, 3 and 4 before you start.

## Before you start

- [ ] Wait until PR #67 is merged. Matthew will tell you. Haley is making three small fixes first, and two of your tests check those fixes.
- [ ] Pull `main` and create `feature/coach-insights-tests`.
- [ ] Run `npm run test:server` and check it's green before you add anything.

## Setup: one new file

Create `server/tests/coachInsights.test.cjs`. Start it with the fake database and two good inputs. Every test then changes one thing in a good input.

```js
const { test } = require("node:test");
const assert = require("node:assert/strict");
const { createFirebaseCoachInsights } = require("../integrations/firebase/coachInsights");

// A pretend Firestore that keeps documents in a Map, keyed by their path.
function fakeDb() {
  const docs = new Map();
  const ref = (path) => ({
    collection: (name) => ({ doc: (id) => ref(`${path}/${name}/${id}`) }),
    set: async (data) => { docs.set(path, data); },
    get: async () => ({ exists: docs.has(path), data: () => docs.get(path) }),
  });
  return { collection: (name) => ({ doc: (id) => ref(`${name}/${id}`) }), docs };
}
const FieldValue = { serverTimestamp: () => "SERVER_TIME" };

function setup() {
  const db = fakeDb();
  return { db, insights: createFirebaseCoachInsights({ db, FieldValue }) };
}

const days = ["22", "23", "24", "25", "26", "27", "28"].map((d) => ({
  date: `2026-10-${d}`,
  syncedAt: "2026-10-29T08:00:00Z",
}));

function goodGenerated() {
  return {
    status: "generated", level: "ok", usableDays: 7, totalDays: 7,
    windowStart: "2026-10-22", windowEnd: "2026-10-28",
    reasons: [], warnings: [], daysUsed: days,
    performanceSummary: "Steady week.", keyInsights: ["Sleep was consistent."], needsAttention: [],
    model: "example-model", inputTokens: 1500, outputTokens: 350,
  };
}

function goodBlocked() {
  return {
    status: "blocked", level: "block", usableDays: 2, totalDays: 7,
    windowStart: "2026-10-22", windowEnd: "2026-10-28",
    reasons: ["Only 2 of the last 7 days were recorded."], warnings: [],
    daysUsed: days.slice(0, 2),
  };
}
```

Two patterns cover every test:

```js
// toCoachInsightDoc is a normal function, so use assert.throws.
test("a window shorter than seven days is rejected", () => {
  const { insights } = setup();
  assert.throws(() => insights.toCoachInsightDoc({ ...goodGenerated(), windowStart: "2026-10-23" }));
});

// saveCoachInsight and getCoachInsight are async, so use await and assert.rejects.
test("reading a week that was never saved returns null", async () => {
  const { insights } = setup();
  assert.equal(await insights.getCoachInsight("athlete1", "2026-10-28"), null);
});
```

## The tests to write

### Saving and reading

| # | Test | Expected |
|---|---|---|
| 1 | Save a good generated insight, then read it back | The same summary, insights and days come back. `schemaVersion` is `1` and `createdAt` is `"SERVER_TIME"` |
| 2 | Save a good blocked insight, then read it back | `performanceSummary`, `keyInsights`, `needsAttention`, `model`, `inputTokens` and `outputTokens` are all `null` |
| 3 | Read a week that was never saved | `null`, not an error |
| 4 | Save the same week twice with a different summary | Reading returns the second one |
| 5 | Where it's saved | `db.docs` has the key `Users/athlete1/CoachInsights/2026-10-28` |
| 6 | An extra field on the input (for example `extra: 1`) | It isn't in the saved document |

### Shapes that must be rejected

| # | Change one thing in a good input | Expected |
|---|---|---|
| 7 | `status: "failed"`, or `level: "bad"` | Throws |
| 8 | A window of 6 days or 8 days | Throws |
| 9 | A date that doesn't exist: `windowEnd: "2026-02-30"` | Throws |
| 10 | `status: "blocked"` with `level: "ok"` | Throws |
| 11 | `status: "generated"` with `level: "block"` | Throws |
| 12 | A generated insight with `performanceSummary` missing, or `needsAttention: null` | Throws |
| 13 | A generated insight with `needsAttention: []` | **Accepted** (an empty list means "no concerns") |
| 14 | A generated insight with no `model`, or with `inputTokens: -1` | Throws |
| 15 | A generated insight with a reason in `reasons` | Throws |
| 16 | A blocked insight with `reasons: []` | Throws |
| 17 | A blocked insight that has a `performanceSummary` or a `model` | Throws |
| 18 | `totalDays: 6`, or `usableDays: 8` | Throws |
| 19 | The same date twice in `daysUsed` | Throws |
| 20 | A day in `daysUsed` outside the window | Throws |
| 21 | A day whose `syncedAt` is a number | Throws |
| 22 | A day whose `syncedAt` is `null` | **Accepted** |

### Bad arguments to save and read (use `assert.rejects`)

| # | Test | Expected |
|---|---|---|
| 23 | An athlete ID that is `""` or contains `/` | Rejects, for both save and read |
| 24 | `saveCoachInsight("athlete1", "2026-10-27", input)` when the input's `windowEnd` is `"2026-10-28"` | Rejects, and nothing is saved (`db.docs.size` is `0`) |

### Haley's two review fixes

These only pass once her fix commit is on `main`. If one fails, check with Matthew before you change the test.

| # | Test | Expected |
|---|---|---|
| 25 | A day with no `syncedAt` key at all: `{ date: "2026-10-22" }` | Accepted, and saved as `syncedAt: null` |
| 26 | A day with an extra field: `{ date: "2026-10-22", syncedAt: null, steps: 5000 }` | The saved day has only `date` and `syncedAt` |

## Break it on purpose

- [ ] In `coachInsights.js`, change the `6 * dayMs` in the window check to `5 * dayMs`. Run `npm run test:server` and read which tests fail and why. Then undo the change. Don't commit it.

## Rules

- No test calls Claude or the real Firebase. The fake database is all you need.
- Name each test as a plain sentence that says what should happen.
- No ticket or phase numbers in test names or comments.
- Don't change `coachInsights.js`. If a test shows the module is wrong, tell Haley and Matthew.

## Done when

- [ ] `server/tests/coachInsights.test.cjs` has a test for every row above.
- [ ] `npm run test:server` passes on your machine.
- [ ] The PR is open against `main`, "Server tests" is green, and the PR description gives the test count before and after.

## Related notes

- [[T-021_Kam_AI_Feature_Tests]]: the master ticket for all the coach AI tests.
- [[T-014_Coach_AI_Insights_Schema]]: Haley's ticket for the module.
- [[T-014_P2_PR67_Review_Comment]]: the review that asked for the two fixes.
- [[T-015_Dashboard_CI_Pipeline]]: your CI work.
