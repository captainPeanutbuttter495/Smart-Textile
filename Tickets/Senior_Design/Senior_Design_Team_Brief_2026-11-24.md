# Senior design team: what each person did (brief for Dr. Jiang, 2026-11-24)

These are notes to answer questions from. Everything here was checked against the coaching-dashboard repo on 2026-11-24.

**The big picture:** the coach's dashboard is getting an **AI card**. It summarizes an athlete's last 7 days for the coach. Each person owns one piece:

| Person | Piece | Status |
|---|---|---|
| **Haley** (DBA) | Where the AI card's result is saved: the schema, plus the code that saves and reads it | Schema merged (PR #54 → #62). Save/read code in **PR #67**, open |
| **Kam** (QA) | Automatic testing on every pull request (CI) | First tests + CI merged (PR #60, #61) |
| **Henry** (FE/BE) | The API route, the data check and the card itself | Branch in progress. Needs cleanup before the AI part |
| **Hannah + Haley** | User stories for when the AI card should **not** run | Ticket T-019 written |

```
Coach opens athlete → Henry's route reads 7 days → data good enough?
   no  → save a "blocked" result (Haley's module), show the reasons, no AI call
   yes → saved result still valid? → yes: show it, no AI call
                                    → no: call Claude → save (Haley's module) → show it
```

---

## Haley: the schema (what gets saved)

### Where it lives
`Users/{athleteUid}/CoachInsights/{windowEnd}`

- One document per athlete per **7-day window**. The ID is the last day of the window (e.g. `2026-10-28`).
- It's stored under the **athlete**, not the coach, so several coaches can share one saved result (one AI call, not one per coach).

### The fields, in four groups

| Group | Fields | What it means |
|---|---|---|
| **Identification** | `schemaVersion`, `windowStart`, `windowEnd`, `createdAt` | Which week this is, and when it was saved |
| **AI output** | `performanceSummary`, `keyInsights[]`, `needsAttention[]` | The three things the coach reads on the card |
| **Data quality** | `status`, `level`, `usableDays`, `totalDays`, `reasons[]`, `warnings[]`, `daysUsed[]` | Was the week good enough for AI, and which days were used |
| **AI metadata** | `model`, `inputTokens`, `outputTokens` | Which Claude model ran and how much it cost |

Key values:
- `status`: `"generated"` (the AI ran) or `"blocked"` (not enough data, no AI call).
- `level`: `"ok"`, `"warn"` (ran, but with a caveat) or `"block"`.
- `daysUsed`: a list of `{ date, syncedAt }` for each day of data used. This is how the cache knows the data changed.

### The rules she wrote down
- **Blocked results are saved too**, so we don't re-check and re-fail on every page load. They have `status: "blocked"`, a reason (e.g. "Only 2 of the last 7 days were recorded"), and the AI fields and token counts all set to `null`.
- **`null` vs empty:** `needsAttention: []` means "the AI found no concerns". `null` means "the AI didn't run".
- **If the Claude call fails, nothing is saved.** No half-made results, and the next visit tries again. There is no `"failed"` status.
- **When a saved result can be reused (the cache rule):** only if the same days are there with the same `syncedAt` times. A new day, a removed day, a re-synced day or a missing `syncedAt` means it's out of date, so the route checks the data again.
- **No Regenerate button in version 1.** A new AI call only happens when the data changes, which keeps cost down.
- **Claude's reply format:** exactly `{ performanceSummary, keyInsights[], needsAttention[] }`, and it must not invent numbers.

### Example (blocked week)
```json
{
  "status": "blocked", "level": "block",
  "usableDays": 2, "totalDays": 7,
  "reasons": ["Only 2 of the last 7 days were recorded. More data is needed to generate insights."],
  "performanceSummary": null, "keyInsights": null, "needsAttention": null,
  "model": null, "inputTokens": null, "outputTokens": null
}
```

### Her new PR #67 (pushed this morning)
- New file `server/integrations/firebase/coachInsights.js`, about 280 lines, connected to the server in `server/dependencies.js`.
- It gives Henry three functions:
  - `toCoachInsightDoc(input)`: checks the input and builds the document
  - `saveCoachInsight(athleteUid, windowEnd, input)`: saves it, replacing that week's old one
  - `getCoachInsight(athleteUid, windowEnd)`: reads it back, or `null` if there isn't one
- It rejects bad input with a clear error. For example:
  - the window isn't exactly 7 days
  - `status` and `level` don't agree
  - a blocked result has AI text or no reason
  - a generated result has no model or token counts
  - a date appears twice in `daysUsed`
- It does **not** check whether the cache is still valid. That's Henry's route, by design.
- Not reviewed by me yet.

---

## Kam: testing and CI

### What he did
1. **PR #60: first server unit tests.** `server/tests/validation.test.cjs` tests `id()`, the check every API route runs on an athlete ID from the URL. There are 5 tests:
   - accepts a normal ID (`athlete123`)
   - rejects an empty string → 400
   - rejects an ID with a slash (`athlete/123`) → 400. A slash could reach a different Firestore path.
   - rejects an ID with spaces around it → 400
   - rejects an ID longer than 128 characters → 400

   He also added one command to run all server tests: `npm run test:server`. It uses Node's built-in test runner, so nothing new to install.
2. **PR #61: CI.** `.github/workflows/ci.yml`, a GitHub Actions job called **"Server tests"**. On every pull request (and every push to `main`) it:
   - installs Node 22
   - runs `npm ci` (exact versions from the lockfile)
   - runs `npm run test:server`
3. **Proof it works:** the first CI run passed (183 server tests in about 1.5 minutes). The plan was then a deliberately broken test to show it turn red, then green again.

(His commits show as `Sky637` and `kamwunn`; both are Kam's accounts.)

### What's not done yet
- **"Main is protected" isn't enforced.** I set a GitHub rule that PRs to `main` need the "Server tests" check to pass. But GitHub only enforces that on a private repo with GitHub Team, which is free for education. **Dr. Jiang / the org owner would need to apply for it.** Possible ask for her.
- Lint isn't in CI yet (about 674 existing lint problems, left for later).

### His next tests
**Small issue first:**
- `string()` validation (the same idea as `id()`, for text fields)
- the config reading the server `PORT`

**Then Haley's module (PR #67).** Firestore can be faked with a small stand-in object, so the tests don't touch the real database.

| Test | Expected |
|---|---|
| Save a good "generated" insight, then read it back | Same data comes back; `schemaVersion` and `createdAt` are set |
| Save a good "blocked" insight | Saved, with AI fields and tokens all `null` |
| Read a week that was never saved | `null`, not an error |
| Save the same week twice | The second replaces the first |
| Window not exactly 7 days | Rejected |
| `status: "blocked"` with `level: "ok"` | Rejected (they must agree) |
| Blocked with AI text, or with no reason | Rejected |
| Generated with no model or token counts | Rejected |
| Same date twice in `daysUsed` | Rejected |
| Bad athlete ID, or `windowEnd` doesn't match the document ID | Rejected |

**Later, for Henry's code:**
- `checkCoachData`: one test per edge case. For example, 3 of 7 days blocks, 4 of 7 passes, data older than 7 days blocks.
- The cache rule: same `daysUsed` reuses the result, a changed `syncedAt` doesn't.

Every new test runs automatically in CI on every PR.

---

## Henry: what he'll do and what he needs to do

### His job (T-017)
Make the coach's **Athlete Info** page use real athlete data, then add the AI card. There are four phases:

| Phase | What | Notes |
|---|---|---|
| **P1** | API route `GET /api/athletes/:id/daily-stats?from&to` that reads the athlete's real daily data from Firestore | Started on his branch |
| **P2** | Athlete Info charts (heart rate, sleep stages, VO2 max, workouts) use that route, plus click a day to see the athlete's own feedback | Partly overlaps Jamie's Athlete Info work |
| **P3** | `checkCoachData()`: decides `ok` / `warn` / `block` for the week | Rules: block below 4 of 7 usable days; warn if the newest day is over 2 days old, block if over 7 |
| **P4** | The AI route + card: check the data → check the saved result → call Claude only if needed → save with Haley's module → show it | Needs Haley's PR #67 merged and his own Anthropic key (server only, with a spend limit) |

### What he needs to fix first
Branch `dashboard-henry-locke`, last commit 11-23:
1. **Mixed work:** the branch has his P1 route **and** a separate athlete profile/metrics task (height, weight, profile page). It touches 26 files. **Split them into separate branches and PRs**, as the team agreed on 11-23.
2. **Bug 1, the sort** (`server/integrations/firebase/dailyStats.js`): `.orderBy(FieldPath, "asc")` passes the class instead of `FieldPath.documentId()`. The query fails when it runs.
3. **Bug 2, the date check** (`server/modules/athletes/routes.js`, `parseDate`): a misplaced parenthesis means bad dates get through. I tested it: `2026-02-30` is accepted as a real date, and `2026-13-01` crashes with a 500 instead of a 400.
   - Fix: `Number.isNaN(date.getTime()) || date.toISOString().slice(0, 10) !== val`

### Order from here
1. Split the branch, fix the two bugs, open the P1 PR.
2. P3, the data check (doesn't wait on anyone).
3. P4 once Haley's PR #67 is merged and Hannah + Haley's guardrail stories (T-019) are in. The stories decide exactly when the card says "not enough data".

---

## Likely questions

- **Why save blocked results?** So the same bad week isn't checked and explained again on every visit, and the coach sees *why* there's no summary.
- **How is AI cost kept down?** One saved result per athlete per week, shared by all coaches. No AI call for blocked weeks, no Regenerate button, and a new call only when the data changes. Token counts are saved so we can measure cost.
- **Why 7 days, not daily?** Coaches act on patterns. The athlete already gets daily feedback in the app, and the coach can click into a day to see it, at no extra cost.
- **Is any of it live?** No. The schema and CI are merged. The save/read code is in review. The card isn't built yet.
- **What could she help with?** GitHub Team for the org (free for education), so the "tests must pass" rule on `main` is enforced.
