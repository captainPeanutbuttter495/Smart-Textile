---
title: "Slide 13: Proposed, team feedback from the roster"
deck: "Coach AI Feedback: Status and Sprint to Dec 7 (2026-11-25)"
slide: 13
created: 2026-11-25
---

# Slide 13: Proposed, team feedback from the roster

## The one thing to get across

**This is a proposal, not a decision.** The individual card gives feedback for one athlete. This would do the same for the coach's whole roster, built **on top of** the individual card instead of as a second AI system. Esmeralda would build it, if Carlos agrees.

## Why it's on the slide

- Esmeralda already works on the roster. Her Team Builder card on the Coach Dashboard now loads the coach's **real** athletes (her PR #68, `useCoachRoster`).
- The dashboard has team cards that are still mock data. "Athletes to check on" even says "Mock data… Replace with an API call".
- So the next natural step is: once each athlete has a check and a saved insight, show them **for the whole roster at once**.

## The three steps (left to right)

### 1. Team data check (no AI)
- Runs **Henry's data check** (`checkCoachData`, the block / warn / ok rules from Hannah's stories) for every athlete on the coach's roster, for one week.
- The card says something like "**9 of 12 have enough data this week**", then lists who's blocked or warned and why ("only 3 of 7 days recorded").
- **No Claude call.** It can start as soon as Henry's check exists; it doesn't need his card.

### 2. Team roll-up (no AI)
- Reads each athlete's **saved** insight for that week (Haley's `CoachInsights`).
- Lists everyone whose `needsAttention` isn't empty (the part of the coach card that flags concerns, slide 7), with a link to their Athlete Info page.
- **Still no Claude call.** It only shows insights that already exist; an athlete with none shows "No insight yet".
- Waits on Henry's card (the Wed 12-2 check-in).

### 3. Team summary (later, grey on purpose)
- **One** Claude call per roster per week, for a short team-level read, for example "most of the members slept under 7 h after Tuesday's session".
- It's sent the athletes' **saved summaries**, not their raw data, so it's small and cheap.
- Blocked athletes are left out and counted ("3 athletes had too little data").
- **Not in this sprint.** It's on the slide so steps 1-2 are built to leave room for it.

## Why build it this way (if someone asks "why not just send the whole team to Claude?")

- **Same rules everywhere.** The team view uses the same data check and the same saved insights as the athlete card, so they can't disagree.
- **Cost stays flat.** Steps 1-2 make no Claude calls at all. Step 3 is one call per team per week, not one per athlete.
- **Guardrails carry over.** An athlete without enough data is already blocked by Hannah's rules, so bad data never reaches the team summary.

## What isn't decided

- **Whether Esmeralda joins.** On 11-24 we agreed she, Zach and Jamie join only if Carlos says yes.
- **Which page.** Either the **Coach Dashboard** (`/coach`, next to her Team Builder, replacing the mock "Athletes to check on" card) or **Team Insights** (`/team-insights`, using the athletes and dates the coach picks there).
- **"Team" means the whole roster for now.** A coach has one roster. The Team Builder's groups ("Starting XI", "Bench Unit") are still mock, so per-group feedback would need real groups first.

## A 45-second version you can read out

> "Last one is a proposal. Everything so far is feedback for one athlete. Esmeralda's been working on the roster, and her Team Builder already loads the coach's real athletes. So the idea is a team view, built on top of the individual card.
> Step one runs Henry's data check for everyone on the roster: '9 of 12 have enough data this week', and who's missing data and why. No AI.
> Step two reads each athlete's saved insight and lists anyone the card flagged as needing attention. Still no AI.
> Step three, later, is one AI summary for the whole team, sent the saved summaries, not raw data.
> Because it reuses the same rules and saved results, the team view can't contradict an athlete's card, and the cost doesn't grow with the roster. This depends on Carlos, so nothing's assigned yet."

## Questions you might get

- **"Why not have Claude read the whole team's data directly?"** Twelve athletes × 7 days is a big, expensive prompt, and it would skip the guardrails. Summarising the saved per-athlete results is cheaper and keeps the rules in one place.
- **"Can it be per group, like the starting lineup?"** Not yet. Groups are mock data in the Team Builder. Real groups would come first.
- **"When could it be ready?"** Step 1 could start now. Step 2 follows Henry's card (12-2). Step 3 is after this sprint.

## Sources

- Ticket draft: [[T-022_Team_Feedback_From_Coach_Roster]]
- Roster call: `GET /api/getUsers?coachId=…` (`server/modules/users/routes.js`), used by `useCoachRoster` (Esmeralda's PR #68) and `src/pages/TeamInsights.jsx`
- Mock cards: `src/features/coach-dashboard/data/athletesToCheckOn.js`, `data/roster.js`
