---
id: T-022
title: "Coaching Dashboard: team feedback for the coach's roster, generated from sleep and resting heart rate"
area: Coaching Dashboard / AI
priority: Medium
status: DRAFT (for review with Matthew)
assignee: Esmeralda (blocking stories + P1), Matthew (design note), Hannah (P2 + team guardrails), Haley (P3 save + view), with Matthew
github_issue: "#77 (body drafted in [[Issue77_Team_Feedback_Draft]])"
created: 2026-11-25
updated: 2026-12-03
target: Sat 2026-12-05 (P2). The presentation is Mon 12-07.
---

# T-022: Team feedback for the coach's roster

> **Split into three owners (2026-12-03, Matthew).** Esmeralda asked to share the ticket. The phases now go to three people:
>
> | Who | Phases | What |
> |---|---|---|
> | **Esmeralda** | P0 stories, P1 | The reading, the **team blocking stories**, and the roster summary route: the per-athlete math, no Claude |
> | **Matthew** | Design note | The 1-2 page note, so Esmeralda can focus on the stories and a working route (changed 12-03) |
> | **Hannah** | P2 + team guardrails | The team prompt and the Claude call, plus the block/warn checks before the call, coded from Esmeralda's P0 stories |
> | **Haley** | P3 | The saved team document: its module and its schema doc (her `CoachInsights` pattern), the "Generate" button and the "Team feedback" view |
>
> - **Order.** Matthew's design note gates everyone: nobody writes code until it has been emailed (Dr. Jiang's 11-24 rule). Then P1 (Esmeralda), P2 (Hannah), and P3 (Haley) can overlap: Haley builds against P2's reply fields as the note defines them.
> - **The saved document.** The note proposes it (path, reply fields, who can read it). Haley writes the schema doc and the module in her PR, and Matthew reviews it there. This replaces the 11-26 decision that Esmeralda designs and owns it.
> - **Hannah's other work comes first.** Finish and merge PR #71 (T-019, [[PR71_Followup_Review]]) before P2. Henry's four uncoded athlete-card cases (C, E, L, K in `dataQuality.js`) are also Hannah's, but only **after Henry's PR #89 merges and after Dec 7**, so she doesn't edit the file he's still fixing.
> - **Haley's T-020 tuning** is unchanged; P3 is added to it.
> - Each person's section below is marked with their name. Everything else in the ticket still applies to all three.

> **Go-ahead (2026-12-01, Matthew).** Carlos agreed. PR #68 (closes #73) and PR #58 are merged into main. Esmeralda starts **P0 now**. **P1 code starts once the design note has been emailed** to Dr. Jiang's thread (Muhammad, Carlos, Matthew) and the group. Aim to send it by Wed 12-2. Branch from current main. She doesn't wait on Henry's PRs for P0 or P1. Only P2 needs his Claude call (PR #92, stacked on #89, still in review).

> **GitHub issues (2026-11-30).** Esmeralda opened three issues on 11-29. They're being cleaned up so the AI work runs as one phased issue:
> - **#77** "AI Feature on Team Builder" (blank) becomes **this ticket's issue**: renamed to "AI team feedback for the coach's roster", with the phase checklist as its body. The draft to paste is [[Issue77_Team_Feedback_Draft]]. The feature goes on **Team Insights**, not Team Builder.
> - **#73** (Team Builder roster from `useCoachRoster`) is the code already in PR #68, which isn't merged. Merge #68 with "Closes #73" before P1, because this ticket reuses the hook.
> - **#76** (save and load a coach's lineup in Firebase) is **on hold until next semester**. It isn't AI, it isn't needed for 12-05 or 12-07, and its new storage would need its own design note.
>
> **Chris (Nov 29) for P4:** resting HR against each athlete's own baseline (about 10% above it is worth a look); a short night most of the roster shares (late bus back from an away game) is a schedule event, not an individual problem; poor sleep is worded as "worth a conversation", never an accusation. Chris records with a WHOOP, so his days only reach `DailyStats` if someone imports them (open question 8).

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

| | Henry (T-017) | Haley (T-020) | **Esmeralda, Hannah, Haley (this ticket)** |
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

### P0 (Esmeralda): Read and write the blocking stories (before any code)
- [ ] Do the reading in T-023.
- [ ] **Write the user stories for when team feedback must be blocked or warned**, the way Hannah does for the athlete card in [[T-019_Coach_AI_Guardrail_User_Stories]]. Read T-019 first and reuse its format:
  - "As a coach, when [what happened], I want the team feedback to [block / warn / allow], so that [why]."
  - Then three lines under each story: **How we could tell** (which `DailyStats` field or roster fact), **Decision** (Block / Warn / Allow), **What the coach sees** (the exact sentence).
  - Cases to start from. These are roster cases, different from T-019's:
    - the roster is empty
    - too few athletes have a usable week
    - one athlete has no sleep data all week
    - most of the roster's data is old (nobody synced this week)
    - an athlete removed the coach but is still on the roster list
    - the roster is test accounts with no data
  - **Don't rewrite T-019's cases.** What makes one athlete's day or week unusable (watch off overnight, charging, and so on) is Hannah's. Point to her story.
  - Add 3 short journeys (normal, blocked, warned) and a status table, like T-019.
  - These stories answer open question 5. The numbers come from the stories, not from a guess in code.
  - **Hannah codes these stories** in P2, so write each "How we could tell" line as something code can check.
- [ ] Share the stories with Matthew. He puts their decisions into the design note.
- **Done when:** the stories are shared and Matthew has agreed to them.

**The design note (Matthew, changed 12-03).** Matthew writes the 1-2 page note himself: what the coach sees, the route, what is sent to Claude, the reply fields, a proposal for the saved team document (path, fields, who can read it), the stories' decisions, and answers to the open questions below. He emails it to Dr. Jiang's thread and the group. No one's code starts before it goes out.

### P1 (Esmeralda): Roster summary (no Claude)
- [ ] One server route for the signed-in coach's roster and one week, for example `GET /api/coach/team-summary?windowEnd=YYYY-MM-DD`.
  - Get the roster, then **one `authorize(...)` call for the athlete ids**, before reading any `DailyStats`. An athlete the coach can't access is left out, not shown as an error.
  - `windowEnd` defaults to yesterday and can never be later than yesterday. The feedback **always covers the 7 days ending on it** (decided). A month or a semester are possible later lengths, not built now.
  - **Whole roster.** The athletes ticked on the Team Insights page don't change team feedback for now.
- [ ] Per athlete, worked out **in code**, not by Claude:
  - days with sleep data, days with resting heart rate data (out of 7)
  - average sleep, and nights under 6 hours
  - average resting heart rate, and the change across the week
- [ ] An athlete with too few days is marked "not enough data" and gets no averages. "Too few" comes from your P0 stories.
- **Done when:** for Matthew's and Carlos's real weeks, the route's numbers match their `DailyStats` documents by hand.

### P2 (Hannah): Basic generation and team guardrails (target Sat 12-05)
- Starts after PR #71 is merged and the design note is emailed. Builds on Esmeralda's P1 route and Henry's Claude client (PR #92).
- [ ] **Team guardrails:** code Esmeralda's P0 stories as checks that run **before** the Claude call. A Block returns the story's sentence and makes no call; a Warn makes the call and returns the warning with the feedback.
- [ ] A team prompt in its own file. It gets the P1 numbers only, never raw `DailyStats`.
- [ ] **One Claude call per roster per week.** Athletes marked "not enough data" are left out of the call and counted.
- [ ] Fixed reply fields, checked on the server before use. Starting proposal: `teamSummary` (a short paragraph), `sleep` (a list of points), `restingHeartRate` (a list of points). Settle the names in the design note.
- [ ] Resting heart rate is compared to **the athlete's own week**, never to another athlete.
- [ ] Real athlete names may be sent to Claude **for now**, because the roster is only Matthew and the co-leads. This is not settled for production (open question 4).
- [ ] Record the tokens and cost of each call.
- **Done when:** the route returns Claude's team feedback for a real roster (Matthew and Carlos on it), and the cost per roster is written down. **This is the Dec 5 deliverable.** It can be shown from the route's response if the page isn't ready.

### P3 (Haley): Save it and show it on Team Insights (bonus for 12-07, otherwise after)
- [ ] **Schema doc** for the team document, in the same shape as `docs/coach-insights-schema.md`: the path, each field with its type, and who can read it. Start from the design note's proposal.
- [ ] **Module** that reads and writes it, like your `CoachInsights` module. Hannah's P2 route calls it to save.
- [ ] Save the result as that team document, so reloading the page doesn't call Claude again. Starting suggestion for the path: `Users/{coachUid}/TeamInsights/{windowEnd}`. It is a new collection that holds the generated feedback, not a copy of the health numbers; `CoachInsights` doesn't change.
- [ ] **Generation starts from a "Generate" button**, never on page load (Matthew, 2026-11-26). Opening the view only reads the saved document.
- [ ] A "Team feedback" view mode on `/team-insights`: the summary, the sleep and resting heart rate points, each named athlete linking to their Athlete Info page, and the "not enough data" list.
- [ ] States to show: loading, no feedback yet, not enough athletes with data, error.
- **Done when:** a coach opens the view, sees the saved feedback, and a reload makes no new Claude call.

### P4 (later): Tune with Chris's notes
- Thresholds come from [[Chris_Advice_Notes]], the same source Haley uses, so the team view and the athlete card don't disagree.
- Use Haley's method from T-020: fixed weeks, before and after, side by side.

## Kept separate from the athlete card (T-017, T-020)

- **Different files.** Henry's coach prompt and Haley's tuning of it (`docs/coach-prompt-tuning.md`) stay as they are. Team feedback has its own prompt file, route and component.
- **Different saved data.** Team feedback never reads or writes `CoachInsights`. Athlete insights can be cleared and regenerated at any time without affecting the team view.
- **Shared, and nothing else:** the thresholds in [[Chris_Advice_Notes]] (from P4), and the Claude call setup (open question 2).

## Open questions (answer in the design note)

1. **Which `DailyStats` reader?** **Answered 12-01:** PR #58 is merged, so build on `server/integrations/firebase/teamDailyStats.cjs` on main. Don't write another one.
2. **The Claude call and the key.** Henry owns the first Claude call on the dashboard server and his own key. **Proposed 12-01:** reuse his Claude client from PR #92 once it merges. Settle the key in the note.
3. **How the coach picks which week.** Proposal, waiting on Matthew's OK: the end date of the range already picked on Team Insights is `windowEnd` (capped at yesterday), and the start date is ignored. With no range picked, the view uses yesterday. The view must say which 7 days it covers, because the picked range can be shorter or longer.
4. **Names sent to Claude in production.** Ask Dr. Jiang: may athlete names be sent to Claude, or do we send "Athlete 1, Athlete 2" and map the names back on the server? The same question is still open for saving athletes' health data. It doesn't block P2.
5. **How many days make "enough data"** for one athlete, and **how many athletes** with a usable week are needed before a team call is made? Your P0 stories answer this.
6. **What counts as a resting heart rate change worth mentioning?** A stated rule (for example, the last 3 days against the earlier 4, 5 bpm or more) is easier to defend than leaving it to Claude.
7. **When an athlete leaves the roster,** is the saved team document dropped?
8. **Demo roster.** Which coach account do Matthew and Carlos sit under, and do the test athletes (no data) stay on it? Chris (a WHOOP user, not on the app) joins only if his export is loaded into a test account's `DailyStats` with `source: "whoop"`.

### Decided (2026-11-26, Matthew)

- ~~**Esmeralda designs and owns the saved team document.**~~ Replaced 12-03: Matthew proposes it in the design note, Haley writes the schema doc and module, Matthew reviews Haley's PR.
- **A fixed 7 days.** Longer ranges (a month, a semester) are future work. Whole roster is the working rule until Matthew says otherwise.
- **A "Generate" button** starts generation. Nothing is generated on page load.
- **Real names may be sent to Claude for the demo**, because the roster is only Matthew and the co-leads.
- **Esmeralda writes the blocking user stories for team feedback**, modeled on T-019. (12-03: Hannah codes them in P2.)

### Decided (2026-12-03, Matthew)

- The ticket is split: Esmeralda P0 stories + P1, Matthew the design note, Hannah P2 + team guardrails, Haley P3 (save + view).
- Hannah finishes PR #71 first. Henry's four uncoded cases (C, E, L, K) are hers after #89 merges and after Dec 7.

## Rules

- **Real data only.** No mock athletes. Missing data stays missing.
- **Reuse, don't copy:** `useCoachRoster` (or the same `getUsers` call), and whichever `DailyStats` reader question 1 picks.
- **Every route has one `authorize(...)` line** (copy `server/modules/metrics/routes.js`). Never decide access from a user id in the query.
- **The API key stays on the server** and is never committed.
- **No tests or throwaway scripts in this ticket.** Kam writes the tests ([[T-021_Kam_AI_Feature_Tests]]). Send him the route and the view's states when P1 is merged.
- No ticket or phase tags in code comments.

## Progress checklist

| Phase | Owner | Status | Branch / PR |
|---|---|---|---|
| Before P1: merge PR #68 (closes #73) | Esmeralda | Done (merged by 12-01) | PR #68 |
| P0 Read, blocking stories | Esmeralda | In progress (Carlos OK 12-01) | #77 |
| Design note (gates all code) | Matthew | Not sent | — |
| P1 Roster summary | Esmeralda | Not started | — |
| P2 Basic generation + team guardrails (12-05) | Hannah | Not started; after PR #71 merges | — |
| P3 Schema doc, module, Team Insights view | Haley | Not started | — |
| P4 Tune with Chris's notes | Later | Later | — |

## Related

- [[Esmeralda_Branch_Review_And_Placement_Options]]: what her branch does today, with screenshots.
- [[T-023_Read_How_AI_Feedback_Works]]: the reading for P0.
- [[T-019_Coach_AI_Guardrail_User_Stories]]: Hannah's blocking stories for the athlete card, the model for yours.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: Henry's athlete card and the first Claude call on the server.
- [[T-020_Coach_Prompt_Tuning_With_Chris]]: Haley's tuning of the athlete card.
- [[Sprint_2026-11-25_to_12-10]]: the current sprint.
