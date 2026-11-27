---
title: "Feedback Generation: reading folder"
area: Senior Design / AI
created: 2026-11-26
for: Haley, Esmeralda
---

# Feedback Generation: reading folder

**What this is:** everything we have on how the AI feedback works in the Smart Textile phone app, in one place. Read it before you start on the coach side, so you know what already exists and why it was built that way.

**Who it's for:**
- **Haley**, who tunes the coach card's prompt for one selected athlete ([[T-020_Coach_Prompt_Tuning_With_Chris]]).
- **Esmeralda**, who builds the team view from the coach's roster ([[T-022_Team_Feedback_From_Coach_Roster]]).

The ticket for this reading is [[T-023_Read_How_AI_Feedback_Works]]. You only need to read. There's nothing to write up.

> These are **copies made on 2026-11-26**. The originals live elsewhere in the docs and may change later. The one that will change soon is `Chris_Advice_Notes.md`: it's empty until Matthew's meeting with Chris on Fri 11-27, and this copy gets replaced after that.

## Reading order

About 1.5 to 2 hours in total. Parts 1 and 2 matter most.

### Part 1: how it works (start here, about 30 min)

| # | File | What you get from it |
|---|---|---|
| 1 | `How_AI_Feedback_Works.md` | The main explainer: what Claude is given, the thresholds, which signal wins, and the "knobs" we can change |
| 2 | `Current_Athlete_Prompt_Snapshot.md` | The real prompt text from the code, so you can see the rules exactly as Claude reads them |
| 3 | `Individual_vs_Team_Feedback.md` | One athlete's day, one athlete's week, and a whole roster: how they differ and how they build on each other |

### Part 2: a real example (about 20 min)

| # | File | What you get from it |
|---|---|---|
| 4 | `Feedback_for_Chris.md` (with `Screenshot_1_Day.png`, `Screenshot_2_Feedback.png`, `Screenshot_3_Asked_Again.png`) | Matthew's Oct 11 day, what the AI said, and what it got wrong because it didn't know the context |
| 5 | `Slide_05_The_Rules_Claude_Follows.md` | The rules in slide form |
| 6 | `Slide_06_Example_Oct_11.md` | The same example walked through the rules step by step |
| 7 | `Slide_07_Two_Prompts.md` | The athlete prompt next to the coach prompt, and the coach card's three reply fields |
| 8 | `Chris_Advice_Notes.md` | The questions for Chris and the tables his advice goes into. Every prompt follows these notes |

### Part 3: the data behind it (about 30 min)

| # | File | What you get from it |
|---|---|---|
| 9 | `Firestore_Health_Schema.md` | The `DailyStats` and `AIFeedback` documents: what a saved day and a saved feedback look like |
| 10 | `Reading_Matthews_Health_Metrics.md` | How to read a real day's numbers from the dashboard side |

### Part 4: how it was built (skim, about 30 min)

These are finished tickets. Read the summary and the "what was built" parts; skip the test lists.

| # | File | What you get from it |
|---|---|---|
| 11 | `T-003-P3_Claude_Feedback_Backend.md` | How the server builds the prompt, calls Claude and reads the reply |
| 12 | `T-003-P4_Claude_Feedback_App_Screen.md` | The feedback card in the app and the Regenerate button |
| 13 | `T-001-P8_AI_Feedback.md` | The path used today: the phone sends the day, the server generates from it |
| 14 | `T-009-P4_Save_The_Feedback.md` | Saving the feedback so the same day isn't paid for twice |
| 15 | `T-016_Watch_Wear_Check_Before_Feedback.md` | When feedback shouldn't run at all (watch not worn enough). Planned, not built yet |

## While you read, look for

- **What Claude is given**, and what it is *not* given (no history, no notes from the athlete).
- **The thresholds**: the numbers that decide what counts as a short night, fragmented sleep, or a real change in resting heart rate.
- **Which signal wins** when several apply.
- **The reply format**: fixed fields, not free text.
- **How one athlete differs from a whole roster** (file 3).

## The code, if you want to look

The phone app's feedback lives in the `smart-clothing-app` repo:

- `insights-service/src/lib/coach.js`: the rules (`buildSystemPrompt`), the day summary (`buildUserMessage`), the skip check (`hasCoachableData`), the reply format (`FEEDBACK_SCHEMA`).
- `insights-service/src/routes/insights.js`: the `/api/insights/generate-from-day` endpoint.
- `SmartClothingApp/src/screens/DailySummary/AIFeedbackSection.jsx`: the card.

You don't change any of this. The coach side has its own prompt in the coaching-dashboard repo.

## Questions

Send them to Matthew in Discord, or bring them to the next meeting.
