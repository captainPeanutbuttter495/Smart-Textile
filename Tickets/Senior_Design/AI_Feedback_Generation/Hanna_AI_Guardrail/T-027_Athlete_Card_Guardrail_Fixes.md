---
id: T-027
title: "Coaching Dashboard: finish the athlete card guardrails in checkCoachData (one bug, three missing cases, one change, the coach sentences)"
area: Coaching Dashboard / AI
priority: Medium
status: Ready (starts after Henry's PR #89 merges and after Dec 7)
assignee: Hannah, with Matthew
parent: T-019, T-017
github_issue: —
created: 2026-12-03
updated: 2026-12-03
---

# T-027: Finish the athlete card guardrails

> **Why this is yours.** You wrote the stories for when the athlete card should block, warn or allow ([[T-019_Coach_AI_Guardrail_User_Stories]], PR #71). Henry coded most of them in `checkCoachData` (T-017 P3, his PR #89). This ticket is what's left: make the code match your stories. You asked to share the guardrail work, so you own it from here.
>
> **When:** after Henry's PR #89 merges and after the Dec 7 presentation, so you don't edit a file he's still changing. Your T-025 team work comes first.

## Where the code is

- `server/modules/athletes/dataQuality.js`: `checkCoachData(days, { today })` returns `{ level, usableDays, reasons, warnings }`. `level` is `ok`, `warn` or `block`; `reasons` say why it blocked; `warnings` are shown with the insight.
- Henry's route (`server/modules/athletes/routes.js`, PR #92) runs it before calling Claude and saves `reasons` and `warnings` with the insight. The card shows them.
- Each `DailyStats` day is described in [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]] ("Reference: DailyStats").

## What's already done (no work)

| Case | Story | In the code |
|---|---|---|
| B charging | Allow | Nothing to detect; a short gap doesn't make a day unusable |
| D in bed all day | Allow | Nothing to detect |
| F worn only for the workout | Warn | Done (Warn only; Block stays a "threshold to reconsider") |
| G too few usable days | Block | Done (fewer than 4 of 7) |
| H stale data | Warn / Block | Done (more than 2 days old warns, more than 7 blocks, counted from yesterday) |
| I new athlete | Block | Done |
| J real inactive day | Allow | Nothing to detect |

## The work

### 1. Bug: case A (watch off overnight) never fires on real data

`watchOffOvernight(day)` looks for heart-rate readings **from midnight to `sleep.bedTime`**. But the document for day D holds the night that **ended** on the morning of D, so `bedTime` is the evening before (for example `2026-12-01T23:30` on the 12-02 document). The code takes only the clock time (23:30), so it checks almost the whole day, finds daytime readings, and never flags anything.

**Fix:** check **midnight to `sleep.wakeTime`** on day D (the part of the night that's on that day's heart-rate timeline). If the athlete was asleep then by the sleep record but `hr5min` has no readings in that stretch, the watch was off: that night's sleep doesn't count, and the warning is shown. This was our ticket's mistake ("midnight to `bedTime`" in T-017), not Henry's.

### 2. Not coded: case E (no sleep recorded)

A day with heart rate or steps but `sleep` is `null` counts as usable (correct), but **no warning is shown**. Add one: count the nights in the window with no sleep record, and warn: "Sleep wasn't recorded for 2 nights this week; the insight below reflects the 5 nights that were recorded."

### 3. Not coded: case L (heart-rate timeline missing)

A day with `heart.hr5min === null` falls back to sleep and workouts (correct), but **no warning is shown**. Add one: "Heart-rate data wasn't available for 2 days this week; the insight is based on sleep and activity only for those days."

### 4. Not coded: case C (swimming)

Warn when the week has a swim workout: "Heart-rate data during swimming may be inaccurate or missing this week (common for wrist watches in water); the rest of the week's data is unaffected."

- **Check:** any `workouts[].type` that matches "swim" (any case).
- **Heads-up:** the phone app doesn't save swims as "Swim" yet. It only names Run, Walk and Weights and saves everything else as "Workout" (`WORKOUT_TYPES` in the app's `src/utils/healthConnectDay.js`). So this warning can't fire on real data until Matthew adds the swim types in the app. Code the check now anyway; it starts working when the app does.

### 5. Change: case K (mixed sources)

Your story says a week with two sources (`fitbit`, then `health_connect`) is **Allow, with nothing shown**. The code adds the warning "This week includes data from multiple sources…", which turns the whole card into a warned card. **Remove that warning** (Matthew agreed with your story, 2026-12-03). A real gap around the switch is still caught by E, L or G.

### 6. The sentences the coach sees

The code's `reasons` and `warnings` are Henry's wording (for example "Only 3 of the last 7 days had usable health data; at least 4 are needed"). Replace them with the **"What the coach sees" sentences from your stories**, with the real numbers filled in. Keep one sentence per problem, and keep the order: blocks first, then warnings.

## Existing tests you'll affect

Henry's test file `server/tests/athleteDataQuality.test.cjs` checks today's behavior. Items 1, 5 and 6 change it, so these will fail until they're updated:
- "watch-off sleep is excluded and reported as a warning" and "watch-off detection requires no readings before bedtime" (item 1; the test day uses a 02:00 `bedTime`, which real data never has)
- "mixed data sources are allowed with a warning" (item 5)
- any test that matches Henry's sentence wording (item 6)

**Tests are Kam's** ([[T-021_Kam_AI_Feature_Tests]]). Tell him which behavior changed when you open the PR; he updates these and adds tests for E, L and C in your branch, so CI ("Server tests") stays green before merge.

## Rules

- Change only `dataQuality.js` (and the sentences it returns). The route and the card don't change.
- No ticket or phase tags in code comments.
- No new test files or test scripts from you.

**Done when:** on real data, a night with the watch put on late shows the case A warning; E and L warnings appear when those days are in the week; a mixed-source week shows no warning; the card shows your sentences; and CI is green.

## Checklist

- [ ] Henry's PR #89 merged; Dec 7 presentation done
- [ ] 1. Case A uses midnight to `wakeTime`
- [ ] 2. Case E warning
- [ ] 3. Case L warning
- [ ] 4. Case C swim warning (fires once the app saves swims)
- [ ] 5. Mixed-source warning removed
- [ ] 6. Story sentences in `reasons` and `warnings`
- [ ] Kam told; existing tests updated, new tests added; CI green
- [ ] PR opened to `main`, reviewed by Matthew

## Related

- [[T-019_Coach_AI_Guardrail_User_Stories]]: your stories.
- [[PR71_Followup_Review]]: the review that found these gaps.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: Henry's ticket and the edge-case table.
- [[T-025_Team_Guardrails_And_Generation]]: your team feedback work, which comes first.
