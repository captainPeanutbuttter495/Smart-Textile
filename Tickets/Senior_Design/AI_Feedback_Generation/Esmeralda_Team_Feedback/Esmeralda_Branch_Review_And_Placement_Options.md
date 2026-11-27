---
title: "Esmeralda's branch: what she built, where it lives, and where team AI feedback could go"
branch: esmeralda/team-builder/ai-insights (PR #68, coaching-dashboard)
reviewed: 2026-11-26
status: For discussion with Matthew. Nothing here is decided or sent.
related: "[[T-022_Team_Feedback_From_Coach_Roster]]"
---

# Esmeralda's branch: review and placement options

## Short version

- Her branch changes **one card on one page**: the Mini Team Builder on the Coach Dashboard (`/coach`). The roster list in that card is now real (from `/api/getUsers`). Everything else on the page is still mock.
- There is **no AI and no health data** on her branch yet. Roster rows show a fixed "On roster" and a dash for position.
- **Recommended place for team feedback:** a new full-width "Team Feedback" card on `/coach`, directly under her Mini Team Builder (option A below). It is her area, it is the first page a coach sees, and it doesn't touch Carlos's Team Insights page.
- **Recommended deliverable:** the team sleep + resting heart rate feedback (deliverable 2 below). It is the only option that gives her professor a real Claude response from her own feature without waiting for Henry's card.
- The main thing in the way: the dashboard server **cannot read DailyStats yet** and has **no Claude call yet**. Both are Henry's work (not merged). This has to be settled before she starts.

## How it was run

- Checked out `esmeralda/team-builder/ai-insights` in `C:/Users/mbg91918/coaching-dashboard` (2 commits on top of `main` at 2db2ad5, 7 files, +493 lines).
- API: `npm run dev:api:data-switch` (port 3000, local mode: Firebase sign-in required, role checks skipped). Web: `npm run dev` (port 5173).
- Signed in as the test coach "Andrew Rivers".
- `GET /api/getUsers?coachId=…` returned 200 and the card showed 13 athletes.
- Her tests, run once: `server/tests/teamRoster.test.mjs` 10 of 10 pass; `src/__tests__/teamRoster.test.js` and `toBuilderAthlete.test.js` 18 of 18 pass.

## What she built

| File | What it does | Used by the app? |
|---|---|---|
| `src/features/coach-dashboard/hooks/useCoachRoster.js` | Loads the signed-in coach's athletes from `/api/getUsers?coachId=`. Returns `{ athletes, loading, error }`. | Yes, by the Mini Team Builder |
| `src/features/coach-dashboard/utils/toBuilderAthlete.mjs` | Turns a server user into a card row. Position is "—" and status is "On roster", because the server sends neither. | Yes |
| `src/features/coach-dashboard/components/MiniTeamBuilderCard.jsx` | Uses the real roster instead of mock `builderRoster`. Adds a roster status line and a "Clear field" button on the card and in the editor pop-up. | Yes |
| `src/features/coach-dashboard/utils/TeamRoster.mjs` | Add and remove rules for a roster, with removal reasons (Injured, Left the team, …). | **No.** Tested, but no component calls it. |
| 3 test files | Tests for `TeamRoster` (twice: node and vitest) and `toBuilderAthlete`. | — |

### Screenshots

The Coach Dashboard. Her card is "Mini Team Builder"; the roster count on the right (13) is real. The KPI row above it is mock ("Total Athletes 12" does not match the real 13).

![](screenshots/01_coach_page_top.jpg)

The card with the real roster list on the right. Each row shows "—" and "On roster". The players on the field are still the mock "Starting XI".

![](screenshots/02_team_builder_card_real_roster.jpg)

The editor pop-up (pencil button), with the same real roster in the sidebar.

![](screenshots/03_editor_popup.jpg)

The editor after "Clear field".

![](screenshots/04_editor_after_clear_field.jpg)

The main card after its own "Clear field". Nothing is saved: a reload brings the mock lineup back.

![](screenshots/05_card_after_clear_field.jpg)

## Pages affected

Only `/coach`. On that page:

| Part of `/coach` | Real or mock today |
|---|---|
| Mini Team Builder: roster list and count | **Real** (her change) |
| Mini Team Builder: teams ("Starting XI", "Bench Unit", "Recovery Group"), lineup, positions | Mock |
| KPI row (Total Athletes, Avg Resting HR, Avg Sleep, Avg VO2 Max) | Mock |
| Team Cardio Load, Recovery Risk Matrix, Team Sleep Duration, Team VO2 | Mock |
| Coach Panel: Recent Activity, Athletes to Check On, Top Risk Athletes, Team Injury Risk, Team Recovery | Mock |

`/team-insights` and `/info` are not changed by her branch. Team Insights already calls the same `/api/getUsers` route on its own.

## Where team feedback could live

### A. New card on `/coach`, under the Mini Team Builder (recommended)

- **For:** her feature area and her hook (`useCoachRoster`) are already there. It is the coach's home page. A full-width row has room for a paragraph of feedback plus a per-athlete list. No other student's code is touched: one new component and one new grid row in `CoachDashboard.jsx`.
- **Against:** the page is mostly mock, so one real card sits among fake numbers, and the real feedback may disagree with the mock KPIs next to it (mock "Avg Sleep 7.3 h"). The grid is a fixed two-column layout, so the new row needs a small layout change.

### B. Inside the Team Builder roster rows (her 11-25 idea)

- **For:** smallest visible change. The "On roster" text is already a placeholder for a status, so a real one drops in.
- **Against:** a row holds two or three words, not feedback. It is per athlete, not team-level, so on its own it does not show "AI feedback" to her professor. Good as an add-on to A, not as the feature.

### C. Replace the mock "Athletes to Check On" card in the Coach Panel

![](screenshots/06_coach_panel_athletes_to_check_on.jpg)

- **For:** the card already says "placeholder: later driven by alert rules". "Who needs attention" is exactly what it is for.
- **Against:** a narrow column, one line per athlete, no room for a team summary. It sits next to "Top Risk Athletes" and "Team Injury Risk", which are mock scores (91, 87, …) that would contradict real feedback.

![](screenshots/07_coach_panel_top_risk.jpg)

### D. On `/team-insights`

![](screenshots/08_team_insights.jpg)

- **For:** the page is already real: real roster, athlete checkboxes and a date range. Feedback could follow the coach's selection ("these 5 athletes, this week").
- **Against:** it is Carlos's page (about 500 lines, with caching and snapshot logic), so merge risk is highest here. It is heart rate only today. Its health reads are switched off in the local Boracle mode. It is not the page her existing work is on.

### E. Its own page

- **For:** no conflicts with anyone.
- **Against:** a new nav item and route for one card, and the least visible option. Not worth it for a first version.

### For reference: Athlete Info (`/info`)

This is where Henry's individual AI card goes (one athlete, 7 days). Team feedback does not belong here, but each athlete in the team card should link here.

![](screenshots/09_athlete_info.jpg)

## Data check for the sleep + RHR idea

| Question | Answer |
|---|---|
| Where is the real data? | `Users/{uid}/DailyStats/{date}`, written by the mobile app. Each day has `sleep` (`totalMinutes`, `efficiency`, `deep`, `light`, `rem`, `wake`, `bedTime`, `wakeTime`) and `restingHeartRate`. Missing values are saved as null. |
| Same Firebase project as the dashboard? | Yes, `coach-student-invite`. |
| Can the dashboard server read DailyStats today? | **No.** Neither `main` nor her branch has a DailyStats reader. Henry's branch (`dashboard-henry-locke`, not merged) adds `server/integrations/firebase/dailyStats.js` and `GET /api/athletes/:athleteId/daily-stats`, and it has the `orderBy(FieldPath)` bug found on 11-23. |
| Can the browser read it directly? | No. The Firestore rules make DailyStats owner-only. A coach's read has to go through the server with `authorize(...)`. |
| Does the dashboard server call Claude today? | **No.** No Anthropic dependency on `main` or her branch. Henry's T-017 P4 is the first one planned. |
| Are real athletes on a coach's roster? | The test coach's roster lists "Matthew Garcia" and "david brown" next to test athletes. I did not check whether those accounts have DailyStats days. You and Carlos still need to be on the coach account used for the demo. |

## Deliverable options for her

### 1. Real status on each roster row (no AI)

- **What the coach sees:** instead of "On roster", each row says how much data the athlete has this week, for example "6 of 7 days" or "No watch data".
- **Depends on:** a DailyStats read on the server.
- **What her professor sees:** real data on the roster, but no AI.

### 2. Team sleep + RHR feedback (your idea, recommended)

- **What the coach sees:** a "Team Feedback" card for the last 7 days. A short team read ("sleep is short across the roster on weekdays"), then per athlete: average sleep, and whether resting heart rate moved in a way worth a look. Athletes with too little data are listed as such and left out of the AI call.
- **How it works:** one server route gets the roster, authorizes the athlete ids once, reads each athlete's 7 days of `sleep` and `restingHeartRate`, and sends only those numbers to Claude in **one call per roster per week**. The result is saved so reloading the page does not call Claude again.
- **Depends on:** a DailyStats read on the server, an Anthropic key and the Claude call set up on the dashboard server, and a place to save the result.
- **What her professor sees:** AI feedback generated by her feature, on real athletes, on the dashboard.
- **Relation to T-022:** this is T-022's step 3 (team summary) pulled forward, reading raw sleep and RHR numbers instead of saved individual insights. T-022 as drafted says the opposite order, so the ticket would need rewriting.

### 3. Roll-up of saved individual insights (T-022 as drafted)

- **What the coach sees:** each athlete's `needsAttention` item from their saved individual insight.
- **Depends on:** Henry's P4 (about Wed 12-2) and Haley's `coachInsights` module (PR #67). Makes no Claude call of its own.
- **What her professor sees:** AI text on the roster, but generated by Henry's feature, and only after 12-2. Too late and too indirect to be her main deliverable; a good follow-up to option 2.

## Open questions for our discussion

1. **Who writes the DailyStats read she needs?** Wait for Henry's (bug fix + merge), or she writes a small reader for just `sleep` and `restingHeartRate` over 7 days? Two readers of the same collection is the risk.
2. **Where does the Claude call live and whose key is it?** Henry owns his own Anthropic key for T-017. Does she get her own, and does her route share his setup once it exists?
3. **Guardrails.** Hannah's stories (T-019) define when feedback must not run. The team card needs a simple version at least: how many days of sleep and RHR make an athlete "enough data"? A wrong RHR comment from two days of data is the easy way for this to look bad in a demo.
4. **What counts as a meaningful RHR change?** Give Claude a rule to follow (for example: last 3 days against the earlier 4, a difference of 5 bpm or more), or let it judge? A stated rule is easier to defend to Dr. Jiang and to Chris.
5. **Where is the result saved?** A team document per coach per week, similar to `CoachInsights`. That is a schema addition, so Haley should see it.
6. **Design note first.** Dr. Jiang's 11-24 rule: a new feature goes out as a design note to the group before it is built. This applies here.
7. **Carlos's OK** on Esmeralda joining the AI work and on a new card on `/coach`.
8. **Demo roster.** Which coach account do you and Carlos sit under, and do the test athletes (no data) stay on it? They would all show as "no data", which is honest but noisy.

## Recommendation

Build **deliverable 2 in place A**: a "Team Feedback" card under the Mini Team Builder on `/coach`, fed by one team route that reads 7 days of sleep and resting heart rate per athlete and makes one Claude call per roster per week. Add **B** (a short status on each roster row, from the same route) only if there is time. Keep **deliverable 3** as the follow-up after Henry's card is merged.

Before she starts, settle questions 1, 2 and 3; the rest can be answered in the design note.
