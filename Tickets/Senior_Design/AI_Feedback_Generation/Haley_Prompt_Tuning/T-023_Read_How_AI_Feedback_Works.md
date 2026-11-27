---
id: T-023
title: "Read how the AI feedback works in the Smart Textile app, and how one athlete differs from a whole roster"
area: Coaching Dashboard / AI
priority: High
status: DRAFT (for review with Matthew, not sent yet)
assignee: Haley, Esmeralda
github_issue: —
created: 2026-11-26
updated: 2026-11-26
---

# T-023: Read how the AI feedback works

## Summary

Before you work on the coach side, read how AI feedback already works in the Smart Textile phone app. The coach card and the team feedback follow the same ideas: rules written into a prompt, a few thresholds, a fixed reply format, and a saved result so nothing is paid for twice.

Everything is collected in one folder: `AI_Feedback_Generation/Feedback_Generation/`. Start with its `README.md`, which gives the reading order.

**This is reading only.** You don't write a summary, and there's no code and no PR.

- **Haley:** this comes before [[T-020_Coach_Prompt_Tuning_With_Chris]].
- **Esmeralda:** this comes before [[T-022_Team_Feedback_From_Coach_Roster]].

## Why

- **The coach prompt starts from the athlete prompt's ideas.** If you know why the athlete rules look the way they do, you can tell which ones still make sense over a week or across a roster.
- **All three levels read the same saved days and share the same thresholds.** The athlete's feedback, the coach card and the team feedback each have their own prompt, but they must never say opposite things.
- **You'll both be asked about it** in the Mon Dec 7 presentation.

## What to read

Follow the order in `Feedback_Generation/README.md`. It takes about 1.5 to 2 hours.

- [ ] **Part 1: how it works.** `How_AI_Feedback_Works.md`, `Current_Athlete_Prompt_Snapshot.md`, `Individual_vs_Team_Feedback.md`.
- [ ] **Part 2: a real example.** `Feedback_for_Chris.md` with its three screenshots, slide notes 5 to 7, `Chris_Advice_Notes.md`.
- [ ] **Part 3: the data behind it.** `Firestore_Health_Schema.md`, `Reading_Matthews_Health_Metrics.md`.
- [ ] **Part 4: how it was built** (skim). The T-003, T-001, T-009 and T-016 tickets.

`Chris_Advice_Notes.md` is empty until Matthew meets Chris on Fri 11-27. Read the questions in it now, and read it again once it's filled in.

## What to look for

You should be able to answer these for yourself afterwards:

1. What is Claude given for one day? What is it *not* given?
2. Which numbers decide that a night was short, or that sleep was fragmented?
3. When several signals apply, which one leads?
4. What does Claude's reply look like, and why is it fixed fields and not a paragraph?
5. When is Claude not called at all?
6. What changes when the feedback covers 7 days of one athlete?
7. What changes when it covers a whole roster? Why is resting heart rate compared with the athlete's own week and not with other athletes?
8. What do Haley's prompt and Esmeralda's prompt share, and what is separate?

## Done when

- [ ] You've read parts 1 to 3 and skimmed part 4.
- [ ] You've told Matthew you're done.

Send any questions to Matthew in Discord, or bring them to the next meeting.

## Rules

- Don't share the folder outside the team. It has Matthew's real health data in it.
- Don't change the phone app's prompt. The coach side has its own.

## Related notes

- [[T-020_Coach_Prompt_Tuning_With_Chris]]: Haley's next ticket.
- [[T-022_Team_Feedback_From_Coach_Roster]]: Esmeralda's next ticket.
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: Henry's basic coach card.
