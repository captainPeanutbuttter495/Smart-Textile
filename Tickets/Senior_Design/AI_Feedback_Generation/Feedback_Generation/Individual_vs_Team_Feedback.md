---
title: "One athlete vs the whole roster: three levels of AI feedback"
created: 2026-11-26
for: Haley, Esmeralda
---

# One athlete vs the whole roster: three levels of AI feedback

Written 2026-11-26. Level 1 is built and running. Level 2 is being built now. Level 3 is a draft that still needs Carlos's OK.

## The short version

There are three places AI feedback shows up, and each one builds on the one before:

1. **The athlete's day** (phone app). The athlete sees feedback on one day.
2. **The coach's card for one athlete** (dashboard). The coach picks an athlete and sees feedback on their last 7 days.
3. **The team view** (dashboard). The coach sees the whole roster at once.

**Each level reads what the level below saved.** The coach card reads the days the phone saved. The team view reads the insights the coach card saved. Nothing is measured or judged twice.

## Side by side

| | 1. Athlete's day | 2. Coach card, one athlete | 3. Team view, the roster |
|---|---|---|---|
| Where | Phone app | Dashboard, Athlete Info page | Dashboard, page not decided yet |
| Who reads it | The athlete | The coach | The coach |
| Covers | One athlete, 1 day | One selected athlete, 7 days | Every athlete on the coach's roster, the same 7 days |
| Question it answers | How did my day go, and what should my next session look like? | How is this athlete trending, and what needs my attention? | Who has enough data, and which athletes should I look at first? |
| Speaks to | The athlete, as "you" | The coach, about the athlete | The coach, about the team |
| Data that goes in | The day read from the watch | The athlete's 7 saved `DailyStats` days | Each athlete's saved coach insight |
| Calls Claude? | Yes, once per day | Yes, once per athlete per week | Steps 1-2: **no**. A team summary later: once per roster per week |
| Reply fields | `headline`, `keySignals`, `focus` | `performanceSummary`, `keyInsights`, `needsAttention` | Steps 1-2: none, it shows saved fields. Later summary: not designed yet |
| Saved as | `AIFeedback/{date}` | `CoachInsights` (one per athlete per week) | Nothing new in steps 1-2 |
| When it doesn't run | No sleep and no workout that day; later the wear check (T-016) | `checkCoachData` blocks the week (for example too few days with data) | An athlete who is blocked shows the reason instead of an insight |
| Who works on it | Matthew | Henry builds it (T-017), Haley tunes the prompt (T-020) | Esmeralda (T-022) |

## What changes from level 1 to level 2

Going from one day to seven days of one athlete changes the kind of thing the AI can say.

- **Trends become possible.** On one day, the AI can only compare with yesterday's resting heart rate. Over a week it can say "three short nights in a row" or "resting HR rose across the week".
- **One bad night matters less.** The daily prompt leads with a short night every time. Over a week, one short night may not be worth mentioning. Where that line sits is a question for Chris.
- **The reader changes.** The athlete gets a decision ("hold steady next run"). The coach gets a description and a list of things to check, and the coach decides what to do.
- **Missing days become a real problem.** One day either has data or it doesn't. A week can have 4 good days and 3 empty ones, so there are rules for when a week is good enough (`checkCoachData`, Hannah's stories in T-019).

What stays the same: the thresholds. A short night is the same number of hours in both prompts, so the athlete and the coach are never told opposite things. Both follow `Chris_Advice_Notes.md`.

## What changes from level 2 to level 3

Going from one athlete to a roster is a different kind of change. It's less about the AI and more about **collecting what already exists**.

- **Steps 1 and 2 make no new Claude calls.**
  - Step 1 runs the same data check on every athlete: "9 of 12 athletes have enough data this week", and why the others don't.
  - Step 2 reads each athlete's saved insight and lists the ones with something in `needsAttention`.
- **So the cost doesn't grow with the roster.** A 50-athlete team view costs the same as a 5-athlete one, because it only reads what's saved.
- **The team view can't disagree with the athlete's card.** It shows the same saved text, not a second opinion.
- **It depends on the cards existing.** If nobody has opened an athlete's card that week, there's no saved insight. The team view says "No insight yet" and doesn't generate one.
- **Access is checked per athlete.** The roster list alone isn't trusted. Every read goes through `authorize(...)`, which checks that the athlete still lists this coach.
- **"Team" means the coach's whole roster.** There are no separate teams or groups yet.

A **team summary written by Claude** is a possible third step, for later. It would get the athletes' saved summaries and `needsAttention` items, never the raw daily data. It would need its own prompt, and that prompt would use the same thresholds from Chris's notes.

## How Haley's and Esmeralda's work connect

Haley's tuned prompt decides what gets saved for each athlete. Esmeralda's team view shows what was saved. So Haley's work flows straight into Esmeralda's.

| Where they touch | What to do |
|---|---|
| **The reply format.** The team view reads `needsAttention`. | Haley keeps the three fields exactly as they are. |
| **The order of `needsAttention`.** The team view shows the first item. | Haley's prompt puts the most important item first. |
| **Clearing saved insights.** To compare before and after, Haley deletes the saved insight for her test weeks and regenerates. Until she does, the team view shows "No insight yet" for those weeks. | Haley tells Esmeralda before she clears anything. |
| **The thresholds.** A later team summary has its own prompt, which Esmeralda writes. | Both take their numbers from `Chris_Advice_Notes.md`, so the team summary and the athlete card agree. |

## Where to read more

- [[How_AI_Feedback_Works]]: level 1 in detail.
- `Slide_07_Two_Prompts.md`: the athlete's and the coach's reply fields next to each other.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: the coach card and `checkCoachData`.
- [[T-020_Coach_Prompt_Tuning_With_Chris]]: tuning the coach prompt.
- [[T-022_Team_Feedback_From_Coach_Roster]]: the team view.
