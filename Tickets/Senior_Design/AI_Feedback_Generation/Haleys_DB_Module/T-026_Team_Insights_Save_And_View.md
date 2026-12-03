---
id: T-026
title: "Coaching Dashboard: save the team feedback and show it on Team Insights"
area: Coaching Dashboard / Database + Frontend
priority: High
status: Ready
assignee: Haley, with Matthew
parent: T-022
github_issue: "#77 (umbrella)"
created: 2026-12-03
updated: 2026-12-03
target: Module first, then the screen. The screen is a bonus for Mon 12-07.
---

# T-026: Save the team feedback and show it

> Part of [[T-022_Team_Feedback_From_Coach_Roster]], split three ways on 2026-12-03. **Esmeralda** ([[T-024_Team_Blocking_Stories_And_Roster_Summary]]) works out the numbers. **Hannah** ([[T-025_Team_Guardrails_And_Generation]]) checks them and gets the feedback from Claude. **You** save it and show it.
>
> Your prompt tuning ([[T-020_Coach_Prompt_Tuning_With_Chris]]) is unchanged; this is added to it.

## What the feature does

A coach opens Team Insights, presses **Generate**, and reads AI feedback about how the **whole roster** slept this week and whether anyone's resting heart rate moved.

```
Esmeralda's numbers ──► Hannah's route ──► Claude ──► your module (saved) ──► your screen
```

**It's the same work you did for Henry's athlete card**, with two differences:

| | Athlete card (done) | Team feedback (this ticket) |
|---|---|---|
| What's saved | One insight about one athlete | One feedback about the coach's whole roster |
| Keyed by | The athlete and the week | The **coach** and the week |
| Who calls your module | Henry's route | Hannah's route |
| The screen | Henry built `CoachInsightCard.jsx` | **You build it** |

Team feedback never reads or writes `CoachInsights`, so nothing you built for the athlete card changes.

## Part 1: Schema doc and module

**Schema doc:** `docs/backend/team-insights-schema.md`, in the same shape as your `docs/backend/coach-insights-schema.md`.

- **Path:** `Users/{coachUid}/TeamInsights/{windowEnd}`, one document per coach per week.
- **Fields** (starting proposal; settle the list with Hannah):

| Field | Type | Meaning |
|---|---|---|
| `windowStart`, `windowEnd` | string `YYYY-MM-DD` | The 7 days covered |
| `status` | `"generated"` or `"blocked"` | Whether Claude was called |
| `level` | `"ok"`, `"warn"` or `"block"` | From Hannah's guardrails |
| `reasons` | string[] | Why it was blocked (empty when generated) |
| `warnings` | string[] | Warnings shown with the feedback |
| `teamSummary` | string or null | The short paragraph |
| `sleep` | string[] or null | Sleep points |
| `restingHeartRate` | string[] or null | Resting heart rate points |
| `athletesIncluded` | `{ uid, name }`[] | Who the feedback covers, for the links |
| `notEnoughData` | `{ uid, name }`[] | Who was left out |
| `daysUsed` | per athlete, the dates and `syncedAt` used | So a reload can tell nothing changed (like your `CoachInsights` cache) |
| `model`, `inputTokens`, `outputTokens` | string, integer | Cost tracking |
| `createdAt` | timestamp | When it was saved |

- **Who can read it:** only that coach, through the server. Write it down in the doc as you did for `CoachInsights`.

**Module:** `server/integrations/firebase/teamInsights.js`, built like your `server/integrations/firebase/coachInsights.js`.

- `saveTeamInsight(coachUid, windowEnd, input)`: checks the fields and writes the document. Hannah's route calls it.
- `getTeamInsight(coachUid, windowEnd)`: reads it, or returns `null`.
- Wire it into `server/dependencies.js` the same way `coachInsights` is.

**Add one read route for your screen:** `GET /api/coach/team-insights?windowEnd=YYYY-MM-DD`. It only reads the saved document and never calls Claude. It uses the same `authorize(...)` line as the other coach routes. (Generating is Hannah's `POST` route.)

## Part 2: The screen on Team Insights

On `/team-insights` (`src/pages/TeamInsights.jsx`):

1. **A "Team feedback" button** next to the existing view toggles (`compare`, `team-overlay`, `team-grid`, `team-avg`). That's the only change to that file: one button and one conditional render of your own component.
2. **Your component** (for example `src/features/team-insights/components/TeamFeedbackCard.jsx`). Use Henry's `CoachInsightCard.jsx` in PR #92 as the pattern. It shows:
   - the team summary paragraph;
   - the sleep points and the resting heart rate points;
   - each athlete named, linked to their Athlete Info page;
   - the "not enough data" list;
   - the warnings, when the level is `warn`;
   - the blocked sentence, when the status is `blocked`;
   - which 7 days it covers.
3. **A "Generate" button** that calls Hannah's `POST` route. **Opening the view only reads** the saved document (your `GET` route). Nothing is generated on page load.
4. **States:** loading, no feedback yet (with the Generate button), blocked, and error.

## Agreement with Hannah (do this first, it's a short message)

Agree on the saved fields above and your two function names. Then you build the module and the screen while she builds the Claude call. Until her route is ready, test your screen with a document you save by hand through your module.

## Rules

- `null`, never `0`, for anything missing.
- No mock athletes on the screen.
- No ticket or phase tags in code comments.
- No tests or test scripts; Kam writes the tests ([[T-021_Kam_AI_Feature_Tests]]).

**Done when:** a coach opens the Team feedback view, sees the saved feedback, presses Generate for a new week, and a reload makes no new Claude call.

## Checklist

- [ ] Saved fields and function names agreed with Hannah
- [ ] `docs/backend/team-insights-schema.md`
- [ ] `teamInsights.js` module with `saveTeamInsight` and `getTeamInsight`, wired into `dependencies.js`
- [ ] `GET /api/coach/team-insights` read route
- [ ] "Team feedback" button and component on `/team-insights`
- [ ] Generate button calls Hannah's route; all four states shown
- [ ] PR opened to `main`, reviewed by Matthew

## Related

- [[T-022_Team_Feedback_From_Coach_Roster]]: the overview.
- [[T-014_Coach_AI_Insights_Schema]]: your `CoachInsights` work, the model for this.
- [[T-024_Team_Blocking_Stories_And_Roster_Summary]]: Esmeralda.
- [[T-025_Team_Guardrails_And_Generation]]: Hannah, who calls your module.
