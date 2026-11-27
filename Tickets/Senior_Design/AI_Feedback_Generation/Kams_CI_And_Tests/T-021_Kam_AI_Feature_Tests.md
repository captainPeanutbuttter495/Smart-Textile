---
id: T-021
title: "Coaching Dashboard: tests in CI for the coach AI card (save/read module, data check, cache rule, prompt)"
area: Coaching Dashboard / Testing
priority: High
status: Ready (P1 can start as soon as PR #67 is merged)
assignee: Kam (QA/Testing), with Matthew
github_issue: —
created: 2026-11-24
updated: 2026-11-25
---

# T-021: Tests for the coach AI card

## User story

> When anyone on the team opens a pull request that breaks the coach AI card, for example saving a half-made insight, or letting a week with 2 days of data reach Claude, the "Server tests" check in CI turns red before the change is merged.

## Summary

You already set up CI (PR #60, #61). Every PR runs `npm run test:server`, which runs every file in `server/tests/` named `*.test.*`. This ticket adds tests for each piece of the coach AI card **as it lands**:

| Phase | What it tests | Whose code | Can start |
|---|---|---|---|
| P0 | Your two small tests (`string()`, the config `PORT`), if not done yet | Existing code | Now |
| P1 | Saving and reading insights | Haley, PR #67 | When #67 is merged (this week) |
| P2 | `checkCoachData`: block / warn / ok | Henry, T-017 P3 | When his P3 is merged |
| P3 | The cache rule: when a saved insight can be reused | Henry, T-017 P4 | When his P4 is merged |
| P4 | The coach prompt and the reply parser | Henry P4, then Haley T-020 | When P4 is merged; update after T-020 |
| P5 | Proof for the presentation | — | Fri 12-4 |

**None of these tests call Claude or touch the real Firebase.** They use small fake objects instead, so they're free, fast, and run in CI with no keys.

## How to write a test here (same as your PR #60)

```js
const { test } = require("node:test");
const assert = require("node:assert/strict");
const { createFirebaseCoachInsights } = require("../integrations/firebase/coachInsights");

test("a blocked insight with no reason is rejected", () => {
  const insights = createFirebaseCoachInsights({ db: fakeDb(), FieldValue });
  const input = { /* a blocked insight with reasons: [] */ };
  assert.throws(() => insights.toCoachInsightDoc(input));
});
```

- One file per piece: `server/tests/coachInsights.test.cjs`, `server/tests/dataQuality.test.cjs`, and so on.
- Run them locally with `npm run test:server` before you push.
- Name each test as a plain sentence that says what should happen.
- No phase or ticket numbers in test names or comments.

### A fake Firestore (for P1)

Haley's module only uses `db.collection(...).doc(...)`, `.set()` and `.get()`. So you can pass a fake that keeps docs in a `Map`:

```js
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
```

This matches what PR #67 calls today: `db.collection("Users").doc(uid).collection("CoachInsights").doc(windowEnd)`, then `.set()` or `.get()`. If the module changes before it merges, add whatever new method it calls to the fake.

## Phases

### P0: The two small tests (if not done)
- [ ] `string()` in `server/tests/validation.test.cjs`, the same style as your `id()` tests.
- [ ] `readConfig` reads `PORT`, in a new `server/tests/config.test.cjs`.
- **Done when:** the PR is merged and CI is green.

### P1: Saving and reading insights (Haley's module)
Use `createFirebaseCoachInsights({ db: fakeDb(), FieldValue })`.

| Test | Expected |
|---|---|
| Save a good "generated" insight, then read it back | The same data comes back; `schemaVersion` and `createdAt` are set |
| Save a good "blocked" insight | Saved, with the AI fields and token counts all `null` |
| Read a week that was never saved | `null`, not an error |
| Save the same week twice | The second save replaces the first |
| The window isn't exactly 7 days | Rejected |
| `status: "blocked"` with `level: "ok"` | Rejected (they must agree) |
| A blocked insight with AI text, or with no reason | Rejected |
| A generated insight with no model or no token counts | Rejected |
| The same date twice in `daysUsed` | Rejected |
| A bad athlete ID, or a `windowEnd` that doesn't match the document | Rejected |

- **Done when:** a PR with `server/tests/coachInsights.test.cjs` is merged and CI is green.
- **The full list of tests** (26 rows, with the setup code) is in [[T-021_P1_Tests_For_Coach_Insights_Module]]. It was written after the PR #67 review, so use that list instead of the table above.

### P2: The data check (`checkCoachData`)
`checkCoachData(days, { today })` is a pure function: you give it a list of days and a date, and it returns `{ ok, level, usableDays, totalDays, reasons, warnings }`. There's no fake database. Build small day objects by hand.

There's one test per case. The exact cases and wording come from Hannah's guardrail stories (T-019) and Henry's PR description. At least:

| Test | Expected `level` |
|---|---|
| No days at all | `block`, "No data yet" reason |
| 3 usable days out of 7 | `block` |
| 4 usable days out of 7 | `ok` or `warn`, not `block` |
| The newest day is 3 days old | `warn` |
| The newest day is 8 days old | `block` |
| `hr5min` is `null` but sleep exists | That day still counts as usable |
| A day where the watch was worn only for the workout | `warn` |
| Today's date is never counted | Not in `usableDays` |

- **Done when:** a PR with `server/tests/dataQuality.test.cjs` is merged, and each T-019 case has a test.

### P3: The cache rule
A saved insight is reused **only** when the same days are there with the same `syncedAt` times. Test whatever function Henry uses for that comparison (ask him which one, and he may need to export it):

| Test | Expected |
|---|---|
| Same days, same `syncedAt` | Reuse (no new Claude call) |
| One day's `syncedAt` changed (the athlete re-synced) | Don't reuse |
| A new day was added | Don't reuse |
| A day is missing | Don't reuse |
| A day has no `syncedAt` | Don't reuse |

- **Done when:** the PR is merged and CI is green.

### P4: The prompt and the reply
There's no Claude call here either. Test the code **around** the call:
- [ ] **The prompt builder** (Henry's function that turns 7 days into the message):
  - it includes the warnings;
  - it leaves out fields that are `null` (for example VO2 max);
  - it never contains the athlete's name or email.
- [ ] **The reply parser** (the code that reads Claude's answer):
  - a good reply gives `performanceSummary`, `keyInsights[]` and `needsAttention[]`;
  - a reply with a missing field, or with text that isn't JSON, gives an error and **saves nothing**.
- [ ] **After Haley's tuning (T-020):** she sends you the list of rules that changed. Add a test per rule that checks the rule's text is in the prompt, so nobody removes it by accident.
- **Done when:** the PR is merged, and it's updated after T-020.

### P5: Proof for the presentation (Fri 12-4)
- [ ] A screenshot of the CI run on a PR, green, with the test count.
- [ ] Break one coach AI test on purpose on a throwaway branch, push it, and screenshot the red run. Then revert it and screenshot green again.
- [ ] One slide: what CI checks for the AI card, and the number of tests.

## Progress checklist

| Phase | Status | Waits on | Branch / PR |
|---|---|---|---|
| P0 Two small tests | PR open (2026-11-25), in review | — | `feature/ci-p3-server-tests`, PR #69 |
| P1 Save/read module | Waiting. Full write-up: [[T-021_P1_Tests_For_Coach_Insights_Module]] | PR #67 merged with Haley's 3 review fixes | — |
| P2 `checkCoachData` | Waiting | T-017 P3, T-019 stories | — |
| P3 Cache rule | Waiting | T-017 P4 | — |
| P4 Prompt + reply parser | Waiting | T-017 P4, then T-020 | — |
| P5 Proof | Waiting | P1-P4 | — |

## Acceptance criteria

- [ ] Every table row above has a test.
- [ ] No test calls Claude, the real Firebase, or needs a key.
- [ ] `npm run test:server` passes locally and in CI.
- [ ] Green and red screenshots, plus one slide.

## Related notes

- [[Sprint_2026-11-25_to_12-10]]
- [[T-015_Dashboard_CI_Pipeline]]: your CI work so far.
- [[T-014_Coach_AI_Insights_Schema]]: the module's rules.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: `checkCoachData`, the cache rule and the prompt.
- [[T-019_Coach_AI_Guardrail_User_Stories]]: the cases.
- [[T-020_Coach_Prompt_Tuning_With_Chris]]: the rule changes.
