---
title: Chris's advice on the AI feedback (shared notes for both prompts)
created: 2026-11-24
meeting: Fri 2026-11-27
---

# Chris's advice on the AI feedback

**What this is:** the notes from Matthew's meeting with Chris on Fri 11-27. Both prompts follow them, so the athlete and the coach are never told opposite things:
- **Athlete daily feedback** (phone app, `insights-service/src/lib/coach.js`): Matthew tunes it.
- **Coach weekly card** (dashboard): Haley tunes it, in [[T-020_Coach_Prompt_Tuning_With_Chris]].

**How to fill it in:**
- Write what Chris said in his own words where possible.
- Below each point, write what it means for the rules. Leave that part blank if it isn't clear yet; don't guess.

## Before the meeting (checklist)

- [ ] 2-3 of Matthew's days and 2-3 of Carlos's days, each with the day's numbers next to the feedback, and **no names** on the sheet
- [ ] Mix: a good night, a short night, a hard training day, a rest day
- [ ] [[How_AI_Feedback_Works]] open, to walk through the rules and the "which signal wins" list
- [ ] The questions below

## Consent

- [ ] Chris agrees his own data can be used **to test the app**: yes / no
- [ ] Chris agrees his data can be **analyzed** by the analytics team (Kyle, via Brandon): yes / no
- [ ] Chris agrees his data can be **shown in the senior design presentation** (Dec 7-10): yes / no
- [ ] Chris wants **updates** on any analysis of his data: yes / no

## Questions to ask

For each unlabeled day:
1. Is the headline the right call: build, hold steady or back off?
2. Did it pick the right thing to lead with? What would you have led with?
3. Is the focus advice something you'd actually tell an athlete? Too vague, or too cautious?

In general:

4. Are the thresholds right for college athletes? (sleep < 6 h, deep sleep < 60 min, awake > 30 min, resting HR change > 5 bpm)
5. What should it know that it doesn't: history, how the athlete felt, the practice schedule, HRV?
6. **For a coach looking at a whole week:** what would you want flagged? What can be ignored, for example one bad night?
7. What would make a coach stop trusting the card?

## Daily athlete (the phone app's feedback)

| What Chris said | What it means for the rules | Changed? |
|---|---|---|
| | | |

## Weekly coach (the dashboard card)

| What Chris said | What it means for the rules | Changed? |
|---|---|---|
| | | |

## Both (shared thresholds)

The definitions both prompts must agree on (short sleep, fragmented sleep, a meaningful resting-HR change, a hard day):

| Signal | Current rule | Chris's view | New rule |
|---|---|---|---|
| Total sleep | < 6 h insufficient, 6-7 h marginal | | |
| Deep sleep | < 60 min is poor quality | | |
| Awake time | > 30 min fragmented, > 45 min a main signal | | |
| Resting HR vs yesterday | 1-2 bpm noise, > 5 bpm significant | | |
| Hard workout | long, or many cardio/peak minutes | | |

## Open questions after the meeting

-
