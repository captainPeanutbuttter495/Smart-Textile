---
title: Chris's advice on the AI feedback (shared notes for both prompts)
created: 2026-11-24
meeting: Sun 2026-11-29 (moved from Fri 11-27)
updated: 2026-11-30
---

# Chris's advice on the AI feedback

**What this is:** notes from Matthew's call with Chris (CSUN men's volleyball) on **Sun 11-29**. All three prompts follow them, so the athlete and the coach are never told opposite things:
- **Athlete daily feedback** (phone app, `insights-service/src/lib/coach.js`): Matthew tunes it.
- **Coach weekly card** (dashboard): Haley tunes it, in [[T-020_Coach_Prompt_Tuning_With_Chris]].
- **Team feedback for the roster** (dashboard): Esmeralda, in P4 of [[T-022_Team_Feedback_From_Coach_Roster]].

**How to read it:** "What Chris said" is close to his own words. "What it means for the rules" is our reading. Where he gave no number, the cell says so. Don't invent one.

**About Chris:**
- He records with a **WHOOP worn on his bicep**, not a watch on the app. He has used it since about spring 2023, with a gap from July 2024 to March 2025.
- He turned WHOOP's automatic workout detection off and logs workouts by hand, because it once logged a presentation he gave as a workout.
- Practice is paused until **Dec 30**. There are open gyms and lifting until then.

## Consent

- [x] Chris will share his WHOOP data for the coming week ("I will definitely make sure data is good for the next week").
- [ ] Analytics team (Kyle, via Brandon): **not asked yet**. Chris said nobody from that team has contacted him.
- [ ] Shown in the senior design presentation (Mon Dec 7): **not asked yet**. Ask before his data goes on a slide.
- [ ] Wants updates on any analysis of his data: not asked.

## Daily athlete (the phone app's feedback)

| What Chris said | What it means for the rules | Changed? |
|---|---|---|
| "It just says sort of general... Maybe under that, you have a couple tips... 'Try to get to bed same time or do these couple things before bed.' Just some actionable tips" | Add 1-2 **actionable tips** under the focus, tied to the day's weak signal. That needs a new reply field (for example `tips`), plus changes to the schema, the card and the saved feedback. He named only one tip: **same bedtime**. Any other tip has to come from a source we can cite, not from him | No |
| Sleep has three parts: "quantity, quality, and consistency. And consistency helps more than even I thought... You can get six hours one night, but if you're... going to bed at the same time, that's better than going to bed late and sleeping for ten hours" | Add a **consistency rule** that uses bedtime and wake time. We already send them, but no rule uses them. It needs the last few nights, so the input has to cover more than one day | No |
| Most growth hormone is released in the first sleep cycle, so going to bed at 2 instead of the usual 11 misses it | The reason behind the consistency rule. It can go in the wording ("a late bedtime cuts into recovery") | No |
| "Elite athletes are trying to get ten hours, either from overnight sleep or naps... that won't be possible for most students. But just knowing how can I make the sleep I am getting... the best quality" | Don't praise 7 h as "fine". At most it's "OK". Keep the focus on making the sleep they get count. **He gave no new hard number** | No |
| "Based on what I did yesterday, will I need more sleep to recover from that?" | A hard day followed by a short night is the stronger signal | Already the rule (priority #5) |
| "I don't like the term sleep debt... you can't really make up missed sleep" | **Never use "sleep debt"** in the reply | No |
| Naps "over twenty, thirty minutes could actually harm your sleep". 20-30 minute naps help focus and mood. "Focus on the nighttime sleep as the most important" | Don't add naps to the night's total. A long nap could be mentioned as a reason for a late bedtime. Today the app drops naps, so this needs app work later | No |
| "If I'm feeling good throughout the day, I try not to focus too much about my score... maybe it was from... a late dinner" | Present a poor number as **possible reasons**, not a verdict. This supports a one-line "how do you feel" note from the athlete later | No |

## Weekly coach (the dashboard card for one athlete)

| What Chris said | What it means for the rules | Changed? |
|---|---|---|
| "I'd look more at resting heart rate compared to baseline... his average over the past couple weeks [is 57]... it jumps to 66... no matter how good he feels going into practice, I might wanna tone back the amount of volume, the amount of jumps... sprints" | `needsAttention` is driven by resting HR **against the athlete's own baseline**. The wording can suggest a lighter load, **even if the athlete says they feel fine** | No |
| "Maybe a 10% increase. So let's say I'm at a forty and one day I'm at a 44. That's not the biggest deal, but... this guy might be someone to watch" | About **10% above baseline = watch**, not alarm. He said he was "picking a number", so 10% is a starting point | No |
| The Brazil story: a coach saw a player sleep badly for a week and said "let's talk about this, what's going on?" The player had lost someone close. "A good coach will... have a professional conversation... instead of automatically being accusatory" | **Tone rule:** never guess a cause (partying, drinking) and never accuse. Suggest a check-in | No |
| "If I'm seeing the average go up throughout a couple months... these guys aren't recovering as well as they should be... I might dial back the load" (for example 50, then 51, then 52, week over week) | A slow rise across weeks means too much load. It needs earlier weeks, so it's **future work** (monthly and season views) | Future |
| Privacy is "a gray area". Some athletes wouldn't want the coach to see their weekend nights, others "would love all the feedback". Maybe the coach sees "how many days per month are there the significant outliers" | Count outlier nights instead of describing them, and ask each athlete for consent. **Future work**, needs Dr. Jiang | Future |

## Team feedback (the coach's roster)

| What Chris said | What it means for the rules | Changed? |
|---|---|---|
| "The day to day should be compared to baseline. The month to month should be... are we going too hard? And then the overall numbers compared to each other... maybe in the off season" | Two lenses: **day to day** (who is above their own baseline) and **trend** (is the whole team drifting up). Comparing athletes with each other is for off-season planning, not this view | No |
| An away game in San Diego, back at 1:30 AM: "of course all of our numbers are gonna look poor... is this something we can control? Is this a circumstance of our schedule?" | If most of the roster has a short night on the **same date**, call it a team or schedule event, not an individual problem | No |
| Coaches could share toolkits. He made sleep and dopamine PDFs for his recovery club | A future feature | Future |

## Both (shared thresholds)

| Signal | Current rule | Chris's view | New rule |
|---|---|---|---|
| Total sleep | < 6 h insufficient, 6-7 h marginal | Elite target is about 10 h (night plus naps). Students rarely get there, so make the sleep you get count | Keep < 6 h. Don't call 7 h "fine". No new number |
| Sleep consistency | No rule | Matters more than expected: same bedtime and wake time | **New:** compare bedtime and wake time with recent nights. The threshold (for example a shift of more than 1 h) is ours to pick and test |
| Deep sleep | < 60 min is poor quality | Not discussed directly | Unchanged |
| Awake time | > 30 min fragmented, > 45 min a main signal | Not discussed | Unchanged |
| Resting HR | vs yesterday: 1-2 bpm is noise, > 5 bpm significant | Against the athlete's **baseline** (the average of the past couple of weeks). About **10%** above = watch | **New:** vs the recent average, about 10%. Needs several days of history |
| Hard workout | Long, or many cardio/peak minutes | How much sleep you need depends on what you did yesterday | Unchanged (already priority #5) |
| Naps | Ignored | 20-30 min is good, long naps hurt the night, night sleep matters most | Keep naps out of the night's total |
| Wording | None | No "sleep debt", no accusations, poor numbers have possible reasons | **New** wording rules in all prompts |

## Next metrics he suggested (future work)

- **HRV:** "how well you can adapt to both physical and emotional stress". He'd put it with total sleep and resting HR. We don't read HRV today.
- **Heart rate during practice:** shows who struggles in practice even if they sleep well.
- **The same test workout in August**, compared across athletes.
- His "big three": sleep, heart rate during practice, and resting heart rate against baseline.

## Open questions after the meeting

- **Consistency threshold:** how big a bedtime shift counts is ours to choose and test. Chris gave no number.
- **Baseline window:** Chris says "the past couple weeks", but the coach card only has 7 days. The card can only use its own week until longer windows exist.
- **Consent:** ask Chris about the presentation and the analytics team.
- **Chris's data:** his WHOOP export has to go into `DailyStats` (with `source: "whoop"`) before he can be on the demo roster.
