---
title: "Slide 5: The rules Claude follows"
deck: "Coach AI Feedback: Status and Sprint to Dec 7 (2026-11-25)"
slide: 5
created: 2026-11-25
---

# Slide 5: The rules Claude follows

## The one thing to get across

**Claude doesn't decide on its own what matters. We wrote the rules into the prompt, and Claude follows them.** The slide shows those rules. We picked the numbers ourselves, not a coach, and that's why we're meeting Chris.

## Where the rules come from

All of it is written as plain text in the athlete app's prompt (`insights-service/src/lib/coach.js`, `buildSystemPrompt`). Every time feedback is generated, Claude gets this text first, then the athlete's day. There's no math model and no training: changing a number in the prompt changes the feedback.

## The slide has three parts. Explain them in this order

### 1. The table (left): "what counts as bad"

Each row **labels** one signal. It says when a number is a problem; it doesn't decide yet what the feedback leads with.

| Signal | What it means in plain words |
|---|---|
| Total sleep | Under 6 h isn't enough to recover. 6-7 h is borderline. 7 h or more is fine. |
| Deep sleep | Under 60 min of deep sleep is a poor-quality night, even if the total looked OK. |
| Awake time | Over 30 min awake in the night is broken-up sleep. Over 45 min is serious enough to lead with. (Under 20 min is normal, and the prompt says not to mention it.) |
| Sleep efficiency | Time asleep divided by time in bed. Under 80% is a poor night. |
| Resting HR vs yesterday | Compared with yesterday only. A change of 1-2 bpm is normal day-to-day noise and gets ignored. Over 5 bpm is a real signal (often stress, illness or not recovering). |

**Say:** "The table answers 'is this number a problem?'"

### 2. The numbered list (right): "which problem wins"

A day often has several things going on, but the feedback tells **one story** (the headline, the 2 key signals and the 2 focus points all back up the same point). So Claude needs a tie-breaker. It goes down the list and **leads with the highest item that's true**:

1. Sleep under 6 h
2. Deep sleep under 60 min **and** total sleep under 7 h
3. Broken-up sleep (awake over 30 min)
4. Resting HR changed by more than 5 bpm
5. A hard workout on poor recovery → hold back next time
6. A solid workout on good recovery → OK to build
7. Resting HR changed by 3-5 bpm
8. Small changes, only if nothing else applies

**Say:** "The list answers 'out of everything that's true today, what do we lead with?'"

**Two things people may notice:**
- **Sleep is above training (1-4 above 5-6).** That's what "sleep beats training" means in the bottom box: if the night was bad, the feedback is about recovery, even after a big workout.
- **Deep sleep shows up twice, with different rules.** The table calls any night under 60 min deep "poor quality". But it only **leads** (item 2) when total sleep is also under 7 h. With a long night, low deep sleep can still be mentioned, but it doesn't take the headline. Slide 6 (Oct 11) is exactly this case: 56 min deep sleep but 7 h 31 m total, so item 2 didn't apply and item 3 (40 min awake) led.

### 3. The bottom box: "how to say it"

| On the slide | What it means |
|---|---|
| Sleep beats training | See above: recovery problems lead over workouts. |
| One story across headline, signals and focus | The three parts of the feedback all make the same point. No mixed messages. |
| Look back, don't scold | The feedback is about the day that already happened. It never says "you should have slept more". It frames everything for the *next* session. |
| Every claim needs a real number, or it's dropped | Each key signal has to quote a number from the data ("40 min awake"). If Claude can't point to a number, it leaves the bullet out. This is how we stop it inventing things. |

## A 60-second version you can read out

> "This is what drives the feedback. It isn't magic. It's rules we wrote into the prompt.
> The table on the left says when a number is a problem: under 6 hours of sleep, under an hour of deep sleep, more than half an hour awake, and so on.
> But a day usually has several things going on, and the feedback only tells one story. So the list on the right is the tie-breaker. Claude goes down it and leads with the first thing that's true. Sleep problems come before workouts, because if you didn't recover, that matters more than how hard you trained.
> The box at the bottom is how it talks: one message, look back instead of scolding, and every claim has to point to a real number, or it's dropped.
> The important part: we picked these numbers, not a coach. That's why we're meeting Chris on Friday. Next slide, I'll show one real day going through these rules."

## Questions you might get

- **"Where did the numbers come from?"** They were carried over from an earlier version of the project and match general sleep guidance. Nobody who coaches chose them, and that's the gap Chris fills.
- **"Is resting HR compared with the athlete's normal?"** No, only with yesterday. There's no personal baseline yet, so the prompt also tells Claude not to call a resting HR "elevated" on its own.
- **"Does the coach card use the same rules?"** Not yet. Henry's coach card has its own prompt over 7 days (slide 7). After Chris's notes, both prompts share the same thresholds so they never contradict each other.
- **"What if the data is wrong, like the watch was off?"** These rules assume the data is right. Deciding when *not* to give feedback is the guardrail work (Hannah's user stories, slide 8).
