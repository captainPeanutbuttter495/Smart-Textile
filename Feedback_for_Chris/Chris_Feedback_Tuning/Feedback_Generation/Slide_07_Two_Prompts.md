---
title: "Slide 7: Two products, two prompts"
deck: "Coach AI Feedback: Status and Sprint to Dec 7 (2026-11-25)"
slide: 7
created: 2026-11-25
---

# Slide 7: Two products, two prompts

The rest of the slide explains itself (one day vs 7 days, athlete vs coach, separate prompts, shared rules). These notes cover the **Reply** row for the coach card: `performanceSummary`, `keyInsights`, `needsAttention`.

## What the "Reply" row means

When Claude answers, it doesn't send free text. It sends a small **JSON object with fixed fields**, so the app knows which part goes where on the card and can check that nothing is missing. Each product has its own three fields:

| Athlete app (daily) | Coach card (weekly) |
|---|---|
| `headline` | `performanceSummary` |
| `keySignals` | `keyInsights` |
| `focus` | `needsAttention` |

The three coach fields are the three sections of the **AI-Powered Insights** card on Athlete Info (Carlos's design: summary, insights, attention). Haley defined them in the `CoachInsights` schema (`docs/backend/coach-insights-schema.md`, section 6 "Claude Reply Format"), and her save module rejects a reply that doesn't have all three.

## The three fields

### `performanceSummary`: "how was this athlete's week?"
- **One sentence or short paragraph** (a single string).
- The overall picture of the 7 days, written for the coach.
- **Like the athlete's `headline`**: it's the conclusion. But the headline is a decision for the athlete ("hold steady next run"), and the summary is a description for the coach ("a stable week with consistent sleep").

### `keyInsights`: "what patterns back that up?"
- **A list** of short points.
- Trends across the week, each supported by the athlete's data, for example "resting HR stayed consistent" or "sleep averaged about 7.5 h a night".
- **Like the athlete's `keySignals`**: the evidence. The difference is that the athlete's signals are about one day, while these are about the **week** (averages, trends, changes over the 7 days).

### `needsAttention`: "what should the coach look at?"
- **A list** of concerns, and it **can be empty**.
- Things the coach may want to check or talk to the athlete about, for example several short nights in a row or resting HR creeping up across the week.
- **An empty list (`[]`) means "nothing to worry about this week."** That's a valid, good answer. Haley's schema says it must be `[]`, not missing.
- **This one is the least like the athlete side.** `focus` tells the athlete what to do next session. `needsAttention` doesn't tell anyone what to do; it **flags** things for the coach, who decides.

## Example (from Haley's schema doc)

This is the example in the schema doc, not real output. The card isn't built yet, so there's no real coach reply to show.

```json
{
  "performanceSummary": "The athlete maintained stable cardiovascular performance throughout the week.",
  "keyInsights": [
    "Average resting heart rate remained consistent.",
    "Sleep duration averaged approximately 7.5 hours per night."
  ],
  "needsAttention": []
}
```

Read it as: a calm week, two supporting trends, nothing flagged.

## When the week is blocked

If `checkCoachData` blocks the week (for example only 3 of 7 days have data), **Claude isn't called**. All three fields are saved as `null`, and the card shows the reasons instead. So:
- `null` means "no AI answer was generated";
- `[]` in `needsAttention` means "the AI looked and found nothing to flag".

## What isn't decided yet

The athlete fields have strict rules (headline max 8 words, max 2 signals with a real number each, and so on). **The coach fields don't have those rules yet.** Henry writes the first coach prompt in his card (T-017 P4), and Haley tunes it with Chris's advice (T-020), for example:
- how many insights, and how long each one is;
- what's serious enough to go in `needsAttention` over a week (that's one of the questions for Chris);
- that every insight has to quote a real number, like the athlete side.

## A 30-second version you can read out

> "Both prompts make Claude answer in three fixed parts, so the app knows where each part goes. For the coach card those are the three sections of the insights card.
> The performance summary is the one-line picture of the athlete's week. Key insights are the trends that back it up, like average sleep or resting heart rate over the 7 days. Needs attention is what the coach might want to check, like several short nights in a row, and it's allowed to be empty when the week looks fine.
> The athlete side is similar, but it tells the athlete what to do next. The coach side describes and flags, and the coach decides."

## Questions you might get

- **"Why not just let Claude write a paragraph?"** Fixed fields let the card lay out each section, let the save module check the answer is complete, and let Kam test the parser.
- **"What goes in needsAttention vs keyInsights?"** Insights describe the week; needsAttention is only things the coach should act on or look into. A fine week can have insights and an empty needsAttention.
- **"How many insights will it give?"** Not set yet. Henry's first prompt picks a starting number, and Haley tunes it after Chris.
