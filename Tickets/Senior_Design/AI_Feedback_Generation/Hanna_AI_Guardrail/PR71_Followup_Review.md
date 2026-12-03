> **For Matthew, not part of the comment.** Reviewed 2026-12-03 against PR #71 at commit `34ed644` (Nov 28) and Henry's `checkCoachData` on PR #89 (`server/modules/athletes/dataQuality.js`).
>
> - Hannah closed issue #65 on Dec 2, but PR #71 is still open, not merged, and has no commits after Nov 28. The Nov 30 asks (Future work section, status column) aren't in it.
> - Three points below are **your call** before you paste: F's new Block rule (item 5), what counts as a usable day (item 6), and mixed sources (item 7). I wrote my recommendation into each; edit them if you disagree.
> - Everything under the line is the comment to paste into PR #71.

---

Hi Hannah, I went through all 14 files. The stories are clear and every case A-L has the four lines plus the three journeys, so the hard part is done. I saw issue #65 was closed last night, but this PR hasn't merged yet and it has no commits since Nov 28, so the PR is still the open item. No need to reopen the issue; let's just finish it here.

I also compared each story with what Henry built in `checkCoachData` (PR #89), since your stories are the rules his code follows. That's where most of the notes below come from.

### Still open from the Nov 30 comment

1. **Future work (next semester) section** with M, N, O and Privacy, marked out of scope. You can copy the table from my earlier comment.
2. **Status column** in the summary table in `AI_Generator_Blocker/README.md`. I filled in what I found so you can paste it:

| Case | Decision | Status |
|---|---|---|
| A | Warn | Built, with a known bug in the time window (Henry is fixing it) |
| B | Allow | Built (nothing to detect) |
| C | Warn | Not built: needs the workout type |
| D | Allow | Built (nothing to detect) |
| E | Warn | Not built: the day counts, but no warning is shown |
| F | Warn | Built for Warn |
| G | Block | Built |
| H | Warn / Block | Built |
| I | Block | Built |
| J | Allow | Built (nothing to detect) |
| K | Allow | Built, but the code shows a warning (see item 7) |
| L | Warn | Partly: the day counts, but no warning is shown |

### Fixes in the stories

3. **Case A, "Does this match T-017?"** It says No, but this is T-017 #5 (watch off overnight: that night's sleep doesn't count, warn). Please change it to Yes. Also replace "the athlete's usual sleep window" with something the code can check: no heart-rate readings from midnight to `sleep.wakeTime` on that day's document. (T-017 said "to `bedTime`", which was our mistake: the document for a day holds the night that ended that morning.)
4. **Case H and journey 3: count from yesterday, not today.** The window ends yesterday, so "more than 2 days old" is counted from yesterday. As written, your "3 days ago" example wouldn't warn in the code. Easiest fix: say "counted from yesterday" in the detection line and use "4 days ago" in the example.
5. **Case F: the new Block rule.** T-017 #6 is Warn only, and that's what's built. Your Block at 4 or more workout-only days is a reasonable idea, but it's a change to the rules, so the line should read "Partly: adds a Block" instead of "Yes". My suggestion: keep F as **Warn** this semester and move the Block idea to a short "Thresholds to reconsider" list in the README (case G already points to that list, but it doesn't exist yet).
6. **Case G: what counts as a usable day.** The story says a day counts if `steps` or `heart.hr5min` is present. The code is stricter: a day counts if it has at least 2 hours of heart-rate readings, or a real sleep record, or a workout. `steps` alone doesn't count. I'd go with the code's version, because a step total alone doesn't show the watch was worn long enough to say anything about recovery. Please update G (and the sentence in F that repeats it).
7. **Case K: mixed sources.** Your story says Allow with nothing flagged. Henry's code adds a warning any time two sources appear in the week, which turns the whole card into a warned card. I think your story is right, so I'll ask Henry to change the code. No change needed from you; just mark it in the status table.
8. **Case L, "Does this match T-017?"** T-017 #7 doesn't treat a day with `hr5min` null as unusable. It says coverage is unknown and falls back to sleep and workouts, which is what you propose. So this one is closer to Yes. Keep your Warn sentence; that part is new and good.
9. **Case J, last line.** The "back off after short sleep" example was a watch put on late, so it belongs to case A. Case J came from the Nov 10 meeting (a real day spent studying). Please reword that sentence.
10. **Case B.** `steps` is one total for the whole day, so we can't see steps "for that window". Drop that clause; the heart-rate gap is enough.

### Small things

11. **One line on combining cases** in the README: if any case blocks, the card is blocked; otherwise every warning that applies is listed. Journey 3 already shows this, it just isn't stated.
12. **Location.** Please move the folder to `docs/coach-ai-guardrails/` so it sits next to `docs/coach-insights-schema.md`. Keeping one file per case is fine.
13. **README status line.** It still says "Draft, needs review". Change it once the items above are in.

### After this merges

- Copy the stories into the specification, under "Unexpected cases: when AI feedback is not generated".
- Send Henry the short summary: which cases block, which warn, and what differs from his code (E and L need a warning, K shouldn't warn, and the card sentences should use your wording).
- The status table above is your slide for Dec 7.

Items 1-4 and 6 are the ones I need before merging. The rest are quick. Message me if anything is unclear, and thanks for the careful work on these.
