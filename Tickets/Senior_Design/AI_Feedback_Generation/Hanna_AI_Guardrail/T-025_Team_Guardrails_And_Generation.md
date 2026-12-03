---
id: T-025
title: "Coaching Dashboard: team feedback guardrails and Claude generation"
area: Coaching Dashboard / AI
priority: High
status: Ready (after PR #71 merges)
assignee: Hannah, with Matthew
parent: T-022
github_issue: "#77 (umbrella)"
created: 2026-12-03
updated: 2026-12-03
target: Working generation by Sat 12-05. The presentation is Mon 12-07.
---

# T-025: Team guardrails and generation

> Part of [[T-022_Team_Feedback_From_Coach_Roster]], split three ways on 2026-12-03. **Esmeralda** ([[T-024_Team_Blocking_Stories_And_Roster_Summary]]) writes the blocking stories and the route that works out the numbers. **You** turn her stories into checks and her numbers into Claude feedback. **Haley** ([[T-026_Team_Insights_Save_And_View]]) saves the result and shows it.

> **First:** finish and merge your PR #71 (the athlete-card stories, see [[PR71_Followup_Review]]). Then start here.
>
> **Later, not part of this ticket:** finishing the athlete-card guardrails in Henry's `checkCoachData` (the case A bug, cases C, E, L, the K change, and your sentences) is [[T-027_Athlete_Card_Guardrail_Fixes]]. It's yours **after Henry's PR #89 merges and after Dec 7**.

## What the feature does

A coach opens Team Insights, presses **Generate**, and reads AI feedback about how the **whole roster** slept this week and whether anyone's resting heart rate moved.

```
Esmeralda's stories ──► your guardrails
Esmeralda's numbers ──► your prompt ──► Claude ──► Haley's module (saved) ──► Haley's screen
```

**The model to copy:** Henry's athlete-card route in PR #92 does the same thing for one athlete. Read these before you start:
- `server/modules/athletes/routes.js` (the `router.post` route): the flow below.
- `server/modules/athletes/coachInsight.js`: the prompt builder `buildCoachPrompt`, the reply checker `parseCoachReply`, and `cacheMatches`.

## The route

`POST /api/coach/team-insights/generate?windowEnd=YYYY-MM-DD`

It runs in this order:

1. **Saved already?** Read this coach and week with Haley's `getTeamInsight(coachUid, windowEnd)`. If it exists and the input days haven't changed, return it. **No Claude call.**
2. **Get the numbers.** Use the same code as Esmeralda's route (call her function directly; don't make an HTTP call to her route).
3. **Team guardrails.** Run Esmeralda's stories as checks:
   - **Block:** save a `blocked` result with the story's sentence as the reason, return it, and **make no Claude call**.
   - **Warn:** go on, and keep the warning sentences to save with the feedback.
   - Put the checks in their own function (for example `checkTeamData(summary)`), like Henry's `checkCoachData`.
4. **Generate.**
   - **Prompt:** a team prompt in its own file. It gets only Esmeralda's numbers, never raw `DailyStats`. Athletes marked `notEnoughData` are left out and only counted. Resting heart rate is compared to **the athlete's own week**, never to another athlete. Never guess a cause (partying, drinking); say "worth a check-in".
   - **Call:** **one Claude call per roster per week**, model `claude-haiku-5-5` (the same as Henry's).
   - **Check the reply** on the server before using it. Fixed fields: `teamSummary` (a short paragraph), `sleep` (a list of points), `restingHeartRate` (a list of points). Reject anything else, like Henry's `parseCoachReply`.
5. **Save** with Haley's `saveTeamInsight(coachUid, windowEnd, {...})`: the reply fields, the level (`ok` / `warn` / `blocked`), reasons and warnings, the athletes left out, the model and the token counts.
6. **Return** what was saved.

**Access:** one `authorize(...)` call for the roster's athlete ids, as in `server/modules/metrics/routes.js`. Never decide access from an id in the query.

## The Claude setup (from Henry's PR #92)

The "Claude client" is small. In #92 it is:
- the `@anthropic-ai/sdk` package in `package.json`, and
- about 15 lines in Henry's `server/modules/athletes/routes.js` (`getAnthropicClient`) that read `ANTHROPIC_API_KEY` from the server's `.env` and create the client.

**What you do:**
- Move those lines into one small shared file (for example `server/integrations/anthropic/client.js`) that both Henry's route and yours use. Tell Henry so he imports it too. Don't keep two copies.
- **The key:** put your own key in your local `server/.env`. Never commit it. Matthew decides whether you use your own key or a shared team key.
- #92 isn't merged yet. Until it is, branch from #92, or write the prompt and reply checker first and add the call when it lands.

## Agreements (do these first, they're short messages)

1. **With Esmeralda:** the exact field names her numbers come in (`sleepDays`, `avgSleepMinutes`, `shortNights`, `avgRestingHr`, `restingHrChange`, `notEnoughData`, …). Then you write the prompt while she builds the route.
2. **With Haley:** the saved fields and her two function names, `getTeamInsight` and `saveTeamInsight`. Then she builds the module and the screen while you build the call.

## How you know it worked

- **The route's reply** shows the feedback fields plus the model and token counts.
- **The Firebase console** shows the new document at `Users/{coachUid}/TeamInsights/{windowEnd}` (once Haley's module is in).
- **A second call** for the same week returns the saved result and makes no new Claude call.
- Until Haley's module is ready, the route's reply alone is enough for the 12-05 target.

## Rules

- The API key stays on the server and is never committed.
- Real athlete names may be sent to Claude **for now** (the roster is only the leads). Not settled for production.
- No ticket or phase tags in code comments.
- No tests or test scripts; Kam writes the tests ([[T-021_Kam_AI_Feature_Tests]]).

**Done when:** a real roster (Matthew and Carlos on it) returns real Claude team feedback, a blocked roster returns its sentence with no call, and the **cost per roster** is written in the PR.

## Checklist

- [ ] PR #71 merged
- [ ] Field names agreed with Esmeralda; saved fields and function names agreed with Haley
- [ ] `checkTeamData` coded from Esmeralda's stories
- [ ] Team prompt file and reply checker
- [ ] Shared Claude client file, used by Henry's route and yours
- [ ] Route generates, saves through Haley's module, and serves the saved result on a second call
- [ ] Cost per roster written down
- [ ] PR opened to `main`, reviewed by Matthew

## Related

- [[T-022_Team_Feedback_From_Coach_Roster]]: the overview.
- [[T-024_Team_Blocking_Stories_And_Roster_Summary]]: Esmeralda's stories and numbers.
- [[T-026_Team_Insights_Save_And_View]]: Haley's module and screen.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: Henry's athlete card, the model for this route.
- [[Chris_Advice_Notes]]: wording rules for later tuning.
