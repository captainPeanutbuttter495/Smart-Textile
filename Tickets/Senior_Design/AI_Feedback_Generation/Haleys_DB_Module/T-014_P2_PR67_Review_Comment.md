# T-014 P2: review comment for PR #67 (draft)

**Status:** draft for Matthew to read. Not posted yet.
**PR:** #67, `feature/coach-insights-p2-module` → `main`, commit `7eca150`
**Ticket:** [[T-014_Coach_AI_Insights_Schema]]
**Reviewed:** 2026-11-25

## For Matthew (don't paste this part)

- **Verdict:** safe to merge once Haley pushes the three small fixes below.
- **Your decisions:** Haley makes the fixes herself, and her strict rule for blocked insights stays as it is.
- **Merge conflicts:** the PR merges into `main` cleanly and adds no new conflicts for anyone. Henry's branch already conflicts with `main` in `server/dependencies.js` (his branch is 19 commits behind), and this PR only adds two lines to that same conflict. Jamie's and Kam's existing conflicts are in frontend files this PR doesn't touch. Zach, Devon, Carlos, Esmeralda and Kam's PR #69 are clean.
- **How it was checked:** I read the full diff against the schema doc and the T-014 P2 checklist, ran 26 calls against a fake Firestore in memory, and simulated the merge with every active branch. Nothing was written to Firebase or to the repo.
- **Before you merge:** check that "Server tests" is green on her new commit.

Everything under the line is the comment to paste.

---
### 1. Save only `date` and `syncedAt` for each day

Right now `daysUsed` is saved exactly as it's passed in (line 201). If Henry passes his DailyStats days straight in, every extra field on a day, including the whole heart-rate array, gets copied into the insight.

Change line 201 from:

```js
daysUsed: input.daysUsed,
```

to:

```js
daysUsed: input.daysUsed.map((day) => ({
  date: day.date,
  syncedAt: day.syncedAt ?? null,
})),
```

### 2. Treat a missing `syncedAt` as `null`

A day with no `syncedAt` key at all throws "Invalid CoachInsight syncedAt value", because `undefined !== null` is true. The schema doc says a missing value is saved as `null`, so it should pass.

Change line 107 from:

```js
if (day.syncedAt !== null) {
```

to:

```js
if (day.syncedAt != null) {
```

`!= null` is true for everything except `null` and `undefined`, so both are skipped. The `?? null` from fix 1 then saves it as `null`.

### 3. Run Prettier on the file

The repo uses 2-space indents (`.prettierrc`), and this file uses 4. There's also a blank first line and trailing spaces on line 213. The part that matters most: from line 120 down, the checks after the `for` loop are indented one level too far, so they look like they're inside the loop when they aren't.

```bash
npx prettier --write server/integrations/firebase/coachInsights.js
```

That fixes all of it and changes no logic.

### No change needed, just so you know

- **Blocked insights:** your code throws if a card field or a cost field is passed on a blocked save. The ticket said to save `null` whatever was passed in. Yours is stricter and we're keeping it, because it catches a mistake in the route early.
- **Tests:** none needed from you. Kam writes them.

### For your P3 doc update (after this merges)

When you update section 7 of `docs/backend/coach-insights-schema.md`, add the rules your code enforces that the doc doesn't say yet:

- `totalDays` must be exactly 7. The doc says "normally 7".
- `windowStart` to `windowEnd` must be exactly 7 days.
- A generated insight must have an empty `reasons` array. A blocked one must have at least one reason.
- A blocked insight must not be given card fields or cost fields.
- `syncedAt` must be UTC text ending in `Z`, like `2026-10-23T08:00:00Z` or `2026-10-23T08:00:00.000Z`, or `null`.
- `saveCoachInsight` returns the document. Its `createdAt` is a placeholder until Firestore fills in the real time, so Henry shouldn't send that return value to the browser as-is.

Push the commit and I'll merge once the "Server tests" check is green.
