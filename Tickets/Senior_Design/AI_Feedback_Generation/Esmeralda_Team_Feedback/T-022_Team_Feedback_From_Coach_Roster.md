---
id: T-022
title: "Coaching Dashboard: team feedback from the coach's roster (data check, then roll-up of athlete insights)"
area: Coaching Dashboard / AI
priority: Medium
status: DRAFT (for review with Matthew)
assignee: Esmeralda (proposed), with Matthew
github_issue: —
created: 2026-11-25
updated: 2026-11-26
---

# T-022: Team feedback from the coach's roster

> **Draft.** Not sent to Esmeralda yet. Open points before it goes out:
> - Carlos agrees Esmeralda joins this work (decision 2026-11-24).
> - **Which page the card goes on** is decided after talking to Carlos: the Coach Dashboard (`/coach`, next to her Mini Team Builder) or Team Insights (`/team-insights`, using the athletes and range the coach picks there).
> - The ticket number T-022 is OK.
> - **It's a new feature, so it goes out as a design proposal first** (Dr. Jiang's 11-24 email; Matthew confirmed on 11-25 that the email's rule covers the dashboard AI work too). Write the 1-2 page design note (see [[Design_Docs_Plan]], doc 2), then share it with Carlos and the group, or email everyone, **before P1 starts**.
>
> **Esmeralda's idea (2026-11-25 meeting):** show each player's current condition from their AI feedback next to their name on the existing team roster. This matches steps 1-2 below: a data-check level per athlete first, then their `needsAttention` item. Use it as the starting sketch in P0. See [[2026-11-25_Senior_Design_Meeting_Notes]].

## User story

> A coach opens the dashboard and, before clicking into any one athlete, sees how the **whole roster** looks this week: who has enough watch data for feedback, who doesn't and why, and which athletes have something that needs attention.

## Summary

The individual coach AI card (Henry's T-017 P4, tuned by Haley in T-020) gives feedback for **one selected athlete** over 7 days. This ticket does the same for the **coach's roster**, built on top of that work instead of beside it:

| Step | What the coach sees | AI call? | Waits on |
|---|---|---|---|
| **1. Team data check** | "9 of 12 athletes have enough data this week", plus who's blocked or warned, and why | No | Henry's `checkCoachData` (T-017 P3) and Hannah's stories (T-019) |
| **2. Team roll-up** | Every athlete whose saved insight has something in `needsAttention`, with that text, linking to their Athlete Info page | No (reads saved insights) | Henry's card (T-017 P4, about Wed 12-2) and Haley's `coachInsights` module (PR #67) |
| **3. Team summary** (later, not this sprint) | A short team-level read from Claude | One call per roster per week | Steps 1-2, and a decision with Matthew |

Steps 1 and 2 are this ticket. Step 3 is written down so the design leaves room for it, but it isn't built now.

**Why build on the individual card:** the rules for "not enough data" (T-019) and what gets saved (`CoachInsights`) already exist. Reusing them means the team view and the athlete card can never disagree, and the cost doesn't grow with roster size, because steps 1-2 make no Claude calls.

## What already exists (read first)

**Start with the reading in [[T-023_Read_How_AI_Feedback_Works]]** (the `Feedback_Generation/` folder). It explains how the AI feedback works in the phone app, and how one athlete differs from a whole roster (`Individual_vs_Team_Feedback.md`). Then the code below:

- **The roster.** `GET /api/getUsers?coachId=<coach uid>` returns the coach's athletes (`server/modules/users/routes.js` → `listUsers` in `server/integrations/firebase/users.js`). It reads the coach's `authorizedAthletes` list. Your `useCoachRoster()` hook (PR #68) already calls it; Team Insights (`src/pages/TeamInsights.jsx`) does too.
- **One roster per coach.** There are no separate teams yet. The Team Builder's groups ("Starting XI", "Bench Unit", "Recovery Group") are still mock data. So "team" here means the coach's whole roster.
- **`authorizedAthletes` isn't cleared when a coach is removed** (T-017 edge case #1). So never trust the roster alone for access: every server read of an athlete's data goes through `authorize(req, "metrics.read", { athleteIds, ... })`, which checks the athlete's `coachList`.
- **`checkCoachData(days, { today })`** (Henry, T-017 P3) returns `{ ok, level, usableDays, totalDays, reasons, warnings }` for one athlete's 7 days.
- **`coachInsights.getCoachInsight(athleteUid, windowEnd)`** (Haley, PR #67) reads one athlete's saved insight for a week, including `status`, `level`, `reasons` and `needsAttention`.
- **The mock cards** on the Coach Dashboard (`src/features/coach-dashboard/data/athletesToCheckOn.js` and others) say "Mock data… Replace with an API call". Step 2 can replace "Athletes to check on" if the card goes on `/coach`.

## Phases

### P0: Read and agree the shape (about 1 day)
- [ ] Read T-017 (P3 and P4 and the edge-case table), T-019, and Haley's schema doc (`docs/backend/coach-insights-schema.md`).
- [ ] With Matthew: confirm the page and sketch the card (a few lines or a wireframe). Show three states: everyone OK, some blocked, and roster empty.
- **Done when:** the page and the sketch are agreed and written at the top of this ticket.

### P1: Team data check (step 1)
- [ ] Add one server route that returns the check for every athlete on the coach's roster, for one week, for example `GET /api/coach/team-check?windowEnd=YYYY-MM-DD`.
  - Get the roster, then **one `authorize(...)` call for the athlete ids**, before reading any `DailyStats`. An athlete the coach can't access is left out, not shown as an error.
  - Read each athlete's 7 days and run Henry's `checkCoachData` on them. Don't copy its rules into your code.
  - Return per athlete: id, name, `level`, `usableDays`, `totalDays`, `reasons`.
  - `windowEnd` works like Henry's card: it defaults to yesterday, and it can never be later than yesterday.
- [ ] Add the card on the agreed page: counts at the top ("9 of 12 ready"), then the blocked and warned athletes with their reason in plain words.
- **Done when:** with Matthew's and Carlos's real data, the card shows the right level for each athlete, and an athlete without enough data shows Henry's reason.

### P2: Team roll-up of saved insights (step 2, after Henry's card is merged)
- [ ] For each athlete that passed the check, read the saved insight for the same week with `getCoachInsight`. **Don't generate missing ones from this card.** An athlete without a saved insight shows "No insight yet. Open their page to generate one."
- [ ] Show every athlete whose `needsAttention` isn't empty, with the first item, linking to their Athlete Info page.
- [ ] If the card is on `/coach`, it replaces the mock "Athletes to check on" data.
- **Done when:** after generating Matthew's and Carlos's individual cards, the team card shows their `needsAttention` items without making any Claude call.

### P3 (later, not this sprint): Team summary
Not built in this ticket. Written down so P1-P2 leave room for it:
- One Claude call per roster per week, sent the athletes' **saved summaries and `needsAttention` items**, never the raw `DailyStats`.
- Saved like the individual insights (a team document per coach per week), and only regenerated when an athlete's insight changes.
- Blocked athletes are left out of the call and counted ("3 athletes had too little data").
- **Esmeralda owns this prompt** (Matthew, 2026-11-26). Haley owns the individual card's prompt. Both take their thresholds from [[Chris_Advice_Notes]], so the team summary and the athlete card never disagree.

## Where this meets Haley's work (T-020)

Steps 1-2 show what Haley's tuned prompt saved for each athlete.

- The card shows the **first** `needsAttention` item. Haley's prompt puts the most important one first.
- When Haley compares before and after, she clears the saved insight for her test weeks. Those weeks show "No insight yet" until she regenerates. She'll tell you first.

## Rules

- **Real data only.** No mock athletes in the team card. Missing data stays missing.
- **Reuse, don't copy:** `checkCoachData`, the `coachInsights` module, and `useCoachRoster` (or the same `getUsers` call).
- **Every route has one `authorize(...)` line** (copy `server/modules/metrics/routes.js`). Never decide access from a user id in the query.
- **No tests or throwaway scripts in this ticket.** Kam writes the tests ([[T-021_Kam_AI_Feature_Tests]]). Send him the route and the card states when P1 is merged.
- No ticket or phase tags in code comments.

## Progress checklist

| Phase | Status | Branch / PR |
|---|---|---|
| P0 Read and agree the shape | Draft, waiting on Carlos | — |
| P1 Team data check | Not started | — |
| P2 Team roll-up | Waits on T-017 P4 | — |
| P3 Team summary | Later | — |

## Related

- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: `checkCoachData` and the individual card.
- [[T-019_Coach_AI_Guardrail_User_Stories]]: when the card must not run.
- [[T-020_Coach_Prompt_Tuning_With_Chris]]: the tuned coach prompt that the roll-up reads from.
- [[Sprint_2026-11-25_to_12-10]]: the current sprint.
