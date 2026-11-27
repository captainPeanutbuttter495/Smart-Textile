---
title: Design docs to write (AI feedback)
created: 2026-11-25
status: Outline. The docs are written in a separate chat
---

# Design docs to write (AI feedback)

## Why

- **Dr. Jiang's 11-24 email:** suggested changes go into the requirements and design notes first, and are discussed with the group **before implementing**. If a design has to be made before the next group meeting, email everyone on the thread (Muhammad, Carlos, Matthew). Matthew confirmed on 11-25 that this covers the dashboard AI work too.
- **The 11-24 leaders meeting:** one short doc per feature (1-2 pages): what was decided and how it was built.
- **The 11-25 senior design meeting:** each speaker presents the requirement (in the SRS), the UI and the logic. So these docs are also presentation material.

What already exists is the raw material, not the docs: the decision log in [[README]], the tickets (T-014, T-017, T-019, T-022), Haley's merged schema doc, and the 11-25 deck notes.

## The same sections in every doc (1-2 pages)

1. **Problem / requirement:** what the user needs, and the SRS requirement it maps to.
2. **Decisions:** the rows from the decision log, with who decided and why.
3. **UI:** what the user sees, including the blocked and warning states. A screenshot or a sketch.
4. **Logic and data flow:** where the data comes from, the checks, the Claude call, and what gets saved.
5. **Open questions.**
6. **Status:** built / in progress / planned, and what's next semester.

## The three docs

| # | Doc | Owner of the content | Sources | Notes |
|---|---|---|---|---|
| 1 | **Coach AI card** (one athlete, 7 days) | Henry (build), Hannah (stories), Haley (schema, tuning) | [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]] rules (7 days ending yesterday, block below 4 of 7 usable days, stale-data warn/block, no Regenerate in v1), [[T-014_Coach_AI_Insights_Schema]] + `docs/coach-insights-schema.md`, [[T-019_Coach_AI_Guardrail_User_Stories]], slide 7 | Mostly records decisions already made. Share it, but it doesn't block Henry |
| 2 | **Team feedback from the roster** | Esmeralda (proposed) | [[T-022_Team_Feedback_From_Coach_Roster]], slide 13, Esmeralda's "status next to each player" idea | **A new feature: needs group sign-off (or the email) before P1 starts.** The page is decided with Carlos |
| 3 | **Athlete daily-feedback rules** (Smart Textile app) | Matthew | Slide 5 thresholds, slide 6 example, `insights-service/src/lib/coach.js`, [[Chris_Advice_Notes]] after 11-27, [[T-016_Watch_Wear_Check_Before_Feedback]] | Mark the thresholds as placeholders until Chris's advice; update after tuning |

## Where they go (confirm in the design chat)

- The Boracle Platform Project Google Drive "requirements and design notes" (links in the professor's email).
- The coaching-dashboard repo `docs/` folder for docs 1-2, next to Haley's schema doc, so they are reviewed in a PR.
- The SRS gets the requirement lines; the docs link to them.

## Order

1. Doc 2 first, because Esmeralda can't start until it's shared.
2. Doc 1 next, before the Dec 7 slides are made.
3. Doc 3 after the Chris meeting (11-27) and tuning.
