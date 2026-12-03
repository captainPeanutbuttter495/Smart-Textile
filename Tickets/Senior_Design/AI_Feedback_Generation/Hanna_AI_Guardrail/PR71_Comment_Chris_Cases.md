Hi Hannah, nice work on the A-L draft. The folder per case and the "Does this match T-017?" lines make it easy to review.

On Nov 29 I met with Chris (CSUN volleyball, wears a WHOOP) to get an athlete's view on the AI feedback. He brought up a few more situations the coach card should handle one day. **These are out of scope for this PR and for this semester.** They're future work for you next semester. For now, please just **list them in a "Future work (next semester)" section** of the docs, so the spec and the Dec 7 presentation show we know about them. No new case folders, decisions or detection rules are needed yet.

### What to add to the Future work section

| Future case | Situation | Starting idea for next semester | Why (from Chris) |
|---|---|---|---|
| **M** | **Not enough days to know the athlete's normal resting HR.** Chris judges resting HR against the athlete's own baseline: about **10% above** it is worth watching (for example 40 → 44). With only a few resting-HR days in the week, one high day can look like a problem when it was just a late dinner | Probably **Warn**, and don't flag resting HR. Open question: how many days make a baseline | "I'd look more at resting heart rate compared to baseline." / "Maybe it was from I had a late dinner." |
| **N** | **A bad night caused by the team schedule**, for example the bus getting back from an away game at 1:30 AM. Everyone's numbers look bad, and it isn't the athlete's fault | Probably **Allow**, and that night isn't the headline. Spotting a team night needs the whole roster's data (ties in with Esmeralda's team feedback) | "We don't get back till 1:30 in the morning, of course all of our numbers are gonna look poor... Is this something we can control?" |
| **O** | **A week of poor sleep for a reason the data can't show** (stress, family, grief). A national-team coach saw a week of bad sleep, and the player had lost someone close | Probably **Allow, with wording rules**: the card never guesses a cause (partying, drinking) and suggests a check-in, not discipline | "It was more coming to my office like, let's talk about this. What's going on?" |
| **Privacy** | Some athletes wouldn't want a coach seeing their weekend or outlier nights; others want all the feedback they can get | Ideas: the card *counts* outlier nights instead of describing them; each athlete chooses what the coach can see. Consent needs Dr. Jiang's input | "I do think it's, like, a gray area." |

One or two lines per row in the Future work section is enough. You can copy the table above if that's easier.

### Optional one-liners on existing cases

If you have time, these add context to cases you already wrote. They don't change any decision:
- **A / E:** the same pattern can also come from the sensor being pushed off the skin during sleep, or the strap taken off for an event and forgotten.
- **F / J:** `workouts[]` can be wrong both ways. Some athletes log workouts by hand (so real ones can be missing), and auto-detect has logged a class presentation as a workout.
- **K:** the sources may later include `whoop` (worn on the bicep). Still Allow.

### To finish the PR

1. Add the **Future work (next semester)** section with M, N, O and Privacy, clearly marked out of scope for now.
2. Add a status column to the summary table in `AI_Generator_Blocker/README.md` (from the ticket's Phase 3).
3. (Optional) the one-liners on A, E, F, J and K.

Still aiming for merge on **Tue 12-1**. Message me if anything's unclear. Thanks!
