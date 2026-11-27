---
id: T-022
title: "Coaching Dashboard: team feedback for the coach's roster, generated from sleep and resting heart rate"
area: Coaching Dashboard / AI
priority: Medium
status: DRAFT (for review with Matthew)
assignee: Esmeralda (proposed), with Matthew
github_issue: —
created: 2026-11-25
updated: 2026-11-26
target: Sat 2026-12-05 (P2). The presentation is Mon 12-07.
---

# T-022: Team feedback for the coach's roster

> **Draft.** Not sent to Esmeralda yet. Open points before it goes out:
> - Carlos agrees Esmeralda joins this work, and agrees to a new view on Team Insights (his page).
> - **It's a new feature, so it goes out as a design note first** (Dr. Jiang's 11-24 email). Write the 1-2 page note (see [[Design_Docs_Plan]], doc 2) and share it with Carlos and the group, or email everyone, **before P1 starts**.
> - The open questions at the bottom of this ticket are answered in that note.
>
> **Direction changed on 2026-11-26 (Matthew).** The 11-25 draft read Haley's saved athlete insights and made no Claude call. Now Esmeralda builds her **own** team feedback generation: her own route, her own prompt, her own Claude call, her own saved document. It never reads `CoachInsights`. Background and screenshots: [[Esmeralda_Branch_Review_And_Placement_Options]].

## User story

> A coach opens Team Insights, picks "Team feedback", and reads how the **whole roster** slept this week and whether anyone's resting heart rate moved in a way worth a look, before clicking into any one athlete.

## Summary

Three people work on AI feedback for the coach. This ticket is the third row.

| | Henry (T-017) | Haley (T-020) | **Esmeralda (this ticket)** |
|---|---|---|---|
| About | One selected athlete, 7 days | The same card: tunes its prompt | The coach's whole roster, 7 days |
| Metrics | All | All | **Sleep and resting heart rate only** |
| Page | Athlete Info (`/info`) | Athlete Info (`/info`) | Team Insights (`/team-insights`), new view |
| Prompt | Coach prompt (builds it) | Coach prompt (tunes it) | **Team prompt (her own file)** |
| Saved as | `CoachInsights` | `CoachInsights` | **A new team document** |
| Deliverable | Working card | Before/after table, cost per card | Claude feedback on a real roster, cost per roster |

**What the team feedback says:** patterns across the roster ("sleep is short for most of the team on weekdays", "two athletes' resting heart rate rose late in the week"), with a link to each named athlete's page. It does **not** give a verdict on one athlete; that is the athlete card's job.

**Basic generation first.** A simple prompt and a working result on real athletes come first. Tuning with Chris's notes is P4, later.

## What already exists (read first)

**Start with the reading in [[T-023_Read_How_AI_Feedback_Works]]** (the `Feedback_Generation/` folder). Then the code:

- **The roster.** `GET /api/getUsers?coachId=<coach uid>` returns the coach's athletes (`listUsers` in `server/integrations/firebase/users.js`, from the coach's `authorizedAthletes`). Your `useCoachRoster()` hook (PR #68) already calls it; Team Insights does too.
- **One roster per coach.** There are no separate teams. The Team Builder groups ("Starting XI", …) are mock. "Team" here means the coach's whole roster.
- **`authorizedAthletes` isn't cleared when a coach is removed.** So never trust the roster alone: every server read of athlete data goes through `authorize(req, "metrics.read", { athleteIds, ... })`, which checks each athlete's `coachList`.
- **The health data.** `Users/{uid}/DailyStats/{date}`, written by the phone app. Each day has `sleep.totalMinutes` (and stages, `bedTime`, `wakeTime`) and `heart.restingHeartRate`. A missing value is saved as null. Only the server can read another user's `DailyStats`; the browser can't.
- **A roster-wide `DailyStats` reader** exists in PR #58 (`homepage-states`, not merged): `server/integrations/firebase/teamDailyStats.cjs`. Whether you build on it is open question 1.
- **Team Insights** (`src/pages/TeamInsights.jsx`). View modes (`compare`, `team-overlay`, `team-grid`, `team-avg`) are toggle buttons. Your change to this file is **one new button and one conditional render** of your own component. Nothing else in that file changes.
- **No Claude call exists on the dashboard server yet.** Henry's T-017 P4 adds the first one. See open question 2.

## Phases

### P0: Read, then the design note (before any code)
- [ ] Do the reading in T-023.
- [ ] Write the 1-2 page design note: what the coach sees, the route, what is sent to Claude, the reply fields, where it is saved, and answers to the open questions below.
- [ ] Share it with Carlos and the group.
- **Done when:** the note is shared and Matthew and Carlos have agreed to it.

### P1: Roster summary (no Claude)
- [ ] One server route for the signed-in coach's roster and one week, for example `GET /api/coach/team-summary?windowEnd=YYYY-MM-DD`.
  - Get the roster, then **one `authorize(...)` call for the athlete ids**, before reading any `DailyStats`. An athlete the coach can't access is left out, not shown as an error.
  - `windowEnd` defaults to yesterday and can never be later than yesterday. The week is the 7 days ending on it.
- [ ] Per athlete, worked out **in code**, not by Claude:
  - days with sleep data, days with resting heart rate data (out of 7)
  - average sleep, and nights under 6 hours
  - average resting heart rate, and the change across the week
- [ ] An athlete with too few days is marked "not enough data" and gets no averages.
- **Done when:** for Matthew's and Carlos's real weeks, the route's numbers match their `DailyStats` documents by hand.

### P2: Basic generation (target Sat 12-05)
- [ ] A team prompt in its own file. It gets the P1 numbers only, never raw `DailyStats`.
- [ ] **One Claude call per roster per week.** Athletes marked "not enough data" are left out of the call and counted.
- [ ] Fixed reply fields, checked on the server before use. Starting proposal: `teamSummary` (a short paragraph), `sleep` (a list of points), `restingHeartRate` (a list of points). Settle the names in the design note.
- [ ] Resting heart rate is compared to **the athlete's own week**, never to another athlete.
- [ ] Record the tokens and cost of each call.
- **Done when:** the route returns Claude's team feedback for a real roster (Matthew and Carlos on it), and the cost per roster is written down. **This is the Dec 5 deliverable.** It can be shown from the route's response if the page isn't ready.

### P3: Save it and show it on Team Insights (bonus for 12-07, otherwise after)
- [ ] Save the result as a team document, so reloading the page doesn't call Claude again. Proposed path: `Users/{coachUid}/TeamInsights/{windowEnd}`. This is a new collection; `CoachInsights` doesn't change.
- [ ] A "Team feedback" view mode on `/team-insights`: the summary, the sleep and resting heart rate points, each named athlete linking to their Athlete Info page, and the "not enough data" list.
- [ ] States to show: loading, no feedback yet, not enough athletes with data, error.
- **Done when:** a coach opens the view, sees the saved feedback, and a reload makes no new Claude call.

### P4 (later): Tune with Chris's notes
- Thresholds come from [[Chris_Advice_Notes]], the same source Haley uses, so the team view and the athlete card don't disagree.
- Use Haley's method from T-020: fixed weeks, before and after, side by side.

## Kept separate from Haley's work (T-020)

- **Different files.** Haley edits Henry's coach prompt and `docs/coach-prompt-tuning.md`. You have your own prompt file, route and component.
- **Different saved data.** You never read or write `CoachInsights`. Haley can clear and regenerate athlete insights at any time without affecting the team view.
- **Shared, and nothing else:** the thresholds in [[Chris_Advice_Notes]] (from P4), and the Claude call setup (open question 2).

## Open questions (answer in the design note)

1. **Which `DailyStats` reader?** Build on PR #58's `teamDailyStats.cjs` (merge #58 first, or branch from it), or wait for Henry's per-athlete reader? Don't write a third one.
2. **The Claude call and the key.** Henry owns the first Claude call on the dashboard server and his own key. Do you share his setup once it exists, or have your own key until then?
3. **Who designs the team document?** You, following Haley's `CoachInsights` pattern, or Haley? Either way Haley reviews it.
4. **Whole roster and a fixed 7 days**, or the athletes and range the coach picks on Team Insights?
5. **A "Generate" button**, or generate when the view loads?
6. **Names sent to Claude.** Send "Athlete 1, Athlete 2" and map the names back on the server?
7. **How many days make "enough data"** for one athlete, and **how many athletes** with a usable week are needed before a team call is made?
8. **What counts as a resting heart rate change worth mentioning?** A stated rule (for example, the last 3 days against the earlier 4, 5 bpm or more) is easier to defend than leaving it to Claude.
9. **When an athlete leaves the roster,** is the saved team document dropped?
10. **Demo roster.** Which coach account do Matthew and Carlos sit under, and do the test athletes (no data) stay on it?

## Rules

- **Real data only.** No mock athletes. Missing data stays missing.
- **Reuse, don't copy:** `useCoachRoster` (or the same `getUsers` call), and whichever `DailyStats` reader question 1 picks.
- **Every route has one `authorize(...)` line** (copy `server/modules/metrics/routes.js`). Never decide access from a user id in the query.
- **The API key stays on the server** and is never committed.
- **No tests or throwaway scripts in this ticket.** Kam writes the tests ([[T-021_Kam_AI_Feature_Tests]]). Send him the route and the view's states when P1 is merged.
- No ticket or phase tags in code comments.

## Progress checklist

| Phase | Status | Branch / PR |
|---|---|---|
| P0 Read, design note | Draft, waiting on Carlos | — |
| P1 Roster summary | Not started | — |
| P2 Basic generation (12-05) | Not started | — |
| P3 Save and Team Insights view | Not started | — |
| P4 Tune with Chris's notes | Later | — |

## Related

- [[Esmeralda_Branch_Review_And_Placement_Options]]: what her branch does today, with screenshots.
- [[T-023_Read_How_AI_Feedback_Works]]: the reading for P0.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: Henry's athlete card and the first Claude call on the server.
- [[T-020_Coach_Prompt_Tuning_With_Chris]]: Haley's tuning of the athlete card.
- [[Sprint_2026-11-25_to_12-10]]: the current sprint.
