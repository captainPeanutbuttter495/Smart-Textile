---
id: T-024
title: "Coaching Dashboard: team feedback blocking stories and the roster summary route"
area: Coaching Dashboard / Requirements + Backend
priority: High
status: Ready
assignee: Esmeralda, with Matthew
parent: T-022
github_issue: "#77 (umbrella)"
created: 2026-12-03
updated: 2026-12-03
target: Stories by Fri 12-04, route by Sat 12-05. The presentation is Mon 12-07.
---

# T-024: Team blocking stories and the roster summary route

> Part of [[T-022_Team_Feedback_From_Coach_Roster]], split three ways on 2026-12-03. **You:** the rules and the numbers. **Hannah** ([[T-025_Team_Guardrails_And_Generation]]) turns your stories into checks and sends your numbers to Claude. **Haley** ([[T-026_Team_Insights_Save_And_View]]) saves the result and shows it on Team Insights. Matthew writes the design note; you don't wait on it.

## What the feature does

A coach opens Team Insights, presses **Generate**, and reads AI feedback about how the **whole roster** slept this week and whether anyone's resting heart rate moved. Your two pieces come first in that chain:

```
your stories ──► Hannah's guardrails
your numbers ──► Hannah's prompt ──► Claude ──► Haley's saved document ──► Haley's screen
```

## Part 1: "Don't call Claude" stories (writing, no code)

Write the cases where team feedback should be **blocked**, **warned** or **allowed**, in the same format as Hannah's athlete-card stories ([[T-019_Coach_AI_Guardrail_User_Stories]], and her PR #71 folder `AI_Generator_Blocker/` for examples).

**Format, for every story:**

> **As a** coach, **when** [what happened], **I want** the team feedback to [block / warn / allow], **so that** [why].

- **How we could tell:** the roster fact or number from your route that shows it. Write it as something code can check, because Hannah codes it.
- **Decision:** Block, Warn or Allow.
- **What the coach sees:** the exact sentence on the screen.

**Cases to cover** (add your own):

| # | Situation |
|---|---|
| 1 | The roster is empty |
| 2 | Too few athletes have a usable week (decide the number, for example fewer than 2) |
| 3 | One athlete has no sleep data all week |
| 4 | Most of the roster's data is old (nobody synced this week) |
| 5 | An athlete removed the coach but is still on the roster list |
| 6 | The roster is only test accounts with no data |

**Also decide, and write it at the top:**
- How many days of the 7 make one athlete "enough data" (for example 4 of 7, the same as the athlete card).
- How many athletes with enough data are needed before a team call is made.

**Don't rewrite Hannah's cases.** Why one athlete's day is unusable (watch off overnight, charging, and so on) is in T-019. Point to it.

Add **3 short journeys** (a normal week, a blocked week, a warned week), as a few numbered steps each.

**Where:** `docs/team-feedback/blocking-stories.md` in the `coaching-dashboard` repo, in the same PR as Part 2 or its own.

**Done when:** every case has a story, the two cutoffs are written down, and Matthew has agreed to them. Send them to Hannah as soon as they're agreed.

## Part 2: The roster summary route (backend, nothing on screen)

One server route that works out the numbers Claude gets. It returns JSON; nobody sees it directly.

`GET /api/coach/team-summary?windowEnd=YYYY-MM-DD`

**Steps:**
1. **Get the coach's roster:** `listUsers` in `server/integrations/firebase/users.js`, the same call `useCoachRoster` uses.
2. **One `authorize(req, "metrics.read", { athleteIds, metric: "dailyStats" })` call** for all the athlete ids, before reading any data. An athlete the coach can't access is left out, not shown as an error. Copy the pattern in `server/modules/metrics/routes.js` (the `/api/team/daily-stats` route).
3. **Read the 7 days ending `windowEnd`** with the existing reader `fetchTeamDailyStats` in `server/integrations/firebase/teamDailyStats.cjs`. It already returns, per athlete per day, `sleepMinutes` and `restingHeartRate` (`null` when missing). Don't write another reader. It reads up to 20 athletes.
   - `windowEnd` defaults to yesterday and can never be later than yesterday.
4. **Per athlete, work out in code:**

| Field (agree the names with Hannah) | Meaning |
|---|---|
| `sleepDays` | Days with sleep data, out of 7 |
| `restingHrDays` | Days with resting heart rate, out of 7 |
| `avgSleepMinutes` | Average sleep over the days that have it |
| `shortNights` | Nights under 6 hours (360 minutes) |
| `avgRestingHr` | Average resting heart rate |
| `restingHrChange` | How much it moved across the week. Use one stated rule, for example the average of the last 3 days minus the average of the first 4, in bpm |
| `notEnoughData` | `true` when the athlete is under your cutoff from Part 1. Then the averages are `null` |

5. **Return** the window (`windowStart`, `windowEnd`) and the list of athletes with their name, uid and the fields above.

**Rules:**
- Missing stays `null`, never `0`.
- Every number is worked out in code, not by Claude.
- No ticket or phase tags in code comments.
- No tests or test scripts; Kam writes the tests ([[T-021_Kam_AI_Feature_Tests]]). Send him the route when it's merged.

**Done when:** for Matthew's and Carlos's real weeks, the route's numbers match their `DailyStats` documents by hand.

## Agreement with Hannah (do this first, it's a 10-minute message)

Agree on the exact field names in the table above and the shape of the reply. Then Hannah can write her prompt against it while you build the route.

## Checklist

- [ ] Read Hannah's T-019 stories and PR #71 folder for the format
- [ ] Field names agreed with Hannah
- [ ] Stories, cutoffs and 3 journeys written; Matthew agreed
- [ ] Route returns the numbers for a real roster
- [ ] Numbers checked by hand for Matthew and Carlos
- [ ] PR opened to `main`, reviewed by Matthew

## Related

- [[T-022_Team_Feedback_From_Coach_Roster]]: the overview.
- [[T-025_Team_Guardrails_And_Generation]]: Hannah, who uses both of your parts.
- [[T-026_Team_Insights_Save_And_View]]: Haley.
- [[T-023_Read_How_AI_Feedback_Works]]: background reading on how the AI feedback works today.
