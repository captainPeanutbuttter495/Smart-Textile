---
id: T-020
title: "Coaching Dashboard: tune the coach AI card's prompt with Chris's advice, and measure before vs after"
area: Coaching Dashboard / AI
priority: High
status: Ready for P0 after Chris's notes (Sun 11-29); P1 onward waits on Henry's T-017 P4 (about Wed 12-2)
assignee: Haley (Database Admin), with Matthew
github_issue: —
created: 2026-11-24
updated: 2026-11-26
---

# T-020: Tune the coach AI card's prompt with Chris's advice

> **Update (2026-11-25):** you're off the guardrail stories (Hannah owns T-019 now), so start P0 as soon as Chris's notes are in (Sun 11-29), without waiting for Henry. Draft the coach rules from his "Weekly coach" advice and shortlist the weeks from `DailyStats`. Then when P4 lands, you go straight to the baseline.

## User story

> A coach reads the AI card about an athlete's last 7 days. What it flags as important, and what it says needs attention, matches what an experienced athlete would flag. It doesn't just follow numbers we picked ourselves.

## Summary

Henry's T-017 P4 builds the **basic** coach AI card: a prompt, a Claude call, and the result saved with your `coachInsights` module. This ticket makes the card **better** and shows that it got better:

1. Take Chris's advice for the **weekly coach** view ([[Chris_Advice_Notes]], filled in after Matthew's Fri 11-27 meeting).
2. Save what the card says **now** for a fixed set of weeks. This is the baseline.
3. Change the prompt's rules to follow the advice.
4. Generate the **same weeks** again and compare. The data didn't change, so any difference comes from the rules.
5. Work out the cost of one card from the saved token counts.

The result is one of the main slides in the Dec 7-10 presentation, and you present it.

**In scope:**
- The coach prompt's rules and wording, in the file where Henry put them.
- The before/after table.
- The cost slide.

**Not in scope:**
- The athlete phone app's daily-feedback prompt. Matthew tunes that one in `insights-service/src/lib/coach.js`.
- When the card is blocked or warned (T-019 + Henry's `checkCoachData`).
- Tests (Kam, [[T-021_Kam_AI_Feature_Tests]]).

## Why

- **The rules weren't chosen by a coach.** The athlete app's thresholds (for example "less than 6 h of sleep is insufficient", "more than 30 min awake is fragmented sleep") were ported from an earlier project. Henry's coach prompt will start from similar ideas. Chris is a real athlete and can tell us which signals actually matter over a week.
- **Wrong feedback costs trust and money.** A coach who sees one bad insight stops reading the card, and every call is paid.
- **Dr. Jiang wants to see insights for different people.** Before/after across two athletes shows the card reacts to each athlete's data, not to a template.

## Why the coach prompt is different from the athlete's

The two prompts stay **separate** (Matthew's decision, Nov 24), but they follow the **same notes from Chris**, so the coach and the athlete are never told opposite things.

| | Athlete app (Matthew) | Coach card (you) |
|---|---|---|
| Looks at | One day | 7 days |
| Speaks to | The athlete, as "you" | The coach, about the athlete |
| Answers | How did today go, and what should my next session look like? | How is this athlete trending, and what needs my attention? |
| Reply | `headline`, `keySignals[]`, `focus[]` | `performanceSummary`, `keyInsights[]`, `needsAttention[]` |

**The shared part:** what counts as short sleep, fragmented sleep, or a meaningful resting-HR change. If Chris says "40 minutes awake isn't a problem by itself", both prompts change.

## Where this meets Esmeralda's work (T-022)

Esmeralda's team view ([[T-022_Team_Feedback_From_Coach_Roster]]) doesn't call Claude in its first two steps. It reads the insights your prompt saved, one per athlete. So what you tune is what her card shows.

- **Keep the reply format.** Her roll-up reads `needsAttention`.
- **Put the most important `needsAttention` item first.** Her card shows the first item for each athlete. Add this as a prompt rule in P2.
- **Tell Esmeralda before you clear saved insights** (P3). Until you regenerate, her card shows "No insight yet" for those weeks.
- **A later team summary has its own prompt, and Esmeralda owns it.** It takes its thresholds from [[Chris_Advice_Notes]], like yours does.

More in `Feedback_Generation/Individual_vs_Team_Feedback.md`.

## What you need before you start

- [ ] You've done the reading in [[T-023_Read_How_AI_Feedback_Works]].
- [ ] Henry's T-017 P4 is merged. The card works for Matthew and Carlos.
- [ ] [[Chris_Advice_Notes]] has a "Weekly coach" section.
- [ ] The card can be generated for a **chosen week**, not only "the 7 days ending yesterday". Henry's P4 takes the window end from the page's date range, for example `windowEnd=2026-11-15`. Without this you can't regenerate the same weeks.
- [ ] Matthew is OK with you clearing the saved `CoachInsights` docs for the test weeks when you regenerate (see P3).

## Phases

### P0: Read and pick the weeks (about half a day)
- [ ] Read [[Chris_Advice_Notes]] (both sections; the daily part helps you understand his thinking).
- [ ] Turn the "Weekly coach" advice into a draft list of prompt rules (plain sentences are fine). You don't need Henry's code for this.
- [ ] When P4 is merged: read Henry's coach prompt, write down every rule and number it uses, and mark which of your draft rules change it.
- [ ] Pick **4-6 weeks** to compare, with a mix of good and bad weeks:
  - Matthew's weeks and Carlos's weeks, at least 2 each;
  - at least one week with a **warning** (for example one stale or missing day);
  - each week has to pass `checkCoachData`, because a blocked week never reaches Claude.
- **Done when:** the list of weeks (athlete + `windowEnd`) is at the top of your results doc.

### P1: Save the baseline
- [ ] Open the card for each chosen week. Copy `performanceSummary`, `keyInsights`, `needsAttention`, `model`, `inputTokens` and `outputTokens` from the saved `CoachInsights` doc.
- [ ] Put them in `docs/coach-prompt-tuning.md` (in the coaching-dashboard repo, on a branch `feature/coach-prompt-tuning`), in a "Before" column.
- **Done when:** every chosen week has a "Before" entry.

### P2: Change the rules
- [ ] Turn each piece of Chris's weekly-coach advice into a prompt change. Write one line per change: *what Chris said → what changed in the prompt.* For example:
  - "Chris: one bad night in a week isn't worth flagging" → "Only put sleep in needsAttention if it was short on 3 or more nights."
- [ ] Keep Haley's reply format exactly (`performanceSummary`, `keyInsights[]`, `needsAttention[]`), so your module keeps accepting it.
- [ ] Keep the "don't invent numbers" rule: every insight must point to a number in the data.
- [ ] Add the ordering rule: `needsAttention` lists the most important item first (the team view shows the first one).
- **Done when:** the prompt change is on your branch, and the change list is in the doc.

### P3: Regenerate and compare
- [ ] Clear the saved `CoachInsights` doc for each chosen week (Firebase console, Matthew's and Carlos's test weeks only). The cache only refreshes when the **data** changes, not when the **prompt** changes, so without this you'd just get the old answer back.
- [ ] Open the card for each week again. Fill in the "After" column.
- [ ] For each week, write one line: better, worse or the same, and why.
- [ ] If any week got worse, adjust the rule and repeat P3 for that week.
- **Done when:** every week has Before, After and a verdict.

### P4: Cost, PR and handoff
- [ ] **Cost:** from the saved token counts, work out the average input and output tokens per card. Then, at the current price of the model Henry uses:
  - cost per card;
  - cost per athlete per week (one card per week, because of the cache);
  - cost for a 50-athlete team per week and per semester (about 15 weeks).
- [ ] Open the PR (prompt change + `docs/coach-prompt-tuning.md`). Matthew reviews.
- [ ] Tell Kam which prompt rules changed, so his prompt tests check the new ones.
- [ ] Make your presentation slide or slides: the change list, one before/after example, and the cost.
- **Done when:** the PR is merged, Kam has the list, and your slides are in the team deck by Fri 12-4.

## Progress checklist

| Phase | Status | Branch / PR |
|---|---|---|
| P0 Read and pick weeks | Starts after Chris's notes (11-29) | — |
| P1 Baseline | Not started | `feature/coach-prompt-tuning` |
| P2 Change the rules | Not started | |
| P3 Regenerate and compare | Not started | |
| P4 Cost, PR, handoff | Not started | |

## Acceptance criteria

- [ ] 4-6 weeks from at least 2 athletes, each with a Before, After and verdict.
- [ ] Every prompt change traces back to something Chris said.
- [ ] The reply format is unchanged, so `toCoachInsightDoc` still accepts it.
- [ ] A cost table: per card, per athlete per week, per 50-athlete team per week and per semester.
- [ ] The PR is merged into `main`, and CI is green.
- [ ] Kam has the list of changed rules.

## Rules

- Only Matthew's and Carlos's data, and Chris's only if he agreed (see the notes).
- Missing data stays missing. Don't fill in or estimate days.
- The Anthropic key is Henry's, in the server `.env` only. Don't copy it anywhere.

## Related notes

- [[Sprint_2026-11-25_to_12-10]]
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]: the route and the basic prompt.
- [[T-014_Coach_AI_Insights_Schema]]: the reply format and what gets saved.
- [[T-019_Coach_AI_Guardrail_User_Stories]]: when the card doesn't run.
- [[How_AI_Feedback_Works]]: how the athlete app's rules work, and the "knobs" you can turn.
