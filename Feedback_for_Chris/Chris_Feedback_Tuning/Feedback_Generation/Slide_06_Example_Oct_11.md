---
title: "Slide 6: Example, Oct 11 (Matthew's real day)"
deck: "Coach AI Feedback: Status and Sprint to Dec 7 (2026-11-25)"
slide: 6
created: 2026-11-25
---

# Slide 6: Example, Oct 11 (Matthew's real day)

## The one thing to get across

**The rules worked exactly as written, and the feedback was still wrong.** That's not a bug in the code. It's a limit of the rules, which only see numbers. This is the reason we tune with a real athlete (Chris) instead of guessing.

## The setup (say this first)

This is a real day from my own watch: Sunday, Oct 11. It's the same day Chris already gave his first reaction to. Claude saw **only this one day**: no earlier days, no notes, nothing about how I felt.

## The slide has three cards. Go left to right

### 1. "The day" (left): what Claude saw

| Number | What it means |
|---|---|
| **7 h 31 m sleep** (12:56 AM to 9:08 AM) | A normal-length night. Over the 7 h line from slide 5. |
| **40 min awake** | Spread through the night. Over the 30 min "broken-up sleep" line. |
| **56 min deep sleep** | Just under the 60 min line, so the table on slide 5 calls it "poor quality". |
| **Resting HR 74 (+2 vs yesterday)** | A 2 bpm change is day-to-day noise under the rules. |
| **12-min run at 8:53 PM, avg HR 175** | 1.0 mile. A short run, but hard: the day had 9 min in Peak (the hardest heart-rate zone) and 10 min in Cardio. |

(Also 11,016 steps, but steps are daily movement, not a workout, so they don't affect the call.)

### 2. "Going down the list" (middle): how the rules decided

This is the priority list from slide 5, top to bottom. Claude leads with the **first item that's true**:

1. **Sleep under 6 h?** No, 7 h 31 m.
2. **Deep under 60 min *and* total under 7 h?** Deep is 56, but the total is over 7 h, so **no**. (This is the "deep sleep shows up twice" point from slide 5.)
3. **Awake over 30 min?** **Yes, 40 min.** So broken-up sleep becomes the lead story.

Then the rest of the day fills in around that story:
- **+2 bpm resting HR** is noise, so it's left out.
- **The run** matches item 5, "a hard workout on poor recovery". That pushes the decision to **hold steady**, not build.

> Note: the slide shows "• 1." with a bullet and a number together. That's a formatting slip, not two different lists.

### 3. "What it said" (right): the output, and why it was wrong

The feedback was:

> **"Hold steady next run: sleep was fragmented"**
>
> Key signals:
> - 40 min awake overnight: fragmented sleep despite 7h 31m total
> - Deep sleep only 56 min: limited physical recovery
>
> Focus:
> - Keep the next run conversational; avoid pushing into peak effort again
> - Protect tomorrow's sleep window to rebuild deep sleep before building

Point out that it followed every rule from slide 5:
- **One story:** the headline, both signals and both focus points are all about "sleep was broken, so don't push".
- **Real numbers:** every signal quotes the data (40 min, 7 h 31 m, 56 min).
- **Look back:** it frames the next run; it doesn't say "you shouldn't have run".
- **Deep sleep** still shows up as a key signal. It just didn't get the headline.

**Why it was wrong in real life:**
- The 40 min of wake-ups were **my alarms**, not bad sleep.
- It was my **first run in weeks**, and it started as an easy jog; my heart rate climbed from there.

So "hold steady, your sleep was fragmented" was the right answer **to the numbers**, and the wrong answer **for me**. The rules can't tell an alarm from restless sleep, or a first run back from a normal hard session.

## One more thing worth mentioning

When I generated feedback for the same day a second time, it worded it differently: **"Short hard run on choppy sleep - hold steady"**. Same decision (hold steady), same story (sleep plus a hard run), different words. Claude isn't word-for-word repeatable, but the rules keep the **decision** the same. That's also why the app saves each day's feedback instead of regenerating it every time.

## A 60-second version you can read out

> "Here's one real day of mine, Oct 11, going through those rules.
> I slept 7 and a half hours but was awake 40 minutes during the night, had 56 minutes of deep sleep, and did a short, hard 12-minute run.
> Going down the list: not under 6 hours. Deep sleep is under 60, but the total is over 7 hours, so that one doesn't lead. Awake over 30 minutes, yes, so broken-up sleep is the story. The hard run on top of that makes it 'hold steady'.
> And that's exactly what it said: 'Hold steady next run: sleep was fragmented.'
> The rules worked perfectly, and it was still wrong. The wake-ups were my alarms, and it was my first run in weeks. The rules only see numbers, so they can't know that. That's why we're showing this to Chris instead of guessing at better numbers ourselves."

## Questions you might get

- **"So is the AI broken?"** No. It did exactly what the rules say. The rules are what need input from someone who trains.
- **"Couldn't you just add a note like 'alarms woke me'?"** Maybe. That's one of the questions for Chris: would an athlete actually type a one-line note each day, or is that a chore?
- **"Why didn't deep sleep lead? 56 is under 60."** It only leads when total sleep is also under 7 h. This night was 7 h 31 m, so it shows up as a signal but not the headline.
- **"Would the coach card see this the same way?"** The coach card looks at 7 days, not one, so one bad-looking night matters less there. Chris's notes will set the shared thresholds for both.

## Sources

- The day and the feedback: `Feedback_for_Chris/Feedback_for_Chris.md`
- The walk-through: `Feedback_for_Chris/How_AI_Feedback_Works.md`, Step 3
- The rules: `insights-service/src/lib/coach.js`, `buildSystemPrompt`
