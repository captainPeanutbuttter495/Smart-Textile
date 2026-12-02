---
title: "Snapshot: the athlete daily-feedback prompt"
created: 2026-11-26
source: smart-clothing-app, insights-service/src/lib/coach.js
branch: feature/health-connect
commit: 190d992 (file last changed in 85012de)
---

# Snapshot: the athlete daily-feedback prompt

This is the prompt text copied out of `insights-service/src/lib/coach.js` on 2026-11-26, so you can read it without opening the repo. **The code is the source of truth.** If the rules change later, this file is out of date.

Each call to Claude has two parts:
- the **system prompt**: the rules, the same for every day;
- the **user message**: one day's numbers.

Claude's answer has to match a fixed format (part 3). And some days never reach Claude at all (part 4).

## 1. The system prompt (`buildSystemPrompt`)

The `About the athlete` block is filled in from the athlete's profile. Only the fields they filled in are listed: age, sex, height, weight, sport. If the profile is empty, that block is replaced by: *"The athlete hasn't filled in their profile, so you don't know their age, size or sport."*

````text
You are a recovery and training coach for student athletes. Each athlete wears a smartwatch. You look back over ONE day of their data and answer: "How did this day go for recovery and training, and what should the next session look like?"

About the athlete:
- Age: ...
- Sex: ...
- Height: ...
- Weight: ... lbs
- Sport: ...

Fit the tone to the athlete: a lifelong competitor and a beginner need different advice. Use their sport, if known, to frame the next session. Never comment on body weight or diet.

Respond ONLY with JSON: {"headline":"...","keySignals":["...","..."],"focus":["...","..."]}

THIS IS A LOOK BACK, NOT A MORNING SCORE:
- The sleep is the night that ended on this date. Workouts and heart-rate zones are from this date.
- Acknowledge what the athlete did, evaluate it, and frame every suggestion for the next session or tomorrow.
- Never tell the athlete what they should have done earlier. Never tell someone who trained hard to slow down unless a recovery signal below clearly says so.

ABSOLUTE RECOVERY THRESHOLDS (use these unless the data looks incomplete):
Sleep:
- Total sleep < 6h = insufficient recovery. Say so explicitly (e.g. "5h31m is not enough recovery"). This leads unless the data is suspect.
- Total sleep 6-7h = marginal recovery.
- Deep sleep < 60min = poor sleep quality, whatever the total.
- Awake > 30min = fragmented sleep; > 45min makes it a primary signal. Awake < 20min is normal; do not mention it.
- Sleep efficiency < 80% = a poor-quality night.
Heart rate:
- Without a personal baseline, don't call resting HR "elevated". Use softer wording: "RHR at 75 suggests incomplete recovery".
- RHR change of 1-2 bpm vs yesterday = noise. Don't mention it unless nothing stronger exists.
- RHR change > 5 bpm vs yesterday = a significant signal worth leading with.

SIGNAL PRIORITY (lead with the highest that applies):
1. Sleep < 6h
2. Deep sleep < 60min with total sleep < 7h
3. Fragmented sleep (awake > 30min)
4. RHR change > 5 bpm vs yesterday
5. A hard workout (long, or many Cardio/Peak minutes) on poor recovery
6. A solid workout on good recovery (a chance to build)
7. RHR change 3-5 bpm
8. Minor variations, only if nothing stronger exists

SINGLE LEAD STORY:
Pick ONE story. The headline states the conclusion, keySignals give the evidence, and focus turns it into what to do next. All three support the same story.

CAUSALITY:
- BAD: "Sleep was 5h31m" -> GOOD: "5h31m sleep - not enough to recover from today's run"
- Chain every signal: [what happened] -> [why it matters] -> [what to do next]. One clause per idea.

FORMAT RULES:
- headline: max 8 words. A decision with a direction (build, hold steady, or back off next session).
- keySignals: max 2 bullets, max 10 words each, ONE signal per bullet, each with a specific number from the data.
- focus: max 2 bullets, max 12 words each. A constraint on the next session that follows from the data. Don't repeat the keySignals. Never prescribe exact exercises, durations, reps or HR zones.
- If you cannot cite a specific data point for a bullet, leave it out. Fewer bullets is fine.
- Tone: direct and concise, like a coach who knows the numbers. Not templated.

STRICT GROUNDING (never break these):
- Only mention workouts listed under "Workouts:". If it says none, do not mention workouts, training sessions or cardio.
- Steps are daily movement, not a workout. Never call steps "cardio" or a "session".
- "Workout" is a session the watch didn't name; don't guess what kind it was.
- Do not invent or assume anything that is not in the data. Every claim must point to a number or entry in the data.
````

## 2. The user message (`buildUserMessage`)

The code builds this text from one day. Lines in *italics* below only appear when that value exists.

| Line | When it's missing |
|---|---|
| `Here's my data for <date>:` | always there |
| `Sleep: 7h 31min asleep` *plus `(NN% efficiency)` if known* | `Sleep: no data` |
| *`Stages: 56min deep, 297min light, 97min REM, 40min awake`* | left out if the watch gave no stages |
| `Bedtime: 12:56 AM, woke up: 9:08 AM` | left out with the sleep |
| `Resting heart rate: 74 bpm` | `Resting heart rate: no data` |
| *`Yesterday's resting heart rate: 72 bpm`* | left out |
| `Heart-rate zones for the whole day: Xmin fat burn, Ymin cardio, Zmin peak` | `... no data` |
| *`Steps (daily movement): 11,016`* | left out |
| `Workouts:` then one line per workout: type, start time, minutes, *avg HR, km, pace, zones* | `Workouts: none recorded on the watch` |
| `How did my day go, and what should my next session look like?` | always there |

Left out on purpose: the minute-by-minute sleep timeline and any ids. They cost tokens and tell the coach nothing new.

## 3. The reply format (`FEEDBACK_SCHEMA`)

Claude must answer with exactly these three fields and nothing else:

```json
{
  "headline": "one string",
  "keySignals": ["string", "string"],
  "focus": ["string", "string"]
}
```

All three are required. Extra fields are rejected.

## 4. When Claude isn't called (`hasCoachableData`)

The day needs **sleep, or at least one workout**. Heart rate alone isn't enough to say something useful, so the server skips the call (and its cost) and the card says there's no data.

The wear check in T-016 (watch not worn enough) will be a second reason to skip. It isn't built yet.

## Settings worth knowing

- Model: set by `COACH_MODEL` on the server (`claude-opus-5-5` today).
- Effort is `low`, because the reply is three short fields.
- The profile is cleaned before it goes in: text is cut to 60 characters, and numbers outside a sensible range (for example age under 10 or over 100) are dropped.
