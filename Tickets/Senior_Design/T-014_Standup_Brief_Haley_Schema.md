# T-014 Standup Brief: Haley, the CoachInsights schema

Haley designs and codes where the coach's AI insight is saved, so the dashboard never pays Claude twice for the same week, and leaves Henry clear notes for using it.

---

## The big picture

When a coach opens the AI card on Athlete Info (Henry's T-017), Claude writes a summary of the athlete's last 7 days. Every Claude call costs money. If the coach comes back an hour later, the same summary should load from Firestore instead of paying for a new call.

Haley owns **the shape of that saved summary**: which document it lives in, which fields it has, and the server code that saves and reads it.

```
Users/{athleteUid}/CoachInsights/{windowEnd}
```

`windowEnd` is the last day of the 7-day window (yesterday), for example `2026-10-25`.

| Phase | What | Output |
|-------|------|--------|
| P0 | Read the inputs | A list: which fields each card section needs |
| P1 | Design the schema | `docs/coach-insights-schema.md` |
| P2 | Code it | `server/integrations/firebase/coachInsights.js` |
| P3 | Hand off to Henry | "For Henry" notes + a weekly report |

---

## P0: Read the inputs (no code)

**Goal:** understand what goes into the insight before designing it.

- What the athlete app saves each day (`DailyStats`): the data Claude reads.
- The athlete's own feedback (`AIFeedback`): **the closest example** to copy, since it's the athlete-side version of the same idea.
- The three card sections: performance summary, key insights, needs attention.
- How coach access works: the athlete's `coachList`.
- Carlos's `users.js`, the code pattern to copy in P2.

**Why:** the schema has to fit both what goes in (7 days of data) and what comes out (the card). Reading first avoids redesigning later.

**Done when:** Haley's field list is in the P1 PR description.

---

## P1: Design the schema (a doc, no code)

**Goal:** one design doc that Henry and Matthew can both read and agree on.

It contains:
- **The path:** where the document lives, and why.
- **A field table:** name, type, whether it can be `null`, and what it means.
- **The Claude reply fields:** the three card sections.
- **Cost fields:** which model answered, and input/output tokens. Copied from `AIFeedback`.
- **What was checked:** which days went in, and the data-quality result. This is how Henry knows whether the saved insight is still valid.
- **A diagram** of one document and how it's written and read.
- **Two example documents:** one normal, and one **blocked** (only 2 of 7 days recorded). Haley decides whether a blocked result is saved at all, and says why.

**Why:**
- Writing the shape down first means Henry and Haley can work at the same time without guessing.
- The "which days went in" fields are what make the cache work: if the days haven't changed, there's no new Claude call.

**Done when:** Matthew approves the schema PR.

---

## P2: Code the schema

**Goal:** a small server module that turns the design into code.

`createFirebaseCoachInsights({ db, FieldValue })` returns three functions:

| Function | What it does |
|----------|--------------|
| `toCoachInsightDoc(input)` | Builds the document exactly as the P1 doc says. Missing values become `null`, never 0. Throws a clear error if something required is missing |
| `saveCoachInsight(athleteUid, windowEnd, input)` | Builds the doc and writes it, replacing any old one for that week |
| `getCoachInsight(athleteUid, windowEnd)` | Returns the saved doc, or `null` if there isn't one |

Haley registers it as `coachInsights` in `server/dependencies.js`. It stays on **Firebase in both modes** of the Firebase/Postgres toggle, since it's dashboard data, not health data.

**Why:**
- One place builds and checks the document, so a bad shape never reaches Firestore.
- It follows Carlos's pattern, so it fits the rest of the server.
- The athlete app's `toDailyStatsDoc` does the same job for `DailyStats`.

**Done when:** the PR matches the P1 doc and `npm run lint` passes.

---

## P3: Hand off to Henry + weekly report

**Goal:** Henry can use the module without asking.

- **"Claude reply format":** the exact JSON Henry's prompt must return, so `toCoachInsightDoc` takes it as-is.
- **"For Henry":** how to call `getCoachInsight` / `saveCoachInsight` from Henry's route, and what `toCoachInsightDoc` throws on.
- **A weekly report to Matthew:** what Haley decided and why, what changed from the ticket, what's still open, and what's next.

**Done when:** Henry and Matthew have the doc and the report.

---

## How it connects to the other tickets

```
Haley (T-014)  ->  the saved-insight schema + module
Henry (T-017)  ->  P4 reads and writes it; Henry's prompt returns Haley's reply format
Kam (T-015)    ->  later writes tests for the module
```

## What Haley does NOT do

- Tests or throwaway scripts: Kam, later
- Firestore security rules: Matthew
- Login and coach-access checks: Devon
- The Claude prompt, the route and the card UI: Henry
- Writing anything to the real Firebase project: no test docs, no seed data

## Open questions Haley answers in P1

1. If an athlete has two coaches, do they share one insight per week? (The starting design says yes, because it's about the athlete.)
2. Is a blocked result saved, so the reasons load instantly, or not saved at all?
3. Should it keep a `regeneratedCount` like `AIFeedback`, for a future cost cap?

## Blockers today

- **None.** Base branch: `dashboard-dev-data-switch` (Carlos's PR #52), or `main` once it merges.

---

## Related Notes

- [[T-014_Coach_AI_Insights_Schema]]
- [[T-017_Standup_Brief_Henry_Athlete_Info]]
- [[T-015_Standup_Brief_Kam_CI]]
