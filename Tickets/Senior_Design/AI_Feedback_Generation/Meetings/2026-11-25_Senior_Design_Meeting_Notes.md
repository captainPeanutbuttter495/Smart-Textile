---
title: Senior design meeting, Nov 25 (AI feedback status and the Dec 7 presentation)
date: 2026-11-25
attendees: Matthew, Hannah, Haley, Esmeralda, Zach (Kam, Henry and Jamie mentioned), Dr. Jiang joined partway
---

# Senior design meeting, Nov 25

Full text: [[2026-11-25_Senior_Design_Meeting_Transcript]]. Deck: "Coach AI Feedback: Status and Sprint to Dec 7" (per-slide notes are in `Slide_Decks/2026-11-25_Coach_AI_Feedback/`).

## What Matthew presented

- Why: Dr. Jiang wants the team to present the AI feature (from the 11-24 leaders meeting, [[2026-11-24_Leaders_Meeting_Notes]]).
- Status: Haley's `coachInsights` module is in PR #67, Kam's CI runs the server tests, real daily health data is in Firebase, and Henry is building the base coach card.
- How the athlete feedback works today, the rules Claude follows (6 h sleep, 60 min deep sleep, 30 min awake, resting HR change of 3-5 / more than 5), and the Oct 11 example. The thresholds are placeholders until Chris's advice.
- Athlete daily feedback vs the coach's 7-day card (summary, key insights, needs attention).
- Plan: Hannah's guardrail stories, the Chris meeting, tuning, Kam's tests for each piece.

## Questions from the team

| Who | Question | Answer |
|---|---|---|
| Hannah | Two weeks is short, and the senior design team has mostly done docs and tests. What's the final deliverable on Dec 7? | Partly answered by Dr. Jiang (below). Matthew: the AI feedback, split across four people |
| Hannah | She's been fixing the homepage, not building a feature. The git report is based on commits, so she expects to lose points | Dr. Jiang: present your stories and their status. **Follow-up:** consider giving Hannah code (for example the card's blocked/warning messages after the stories merge) |
| Hannah | Thought the "AI team" was Hannah, Esmeralda and Haley | Clarify roles in the Friday message |
| Esmeralda | Roster-to-Firebase work is done (PR submitted). What next? | Proposed: team feedback from the coach's roster ([[T-022_Team_Feedback_From_Coach_Roster]]), pending Carlos |
| Esmeralda | What kind of team feedback? | Keep it basic: how the team is sleeping (recovery), then trends from Matthew's and Carlos's runs |
| Esmeralda | Her idea: show each player's condition next to their name on the existing roster | Good start. Matthew checks her branch and asks Carlos first |
| Esmeralda | Which page? | Not decided: home page (`/coach`) or the roster / Team Insights page. Hannah recalled Carlos's mock-up on Athlete Info. Matthew confirms with Carlos |
| Haley | What can she do while waiting on PR #67 and Henry? | Help Hannah with the user stories. Matthew shares his feedback docs (GitHub link) so she can prepare for tuning |
| Hannah | Upload the slides to Discord | Yes |

## What Dr. Jiang said

| Point | What it means for the team |
|---|---|
| The team presents **Mon Dec 7** (about 1.5 weeks) | Board updated; dry run Sat 12-5 or Sun 12-6 |
| Presenting modified existing features is fine. Show what you added, the **new requirements in the SRS**, and the **design: the UI and the logic** | Each speaker: requirement → UI → logic → status |
| Example: height/weight in the profile. How does the user enter it, and should it come from the mobile app or from the coach on the dashboard (if coaches take regular measurements)? She raised this in the user requirements before. How is it shown on the athlete info page and the team insights page? | An open requirement for Henry and Zach's profile task. Answer it in the SRS (sprint task 21) |
| AI demo: give simple data and show Claude's response. Data exists for Carlos, Matthew, a third person, and two previous teammates. Use different people's data to show how the AI responds | Fallback demo (sprint task 20). Find out what the previous teammates' data is (task 19) |
| Showing it in the UI would be great, but if not, show the progress and what's planned | The live card is a bonus, not the bar |
| Hannah presents her stories: how many, what they are, which are done, status, reasons for any delays, and the plan for the next sprint or semester | T-019 now asks for a status column and a "Future work" section |
| Roles shifted for every team. Present what you actually worked on | Tell Hannah and Esmeralda this directly; it answers their grading worry |

## Assignments after the meeting

- **Matthew:** merge Haley's PR #67; check on Henry (aim: card generating and saving by Mon 11-30); look at Esmeralda's branch and talk to Carlos; post the slides; share the feedback docs with Haley; write Esmeralda's ticket; message the team around Fri 11-27; join class again Mon 11-30 to review the stories. He is also writing the athlete-side user stories himself.
- **Hannah:** guardrail user stories this week (with Haley's help).
- **Haley:** help Hannah; read Matthew's feedback docs to prepare for tuning.
- **Kam:** tests for Haley's module, then Henry's work, then the tuned feedback, the guardrails and Esmeralda's feature.
- **Henry:** base coach card that generates and saves feedback.
- **Esmeralda:** wait for the pathway (T-022 as a design proposal, page agreed with Carlos).
- **Zach:** invitations (his current task).
- **Jamie:** unclear. Matthew checks in 1:1.

## Open items

- Which page the team feedback goes on (Carlos).
- Whether Carlos agrees to Esmeralda (and Zach and Jamie) joining the AI work.
- Height/weight input source (SRS).
- What the "two previous teammates' data" is.
- Haley's interim help on the stories changes the 11-25 morning decision ("Hannah alone"); recorded in the decision log.
