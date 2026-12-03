---
id: T-019
title: "Coaching Dashboard: user stories and journeys for when the coach AI card should NOT generate feedback"
area: Coaching Dashboard / Requirements
priority: High
status: Ready
assignee: Hannah (Team Lead), with Matthew
github_issue: —
created: 2026-11-23
updated: 2026-11-30
---

# T-019: When should the coach AI card NOT generate feedback?

> **Update (2026-12-03): issue closed, PR still open.** Hannah closed GitHub issue #65 on Dec 2, but PR **#71** isn't merged and has no commits after Nov 28, so the Nov 30 asks (Future work section, status column) are still missing. Matthew reviewed all 14 files against Henry's `checkCoachData` (PR #89) and wrote a follow-up comment: [[PR71_Followup_Review]]. It has 13 items; the ones needed before merge are the Future work section, the status column, case A's T-017 line and time window, case H counting from yesterday, and case G's definition of a usable day. Three points are Matthew's call: F's new Block rule, the usable-day definition, and whether mixed sources (K) should warn.

> **Update (2026-11-30): new cases from Chris.** Hannah's A-L draft is on PR **#71** (`feature/coach-ai-guardrail-stories`, folder `AI_Generator_Blocker/`), so P0 and P1 are done. Matthew's Nov 29 meeting with Chris raised **cases M, N and O** and a privacy item. They're **out of scope this semester**: Hannah only lists them in a Future work section, and they're next semester's work (see "Future work" below). The comment Matthew posts on the PR is [[PR71_Comment_Chris_Cases]].

> **Owner change (2026-11-25):** Haley moved to tuning the coach prompt ([[T-020_Coach_Prompt_Tuning_With_Chris]]), so Hannah owns this ticket alone. Haley still answers questions about the `level` and `reasons` fields in her schema.
>
> **Update (2026-11-25 meeting):** Hannah still owns this ticket, but Haley helps her with the stories until Henry's card (T-017 P4) is merged. After that, Haley goes back to tuning.
>
> **For the Dec 7 presentation (Dr. Jiang, 2026-11-25):** Hannah presents this work: how many stories there are, what they are, the **status of each one** (done, in progress or delayed, and why), and what's planned for next semester. So the deliverable also needs a status column and a "Future work" section (see Phase 3).

> **Dates (sprint, 2026-11-24):** the P0-P1 draft by **Sun 11-29**, the review with Matthew Mon 11-30, and the P3 PR merged by **Tue 12-1**, so Henry's `checkCoachData` (T-017 P3) can follow it. Kam turns each case into a test ([[T-021_Kam_AI_Feature_Tests]]). See [[Sprint_2026-11-25_to_12-10]].

## User story

> A coach opens an athlete's Athlete Info page to read the **AI-Powered Insights** card about the athlete's last 7 days. If the watch data for that week is missing or misleading, the card doesn't give confident advice built on bad data. It either explains what's missing, or gives the insight with a clear note about what it couldn't see.

## Summary

You write the **user stories and user journeys** for the cases where the coach card's AI feedback should be **blocked**, **allowed with a warning**, or **allowed as normal**. You aren't writing code. Your stories become the rules Henry's code follows (`checkCoachData` in T-017 Phase 3), and they go into the senior design **specification**.

**In scope:** the **coach card only**: one insight about an athlete's 7-day window, on the coaching dashboard.

**Not in scope:**
- The athlete's own daily feedback in the phone app. Matthew owns that in T-016.
- Code, tests, the Claude prompt, and how often data is sampled (5-minute vs 1-minute summaries). That last one is a separate research topic for later.

## Why

- **Dr. Jiang asked for it (Nov 10 leaders meeting).**
  - She asked the team to list the real-world situations where watch data is missing: the athlete didn't wear the watch, was charging it, went swimming, stayed in bed all day, or had no sleep recorded.
  - For each one, say how the system should behave and what it shows.
  - She also asked that these be added to the specification as the unexpected cases the system has to handle.
- **Wrong advice is worse than no advice.** Matthew got feedback that said "back off after short sleep" on a night he slept fine; he just put the watch on late. A coach acting on that would give an athlete the wrong advice.
- **Cost.** Every Claude call costs money. A week without enough data shouldn't trigger a paid call at all.

## What already exists (read this first)

You aren't starting from zero. Your job is to turn these rules into stories from the coach's side, fill in what's missing, and push back where a rule seems wrong.

1. **T-017's edge-case table**, in `T-017_Coach_Athlete_Info_Real_Data_And_AI_Card.md`, section "Edge cases: when the coach AI call should NOT run". It has 11 cases with draft decisions. The current thresholds are:
   - block if fewer than **4 of 7** days are usable;
   - warn if the newest saved day is more than **2 days** old, block if it's more than **7**.
2. **T-016's athlete stories** (Matthew): seven athlete-side cases, each decided as block, warn or allow. Use them as an example of the format, not as your scope.
3. **Haley's schema doc** (`docs/coach-insights-schema.md`, T-014 P1). A saved insight already has `level` and `reasons` fields, so a blocked or warned card has somewhere to put its explanation.
4. **The data you're reasoning about.** Each athlete has one `DailyStats` document per day, at `Users/{athleteUid}/DailyStats/{date}`. The fields that matter here:

| Field | What it tells you |
|---|---|
| `heart.hr5min` | 288 slots, one per 5 minutes. A `null` slot means no reading, usually because the watch wasn't on the wrist. If the whole field is `null`, coverage is **unknown**, not zero. |
| `sleep` (`bedTime`, `wakeTime`, `stages`, total minutes) | What the watch recorded as sleep. It can be wrong if the watch went on after the athlete fell asleep. |
| `workouts[]` | The workouts recorded that day. |
| `steps`, `vo2Max` | Activity and fitness. Either can be missing (`null`). |
| `date`, `source` | Which day it is, and where it came from (`fitbit` or `health_connect`). |

## Cases you must cover

Every one of these needs at least one story. Feel free to add your own.

| # | Situation | Where it came from |
|---|---|---|
| A | The watch was off overnight, so the recorded sleep is too short or missing | Dr. Jiang, T-017 #5 |
| B | The watch was charging for 1-2 hours during the day | Dr. Jiang |
| C | The athlete went swimming (the watch was taken off, or gave poor readings in water) | Dr. Jiang |
| D | The athlete stayed in bed all day (sick, injured, rest day) | Dr. Jiang |
| E | No sleep was recorded at all on one or more nights | Dr. Jiang |
| F | The watch was worn only for the workout | T-017 #6 |
| G | Too few usable days in the week (for example 2 of 7) | T-017 #4 |
| H | Stale data: the newest day is several days old (for example the phone stopped syncing) | T-017 #3 |
| I | A brand-new athlete with no data yet | T-017 #2 |
| J | A very inactive day that's real (studying all day), so low activity is real, not missing | Matthew, Nov 10 |
| K | The week mixes sources (`fitbit`, then `health_connect`) | T-017 #10 |
| L | The heart-rate timeline is missing completely (`hr5min` is `null`) | T-017 #7 |
**Optional notes on existing cases (Chris, Nov 29). They don't change any decision:**
- **A / E:** the same pattern also comes from a sensor pushed off the skin during sleep, or a strap taken off for an event and forgotten.
- **F / J:** `workouts[]` can be wrong both ways. It misses workouts that athletes log by hand, and auto-detect has logged a presentation as a workout.
- **K:** the sources may later include `whoop` (bicep strap). Still Allow.

### Future work: out of scope this semester (Chris, Nov 29)

These are **not** part of this ticket's deliverable. Hannah only **lists** them in a "Future work (next semester)" section of the doc, so the spec and the Dec 7 presentation show them. She'll pick them up next semester. No stories, decisions or detection rules are needed now.

| # | Situation | Starting idea for next semester |
|---|---|---|
| M | Too few resting-HR days to know the athlete's normal (Chris judges resting HR against the athlete's own baseline, flagged at about 10% above it) | Probably Warn, and don't flag RHR. Open question: how many days make a baseline |
| N | A bad night caused by the team schedule (back from an away game at 1:30 AM) | Probably Allow, and that night isn't the headline. Spotting a team night needs the whole roster (overlaps T-022) |
| O | A week of poor sleep for a reason the data can't show (stress, grief) | Probably Allow, with wording rules: never guess a cause, suggest a check-in |
| Privacy | Some athletes wouldn't want a coach to see their weekend or outlier nights | Count outlier nights instead of describing them, and per-athlete consent. Needs Dr. Jiang |

## Story format

Write every story the same way:

> **As a** coach, **when** [what happened to the athlete's watch or data that week], **I want** the card to [block / warn / allow], **so that** [why that's the right thing for the coach and the athlete].

Then add four lines:
- **How we could tell:** which `DailyStats` field shows it. "We can't tell from the data" is an allowed answer; just say so.
- **Decision:** Block, Warn, or Allow.
- **What the coach sees:** the exact sentence on the card, in plain words, for example "Only 3 of the last 7 days were recorded, so there isn't enough data for an insight."
- **Does this match T-017?** Yes, or "No, because...". Disagreeing is useful.

## User journeys

Write **3 short journeys**. Each one is a few numbered steps of what a coach does and sees from start to finish:
1. A normal week: the card shows the insight.
2. A blocked week: the card explains why, and nothing is sent to Claude.
3. A warned week: the card shows the insight with a note about what was missing.

Plain numbered steps are enough. A sketch or wireframe is optional.

## Phases

### Phase 0: Read and plan (about 1 day)
- [ ] Read the four inputs under "What already exists".
- [ ] Plan the order you'll write cases A-L in. Start with the ones Dr. Jiang named (A-E).
- **Done when:** you've read the inputs and posted your plan in the team chat.

### Phase 1: Draft the stories and journeys
- [ ] Write one story per case in the format above.
- [ ] Write the 3 journeys.
- [ ] Reread all the stories so the wording is the same throughout.
- [ ] List any thresholds you think should change, for example "4 of 7 is too strict for swimmers", with the reason.
- **Done when:** a draft exists with every case A-L and all 3 journeys.

### Phase 2: Review with Matthew
- [ ] Walk Matthew through the draft (15-20 minutes).
- [ ] Agree on the final decision for every case. Anything still open goes into an "Open questions" list. Don't guess.
- **Done when:** every case has an agreed decision, or is listed as an open question.

### Phase 3: Publish
- [ ] Add a **status table** to the doc: one row per story, with its decision, its status (agreed / built in `checkCoachData` / tested / open) and the reason for any delay.
- [ ] Add a **"Future work"** section: open questions and the cases left for next semester.
- [ ] Add `docs/coach-ai-guardrail-stories.md` to the `coaching-dashboard` repo in a branch named `feature/coach-ai-guardrail-stories`. Open a PR to `main`, and Matthew reviews it.
- [ ] Copy the final stories into the **senior design specification**, under a section such as "Unexpected cases: when AI feedback is not generated".
- [ ] Send Henry a short message: which cases block, which warn, and which T-017 rules changed.
- **Done when:** the PR is merged, the spec section exists, and Henry has the summary.

## Progress checklist

| Phase | Status | Owner | Branch / PR |
|-------|--------|-------|-------------|
| P0 Read and plan | Done | Hannah | — |
| P1 Stories and journeys | Done (A-L + 3 journeys, 11-27/11-28) | Hannah | `feature/coach-ai-guardrail-stories`, PR #71 |
| P2 Review with Matthew | In review: full review done 12-03, 13 items for Hannah ([[PR71_Followup_Review]]); Future work section (M-O, privacy) still missing ([[PR71_Comment_Chris_Cases]]) | Hannah + Matthew | PR #71 |
| P3 Publish (repo doc + spec) | Not started (issue #65 was closed 12-02, but the PR isn't merged; status table, spec section and Henry's summary are open) | Hannah | PR #71 |

## Acceptance criteria

- [ ] Every case A-L has a story with how we could tell, the decision, what the coach sees, and a "Does this match T-017?" line.
- [ ] 3 user journeys: normal, blocked, warned.
- [ ] Any disagreement with T-017's thresholds is written down with a reason.
- [ ] The doc has a per-story status table and a "Future work" section.
- [ ] `docs/coach-ai-guardrail-stories.md` is merged into `main`.
- [ ] The stories are in the senior design specification.
- [ ] Henry has the summary for `checkCoachData`.

## Out of scope

- The athlete phone app's daily feedback (T-016, Matthew).
- Any code: `checkCoachData` is Henry's (T-017 P3), and its tests are Kam's.
- The 5-minute vs 1-minute summary-interval research. Dr. Jiang raised it, but it's a separate topic.
- Changing what `DailyStats` stores.

## Related notes

- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: the edge-case table and `checkCoachData`.
- [[T-016_Watch_Wear_Check_Before_Feedback]]: the athlete-side stories.
- [[T-014_Coach_AI_Insights_Schema]]: the `level` and `reasons` fields.
