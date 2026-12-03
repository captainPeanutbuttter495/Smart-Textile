---
title: AI Feedback Generation: process log
area: Senior Design / Coaching Dashboard
created: 2026-11-23
updated: 2026-11-26
---

# AI Feedback Generation: process log

This folder records **how the senior design team decides when AI feedback may be generated**, and how those decisions turn into specs, code and tests. Every step gets an entry, so the reasoning can be traced later, for the spec, the final report or the presentation.

## The question

The coach AI card (and the athlete's daily feedback) sends watch data to Claude, and every call costs money. When the data is missing or misleading, for example the watch was off overnight, charging or in the water, the feedback can be wrong. **So when should feedback be blocked, generated with a warning, or generated as normal?**

## Who does what (decided 2026-11-23)

| Part | Owner | Where |
|---|---|---|
| Coach-card user stories and journeys | Hannah | [[T-019_Coach_AI_Guardrail_User_Stories]] |
| Athlete daily-feedback wear check | Matthew | [[T-016_Watch_Wear_Check_Before_Feedback]] |
| `checkCoachData` (the code that applies the rules) and the base coach card | Henry | [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]] (P3, P4) |
| Where a blocked or warned result is saved (`level`, `reasons`) | Haley | [[T-014_Coach_AI_Insights_Schema]] |
| Tests for the rules, the module, the cache and the prompt | Kam | [[T-021_Kam_AI_Feature_Tests]] |
| Coach-prompt tuning with Chris's advice | Haley | [[T-020_Coach_Prompt_Tuning_With_Chris]] |
| Athlete-prompt tuning with Chris's advice | Matthew | `insights-service/src/lib/coach.js`, [[Chris_Advice_Notes]] |

**Current sprint:** [[Sprint_2026-11-25_to_12-10]] (proof of concept for the Dec 7-10 presentation).

## Process

| # | Stage | Status | Output |
|---|---|---|---|
| 1 | **Gather requirements**: Dr. Jiang's request, the existing rules in T-016 and T-017, real examples of bad feedback | **In progress** | [[2026-11-10_Leaders_Meeting_Notes]], this page |
| 2 | **User stories and journeys** for the coach card (when not to generate) | Ticket ready (T-019) | `docs/coach-ai-guardrail-stories.md` in the dashboard repo |
| 3 | **Review and agree** the decisions with Matthew; record open questions | Not started | Decision log below |
| 4 | **Add them to the senior design specification** as "Unexpected cases" | Not started | Spec section |
| 5 | **Build**: Henry's `checkCoachData` follows the agreed rules | Waiting on 3 | T-017 P3 |
| 6 | **Test**: Kam writes tests for each case | Waiting on 5 | Kam's issue |
| 7 | **Tune with Chris**: meet Chris (Fri 11-27), then tune both prompts from his notes, with before/after on the same days | Planned | [[Chris_Advice_Notes]], [[T-020_Coach_Prompt_Tuning_With_Chris]] |
| 8 | **Mon Dec 7 presentation** (confirmed by Dr. Jiang 11-25), proof of concept: live card for 2-3 athletes, a blocked week, the stories, tuning before/after, CI, cost | Planned | [[Sprint_2026-11-25_to_12-10]] |
| 9 | **Later: summary-interval research** (5-minute vs 1-minute per data type, from Patrick's dataset) | Not ticketed | — |

## Decision log

Add one row per decision, newest at the bottom.

| Date | Decision | Who | Why |
|---|---|---|---|
| 2026-11-10 | List the missing-data cases as user stories and add them to the spec | Dr. Jiang | Real-world use will hit these cases |
| 2026-11-10 | The 5-minute interval isn't a standard yet; research per data type | Dr. Jiang | Different data may need different detail |
| 2026-11-23 | Hannah + Haley take the coach card; Matthew keeps the athlete side | Matthew | Splits the work without overlap |
| 2026-11-23 | Stories go in a repo doc (PR review) **and** the spec | Matthew | Reviewable, and Dr. Jiang asked for the spec |
| 2026-11-23 | Interval research stays out of T-019 | Matthew | Keeps T-019 focused on user stories |
| 2026-11-24 | Something presentable to users by Dec 7-10, on real data, showing insights for different people | Dr. Jiang | Leaders meeting ([[2026-11-24_Leaders_Meeting_Notes]]) |
| 2026-11-24 | Weekly updates include a screenshot or demo; each feature's decisions get a short doc (1-2 pages) | Dr. Jiang | So the work can be seen and the decisions aren't buried in code |
| 2026-11-24 | Henry builds the basic generation (T-017 P1, P3, P4); P2 chart rework dropped | Matthew | Jamie owns the charts; the AI card is the deliverable |
| 2026-11-24 | Haley tunes the coach prompt with Chris's advice after Henry's P4, then owns the flow | Matthew | She already owns the schema and save/read module |
| 2026-11-24 | The athlete and coach prompts stay separate, but both follow one shared notes doc from Chris | Matthew | Different jobs (1 day vs 7 days, athlete vs coach), but they must never contradict each other |
| 2026-11-24 | The P4 card takes a chosen `windowEnd` (default yesterday) | Matthew | Carlos's data is older; tuning needs the same weeks regenerated |
| 2026-11-24 | Whether Chris's data appears in the demo is decided after the 11-27 meeting | Matthew | Needs his consent for the presentation |
| 2026-11-24 | The presentation is split by speaker | Matthew | Each person presents what they built |
| 2026-11-24 | Sprint tasks are vault tickets only (no GitHub issues) | Matthew | One place to track the sprint |
| 2026-11-24 | Zach, Jamie and Esmeralda join only if Carlos agrees | Matthew | They're Carlos's to staff |
| 2026-11-25 | Haley moves off the guardrail stories; Hannah owns T-019 alone | Matthew | Haley focuses on tuning the coach prompt, and can prepare before Henry's card is merged |
| 2026-11-25 | The status deck leaves out the sprint; the team plans its own tasks from the sprint board | Matthew | The deck explains the feature; the team runs its own sprint |
| 2026-11-25 | Team feedback (T-022 draft) builds on the individual card: data check, then roll-up of saved insights; team AI summary later. Page decided after Carlos | Matthew | Reuses the guardrails and saved insights, no extra Claude calls in steps 1-2 |
| 2026-11-25 | The team presents on **Mon Dec 7** | Dr. Jiang | Dec 9 slots were full; added to Monday's list in the 11-25 meeting ([[2026-11-25_Senior_Design_Meeting_Notes]]) |
| 2026-11-25 | Presenting modified existing features is fine. Each speaker shows the requirement (in the SRS), the UI, the logic, and the status | Dr. Jiang | Answer to Esmeralda's question; roles shifted during the semester, so present what you actually worked on |
| 2026-11-25 | The AI demo can be Claude's responses on several people's data (Matthew, Carlos, a third person, two previous teammates). Showing it in the UI is a bonus, not required | Dr. Jiang | Shows the feature works on different people even if the card isn't finished |
| 2026-11-25 | Hannah presents the guardrail stories: how many, what they are, each one's status, reasons for delays, the plan for next semester | Dr. Jiang | Answer to Hannah's "is documentation enough?" |
| 2026-11-25 | Haley helps Hannah with the stories until Henry's P4 is merged, then goes back to tuning | Matthew | Haley had nothing to do while waiting on PR #67 and Henry. For now this replaces "Hannah owns T-019 alone" |
| 2026-11-25 | Dr. Jiang's 11-24 "design notes before implementing" rule covers the dashboard AI work too. T-022 goes out as a design proposal before any code | Matthew | It's a new feature; see [[Design_Docs_Plan]] |
| 2026-11-26 | Haley and Esmeralda first read how the feedback works in the phone app ([[T-023_Read_How_AI_Feedback_Works]], the `Feedback_Generation/` folder). Reading only, nothing to write up | Matthew | They should learn it themselves before tuning or building on it, including how one athlete differs from a whole roster |
| 2026-11-26 | Haley owns the individual coach card's prompt; Esmeralda owns the team prompt. Both follow Chris's notes | Matthew | Haley works with individually selected athletes, Esmeralda with the coach's roster |
| 2026-11-26 | Esmeralda builds her own team feedback generation for the roster: own route, prompt, Claude call and saved document, from sleep and resting heart rate. This replaces the 11-25 "roll-up of saved insights" design | Matthew | Separate deliverables for Haley and Esmeralda; the only shared part is the thresholds |
| 2026-11-26 | Esmeralda starts with basic generation; tuning is a later phase | Matthew | Tuning needs a working "before" to compare against, the way Haley's follows Henry's basic card |
| 2026-11-26 | Work for the presentation is finished by **Sat Dec 5** | Matthew | Leaves time to prepare slides before Mon Dec 7 |
| 2026-11-26 | Esmeralda designs the new team feedback document herself (a new collection; `CoachInsights` doesn't change) | Matthew | It's a good learning experience for her |
| 2026-11-26 | Esmeralda owns the team document's design. Haley doesn't review it; Matthew reviews it like any other PR | Matthew | Esmeralda is in charge of her feature |
| 2026-11-26 | Team feedback covers a fixed 7 days for now. A month and a semester are possible later | Matthew | A week matches the coach card; longer ranges come once a week works |
| 2026-11-26 | Team feedback is generated from a button, not when the page loads | Matthew | The coach decides when a paid call is made |
| 2026-11-26 | Esmeralda also writes user stories for when team feedback must be blocked, in the format of T-019 | Matthew | The roster has its own missing-data cases, and Dr. Jiang asked for these as stories |
| 2026-11-26 | Athlete names sent to Claude: fine for now (only the leads' own data). For production, ask Dr. Jiang | Matthew | Same open issue as saving athletes' health metrics |
| 2026-11-30 | Chris's Nov 29 cases (M: no RHR baseline, N: team schedule night, O: poor sleep with an unknown reason, plus privacy) are out of scope this semester. Hannah lists them as Future work on PR #71 and picks them up next semester ([[PR71_Comment_Chris_Cases]]) | Matthew | Chris judges RHR against the athlete's own baseline, wants team-schedule nights not blamed on individuals, and wants check-ins instead of accusations |
| 2026-12-03 | PR #71 stays the open item for T-019: Hannah closed issue #65 on Dec 2, but the PR is unmerged and unchanged since Nov 28. Follow-up comment in [[PR71_Followup_Review]]. Proposed, pending Matthew: F stays Warn only, a usable day follows the code (steps alone doesn't count), and mixed sources (K) shouldn't warn | Matthew | The full review against Henry's `checkCoachData` (PR #89) found the stories and the code disagree on those three points |
| 2026-12-03 | T-022 split into three owners: Esmeralda P0 + P1 (stories, design note, roster summary), Hannah P2 + team guardrails coded from Esmeralda's stories, Haley P3 (schema doc, module, Generate button and view). Hannah finishes PR #71 first; Henry's uncoded cases C, E, L, K are hers after #89 merges and after Dec 7 | Matthew | Esmeralda asked to share the ticket; the design note still gates all code |
| 2026-12-03 | Matthew writes the T-022 design note instead of Esmeralda. Esmeralda's part is the team blocking stories and the P1 calculation route | Matthew | Not enough time for her to write the note; she should focus on a working deliverable. The note still gates all T-022 code |
| 2026-12-03 | T-022 work split into three tickets: T-024 Esmeralda (team blocking stories + roster summary route), T-025 Hannah (team guardrails + Claude generation), T-026 Haley (TeamInsights schema doc, module, Generate button and view). The design note no longer gates code; two short agreements (number names, saved fields and function names) replace it | Matthew | So each person works from their own ticket and nobody waits on the note before the 12-07 presentation |
| 2026-12-03 | T-027 for Hannah: finish the athlete-card guardrails in Henry's `checkCoachData`: fix case A (midnight to `wakeTime`), add warnings for E, L and C (swim, needs the app to save swim types), remove the mixed-source warning (K), and use her story sentences. After #89 merges and after Dec 7; Kam updates the 3 affected tests | Matthew | Hannah asked to share the guardrail work; Henry no longer has to fix case A before #89 merges |

## Contents

- [[Sprint_2026-11-25_to_12-10]]: the sprint board to the Dec 7-10 presentation.
- `Hanna_AI_Guardrail/`: Hannah's guardrail work. She implements it; Haley helps with the user stories.
  - [[T-019_Coach_AI_Guardrail_User_Stories]]: her ticket (also posted as a GitHub issue, assigned to Hannah and Haley).
- `Haleys_DB_Module/`: Haley's save/read module for the coach insight.
  - [[T-014_Coach_AI_Insights_Schema]]: her ticket.
  - [[T-014_P2_PR67_Review_Comment]]: the review of PR #67.
- `Feedback_Generation/`: the shared reading folder for Haley and Esmeralda. Copies of the docs on how the phone app's feedback works, plus a prompt snapshot and `Individual_vs_Team_Feedback.md`. Start at its `README.md`.
- `Haley_Prompt_Tuning/`: Haley's tuning work.
  - [[T-023_Read_How_AI_Feedback_Works]]: DRAFT, the reading ticket for Haley and Esmeralda.
  - [[T-020_Coach_Prompt_Tuning_With_Chris]]: her tuning ticket.
- `Kams_CI_And_Tests/`: Kam's CI and tests.
  - [[T-015_Dashboard_CI_Pipeline]]: the CI ticket.
  - [[T-021_Kam_AI_Feature_Tests]]: the tests ticket, with [[T-021_P1_Tests_For_Coach_Insights_Module]] (tests for Haley's module) and [[T-021_P0_PR69_Review_Comment]] (the review of PR #69).
- `Esmeralda_Team_Feedback/`: Esmeralda's team feedback.
  - [[T-022_Team_Feedback_From_Coach_Roster]]: DRAFT, team feedback from the coach's roster (proposed for Esmeralda, pending Carlos).
- `Slide_Decks/`: one folder per deck, with a notes file per slide. Start at `2026-11-25_Coach_AI_Feedback/README.md`.
- `Meetings/`:
  - [[2026-11-10_Leaders_Meeting_Notes]]: the AI-feedback parts of the Nov 10 meeting.
  - [[2026-11-10_Leaders_Meeting_Transcript]]: the full transcript.
  - [[2026-11-24_Leaders_Meeting_Notes]]: the AI-feedback parts of the Nov 24 meeting.
  - [[2026-11-25_Senior_Design_Meeting_Notes]]: the Nov 25 senior design meeting (status deck, Dr. Jiang on what to present). Full text in [[2026-11-25_Senior_Design_Meeting_Transcript]].
- [[Design_Docs_Plan]]: the three 1-2 page design docs to write (coach card, team feedback, athlete rules).

## How to add to this log

- Put a new meeting in `Meetings/` as `YYYY-MM-DD_<Name>_Notes.md`, and link it from the Process table.
- When a stage changes, update its **Status**, and add a row to the decision log if something was decided.
- Each person's feature has its own folder (`Hanna_AI_Guardrail/`, `Haleys_DB_Module/`, `Haley_Prompt_Tuning/`, `Kams_CI_And_Tests/`, `Esmeralda_Team_Feedback/`). Put their tickets, drafts and PR reviews there, for example `Hanna_AI_Guardrail/T-019_P2_Review.md`.
