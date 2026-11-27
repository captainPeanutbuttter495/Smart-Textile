---
title: "One athlete vs the whole roster: three levels of AI feedback"
created: 2026-11-26
updated: 2026-11-26
for: Haley, Esmeralda
---

# One athlete vs the whole roster: three levels of AI feedback

Written 2026-11-26. Level 1 is built and running. Level 2 is being built now. Level 3 is planned: it needs a design note and the group's OK before any code.

## The short version

There are three places AI feedback shows up:

1. **The athlete's day** (phone app). The athlete sees feedback on one day.
2. **The coach's card for one athlete** (dashboard). The coach picks an athlete and sees feedback on their last 7 days.
3. **Team feedback for the roster** (dashboard). The coach sees feedback on the whole roster's week.

**All three read the same saved days** (`DailyStats`, saved by the phone app). Each one has its **own prompt, its own Claude call and its own saved result**. They don't read each other's results.

**What they share is the thresholds**: what counts as a short night or a real change in resting heart rate. Those come from one place, `Chris_Advice_Notes.md`, so the athlete, the coach card and the team feedback never say opposite things.

## Side by side

| | 1. Athlete's day | 2. Coach card, one athlete | 3. Team feedback, the roster |
|---|---|---|---|
| Where | Phone app | Dashboard, Athlete Info page | Dashboard, Team Insights page (planned) |
| Who reads it | The athlete | The coach | The coach |
| Covers | One athlete, 1 day | One selected athlete, 7 days | Every athlete on the coach's roster, 7 days |
| Metrics | Sleep, resting HR, zones, steps, workouts | All of the saved day's metrics | **Sleep and resting heart rate only**, to start |
| Question it answers | How did my day go, and what should my next session look like? | How is this athlete trending, and what needs my attention? | How is my team doing this week, and who should I look at? |
| Speaks to | The athlete, as "you" | The coach, about the athlete | The coach, about the team |
| What it says | A decision for the next session | A description of the week and things to check | Patterns across the team. It points to an athlete's card; it doesn't give a verdict on each athlete |
| Calls Claude | Once per day | Once per athlete per week | Once per roster per week |
| Reply fields | `headline`, `keySignals`, `focus` | `performanceSummary`, `keyInsights`, `needsAttention` | Proposed: `teamSummary`, `sleep`, `restingHeartRate` (settled in the design note) |
| Saved as | `AIFeedback/{date}`, under the athlete | `CoachInsights/{windowEnd}`, under the athlete | A new team document, under the coach. Proposed: `TeamInsights/{windowEnd}` |
| When it doesn't run | No sleep and no workout that day; later the wear check (T-016) | `checkCoachData` blocks the week (for example too few days with data) | Not decided yet (for example too few athletes with a usable week) |
| Stage | Built. Matthew tunes it | Henry builds the basic card (T-017). Haley tunes its prompt (T-020) | Esmeralda builds basic generation first (T-022). Tuning comes later |

## What changes from level 1 to level 2

Going from one day to seven days of one athlete changes the kind of thing the AI can say.

- **Trends become possible.** On one day, the AI can only compare with yesterday's resting heart rate. Over a week it can say "three short nights in a row" or "resting HR rose across the week".
- **One bad night matters less.** The daily prompt leads with a short night every time. Over a week, one short night may not be worth mentioning. Where that line sits is a question for Chris.
- **The reader changes.** The athlete gets a decision ("hold steady next run"). The coach gets a description and a list of things to check, and the coach decides what to do.
- **Missing days become a real problem.** One day either has data or it doesn't. A week can have 4 good days and 3 empty ones, so there are rules for when a week is good enough (`checkCoachData`, Hannah's stories in T-019).

## What changes from level 2 to level 3

Going from one athlete to a roster changes the question. The coach card asks "how is this person doing?". Team feedback asks "what's happening across my team, and where should I look first?".

- **Many athletes go into one call.** Sending every athlete's raw days would be long and expensive. The server first works out a few numbers per athlete (average sleep, nights under 6 hours, average resting HR, how resting HR moved across the week, days with data), and Claude gets one short line per athlete.
- **The math is done in code.** Claude describes the numbers; it doesn't calculate them. That leaves less room for invented figures.
- **Resting heart rate is personal.** 58 bpm for one athlete and 72 for another says nothing by itself. Each athlete is compared with **their own week**, never with another athlete. Sleep hours can be compared directly.
- **Fewer metrics.** It starts with sleep and resting heart rate: almost every athlete has them every day, and they're the signals the thresholds cover.
- **It describes patterns, not people.** "Four athletes slept under 6 hours on three or more nights" is team feedback. The detail on each of those athletes is on their own card.
- **Missing data has two layers.** An athlete can have too little data for the week, and the team can have too few athletes with enough data. Both need a rule.
- **The roster can change.** If an athlete removes the coach, they must drop out of the next team feedback, and access is checked per athlete, not from the roster list alone.
- **"Team" means the coach's whole roster.** There are no separate teams or groups yet.

## Building first, tuning second

Haley and Esmeralda are at different stages, and that's the main difference between their tickets.

| | Haley (T-020) | Esmeralda (T-022) |
|---|---|---|
| Starts from | A working basic card that Henry builds | Nothing yet: no team prompt exists |
| Work | **Tune**: change the prompt's rules with Chris's advice | **Build**: a roster summary, a basic prompt, one Claude call, then a saved result and a view |
| Shows | Before and after on the same weeks, and the cost per card | Team feedback generated from real roster data |
| Tuning | Now | A later phase, with the same before/after method |

Tuning needs a "before" to compare against. Haley has one because Henry's basic card comes first. Esmeralda builds her own basic version first, for the same reason.

## Where Haley's and Esmeralda's work touch

Mainly in one place: **the thresholds**.

- Both prompts take their numbers (short sleep, a meaningful resting-HR change) from `Chris_Advice_Notes.md`.
- If one of you thinks a threshold should change, it changes in the notes first, with Matthew, and then in both prompts.
- The server's setup for calling Claude may also be shared with Henry's card. That's an open question in T-022.

Everything else is separate: different pages, different prompt files, different saved documents. Haley can clear and regenerate her test weeks without affecting the team feedback.

## Where to read more

- [[How_AI_Feedback_Works]]: level 1 in detail.
- `Slide_07_Two_Prompts.md`: the athlete's and the coach's reply fields next to each other.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: the coach card and `checkCoachData`.
- [[T-020_Coach_Prompt_Tuning_With_Chris]]: tuning the coach prompt.
- [[T-022_Team_Feedback_From_Coach_Roster]]: team feedback for the roster.
