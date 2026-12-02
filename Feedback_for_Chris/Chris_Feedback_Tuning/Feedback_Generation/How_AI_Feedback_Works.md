# How the AI daily feedback works (and what to tune with Chris)

Written 2026-11-24 for the Dr. Jiang meeting. It describes the code as it is today on `feature/health-connect`.

## The short version

1. The phone reads one day from the watch: sleep, resting heart rate, heart-rate zones, steps and workouts.
2. The phone sends that day to our server (`insights-service`).
3. The server turns the day into a short text summary and sends it to Claude (model `claude-opus-5-5`), together with a long set of **rules**.
4. Claude answers with exactly three things: a **headline**, up to two **key signals**, and up to two **focus** points.
5. The app shows that on the AI Feedback card and saves it, so the same day isn't paid for twice. "Regenerate" asks again.

**The judgement comes from the rules, not from any math we wrote.** Claude decides what matters by following the rules we wrote into the prompt (`insights-service/src/lib/coach.js`, `buildSystemPrompt`). To change how it judges a day, we change those rules. That's the part Chris can help with.

---

## Step 1: what Claude actually sees

For one day, the message looks like this (the Oct 11 day that Chris already saw):

```
Here's my data for 2026-10-11:

Sleep: 7h 31min asleep
Stages: 56min deep, 4h 57min light, 1h 37min REM, 40min awake
Bedtime: 12:56 AM, woke up: 9:08 AM
Resting heart rate: 74 bpm
Yesterday's resting heart rate: 72 bpm
Heart-rate zones for the whole day: ...min fat burn, 10min cardio, 9min peak
Steps (daily movement): 11,016

Workouts:
- Run at 8:53 PM: 12min, avg HR 175 bpm, 1.6 km, ...

How did my day go, and what should my next session look like?
```

It also gets the athlete's profile if they filled it in: age, sex, height, weight, sport.

**What it does NOT see:**
- Any other day. No history, no personal baseline, no weekly trend.
- How the athlete felt, or any notes ("alarms woke me", "first run back").
- HRV, breathing rate or SpO2 (we don't send them).
- The minute-by-minute sleep timeline (left out to save cost).

**When it doesn't run at all:** if the day has no sleep and no workout, the server skips Claude and the card says there's no data. Heart rate alone isn't enough.

**How the zones are worked out** (before Claude sees them): max HR = 220 − age. If we have resting HR, zones use heart-rate reserve: fat burn from 40%, cardio from 60%, peak from 85% of the reserve. Without resting HR: 50% / 70% / 85% of max.

---

## Step 2: the rules Claude follows

### Its job
"A recovery and training coach for student athletes." It looks back at ONE day and answers: *how did this day go for recovery and training, and what should the next session look like?*

It's told to fit the tone to the athlete (a lifelong competitor vs. a beginner), use their sport if known, and **never comment on body weight or diet**.

### The thresholds (these are the numbers that drive the judgement)

| Signal                  | Rule        | What Claude does                                                                      |
| ----------------------- | ----------- | ------------------------------------------------------------------------------------- |
| Total sleep             | < 6 h       | "Insufficient recovery", say it outright; it leads                                    |
| Total sleep             | 6 to 7 h    | "Marginal recovery"                                                                   |
| Deep sleep              | < 60 min    | Poor sleep quality, whatever the total                                                |
| Awake time              | > 30 min    | Fragmented sleep; > 45 min makes it a main signal; < 20 min, don't mention            |
| Sleep efficiency        | < 80%       | Poor-quality night                                                                    |
| Resting HR              | no baseline | Don't call it "elevated"; use softer words ("RHR at 75 suggests incomplete recovery") |
| Resting HR vs yesterday | 1 to 2 bpm  | Noise, ignore                                                                         |
| Resting HR vs yesterday | > 5 bpm     | Significant, worth leading with                                                       |

These were picked by us (ported from an earlier project), not by a coach. **This table is the main thing to check with Chris.**

### Which signal wins (the headline)
Claude picks the **highest** item on this list that applies to the day:

1. Sleep < 6 h
2. Deep sleep < 60 min **and** total sleep < 7 h
3. Fragmented sleep (awake > 30 min)
4. Resting HR changed > 5 bpm vs yesterday
5. A hard workout (long, or lots of cardio/peak minutes) on poor recovery
6. A solid workout on good recovery ("a chance to build")
7. Resting HR changed 3 to 5 bpm
8. Small changes, only if nothing stronger exists

**Sleep problems always beat training.** A great workout only becomes the story if sleep was fine.

### One story
The headline, key signals and focus must all tell the **same** story:
- **Headline** = the conclusion. Max 8 words, and it has to be a decision: **build**, **hold steady**, or **back off** next session.
- **Key signals** = the evidence. Max 2 bullets, max 10 words each, one signal per bullet, each with a real number from the data.
- **Focus** = what to do next. Max 2 bullets, max 12 words each. A limit on the next session, **never** exact exercises, durations, reps or HR zones.

It's told to chain the reasoning: *what happened → why it matters → what to do next*. Example: not "Sleep was 5h31m" but "5h31m sleep, not enough to recover from today's run".

### Look back, don't scold
- The sleep is the night that ended on that date. Workouts are from that date.
- Never say "you should have…". Frame everything for **tomorrow / the next session**.
- Never tell someone who trained hard to slow down **unless a recovery signal clearly says so**.

### Don't make things up
- Only mention workouts that are listed. If there are none, don't mention training at all.
- Steps are daily movement, not a workout.
- An unnamed "Workout" stays unnamed; don't guess the sport.
- Every claim must point to a number in the data. If it can't, drop the bullet.

---

## Step 3: walking through the Oct 11 example

Data: 7h 31m sleep, **40 min awake**, **56 min deep**, RHR 74 (+2), 12-min run at avg HR 175 with 9 min in peak.

Going down the priority list:
1. Sleep < 6 h? No (7h 31m).
2. Deep < 60 **and** total < 7 h? Deep is 56, but total is over 7 h, so no.
3. Awake > 30 min? **Yes (40 min)**, so this is the lead story.

The +2 bpm RHR is "noise", so it's ignored. The hard run counts as "hard workout on poor recovery", which pushes the decision toward **hold steady**.

Result: **"Hold steady next run: sleep was fragmented"**, with key signals "40 min awake…" and "deep sleep only 56 min…", and focus "keep the next run conversational…".

What it got wrong: the wake-ups were **alarms**, and it was the **first run in weeks**. The rules had no way to know that.

---

## What we can change (the knobs)

| Knob | Where | Example change |
|---|---|---|
| Thresholds | the table above, in the prompt | Awake > 45 min before calling it fragmented; deep sleep cut-off by age |
| Priority order | the 1 to 8 list | Let a big training day lead over a mildly short night |
| Format | headline/signals/focus limits | Allow 3 signals; allow a light, specific suggestion |
| Tone | "fit the tone…" line | More encouraging, more blunt, sport-specific wording |
| What it's given | `buildUserMessage` | Add the last 7 days, a personal RHR baseline, an athlete note, HRV |
| When to skip | `hasCoachableData` + the wear check (T-016, not built yet) | Don't run if the watch was off most of the day |

Rules and format are a **prompt edit** (quick). Giving it more data (history, notes, HRV) is **new code** on the phone and server.

---

## The plan with Chris

1. Collect real days from **me and Carlos**: a mix of good nights, short nights, hard days, rest days.
2. Generate feedback for each day with the current rules.
3. Show Chris each day's **numbers next to the feedback**. Ask:
   - Is the headline the right call: build, hold or back off?
   - Did it pick the right thing to lead with? What would you have led with?
   - Are the thresholds right for college athletes (sleep, deep sleep, awake time, RHR change)?
   - Is the focus advice something you'd actually tell an athlete? Too vague, too cautious?
   - What would you want it to know that it doesn't: history, how they felt, practice schedule, HRV?
4. Turn his answers into rule changes, regenerate the **same days**, and show him before vs. after.

**Things to keep honest:** only use our own data (me and Carlos, with consent), and keep days with missing watch data marked as missing, not filled in.

## Where this lives in the code

- `insights-service/src/lib/coach.js`: the rules (`buildSystemPrompt`), the day summary (`buildUserMessage`), the skip check (`hasCoachableData`), and the reply format (`FEEDBACK_SCHEMA`).
- `insights-service/src/routes/insights.js`: the `/api/insights/generate-from-day` endpoint.
- `SmartClothingApp/src/utils/daySamples.js`: the heart-rate zone math.
- `SmartClothingApp/src/screens/DailySummary/AIFeedbackSection.jsx`: the card, the saved feedback and Regenerate.
