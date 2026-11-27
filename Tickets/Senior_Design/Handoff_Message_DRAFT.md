# Handoff message to the senior design team (DRAFT, not sent)

*Drafted 2026-10-21. Finalize in [[T-009_Save_Daily_Stats_To_Firestore]] P7, once real days are being saved. Before sending: fill in the bracketed parts, post T-011 (and T-012 if Dr. Jiang has answered) to GitHub Issues, and paste the links.*

---

Hi team,

Here's the dev work for the Coaching Dashboard, starting now. Both tickets read the athletes' real health data from Firebase, which the Smart Clothing App now saves every day.

**The data you'll read** (diagrams and every field: `Backend/Firestore_Health_Schema.md`)
- `Users/{uid}/DailyStats/{YYYY-MM-DD}`: one document per finished day. It holds steps, sleep with its stage timeline, heart rate (resting HR, zone minutes, and a 5-minute HR line of 288 values), and each workout with its own duration, calories, distance, pace, steps and average HR.
- `Users/{uid}/AIFeedback/{YYYY-MM-DD}`: the Claude feedback the athlete generated in the app for that day (headline, key signals, focus), plus the model and token counts.
- Real data only, no fake or seed data. Days have been saving since [date P3 shipped], and new ones arrive daily. Missing values are `null`, never `0`.

**1. T-011: Athlete Health page** ([GitHub link]), 1-2 people, about a week
- Replaces the placeholder `/athlete` page and the dead Heart/Sleep links with one Health page.
- Pick a day to see sleep, heart, steps, workouts and that day's saved AI feedback, plus a month calendar of workout days.
- Two API routes that check the Firebase ID token and only ever return the caller's own data.
- You can start immediately: build the routes and page against the field tables, and test with fakes (`node --test`, Vitest).

**2. T-012: Team Insights AI feedback PoC** ([GitHub link, or "waiting on Dr. Jiang"]), the AI group
- Claude reads the coach's roster for the last 7 days (athletes labelled A/B/C, no names sent) and gives one team assessment on Team Insights.
- **`TeamFeedback` is yours to design.** The ticket has a suggested shape; settle it and its Firestore rule in P2.
- The team needs its own Anthropic key with a spend limit (P0).

**Ground rules** (same as the app repo)
- Feature branch per ticket, PR to `main`.
- `npm run lint`, `npm run build` and `npm run test:run` pass before merging.
- No secrets in the repo or the browser bundle.

Questions go [in the GitHub issue / group chat]. I can't make the meetings during my work hours, so please put questions in writing and I'll answer there.

— Matthew

---

## Notes for the lead (not part of the message)

- **Send only after** T-009 P3 is live and at least a few real days are in the console, so "data is there" is true.
- T-012's open questions (approval, budget, consent) still need Dr. Jiang. If she hasn't answered, send T-011 only and say T-012 follows.
- Keep it factual. The team's frustration is about having no dev work, and this message fixes that.
