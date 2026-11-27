---
id: T-014
title: "Coaching Dashboard: design and code the CoachInsights schema (the cache for the coach AI Insights card)"
area: Coaching Dashboard / Data
priority: High
status: In Progress
assignee: Haley (Database Admin), with Matthew
github_issue: —
created: 2026-10-21
updated: 2026-11-23
---

# T-014: Coaching Dashboard: design and code the CoachInsights schema

## User story

> A coach opens an athlete's Athlete Info page and sees an **AI-Powered Insights** card: a performance summary, key insights, and what needs attention. The card is built from the athlete's last 7 days. When the coach comes back an hour later, the same insight loads instantly from Firestore instead of paying for a new Claude call.

## Summary

You own the **shape of the saved insight**. That covers which document it lives in, which fields it has, what each field means, and the server code that builds, saves and reads it. Henry (T-017) builds the page, the Claude call and the card on top of your code.

**In scope:** a schema design doc, and one server module that uses `firebase-admin`.

**Not in scope:** tests, Firestore security rules, the Claude prompt and call, the card UI, and deployment (see Out of scope).

## Why

- **Cost:** every Claude call costs money, and the team pays for its own Anthropic key. Saving the answer means a coach who reopens the page pays nothing.

- **One agreed shape:** Henry's route writes this document and his card reads it. If the shape is written down first, you can both work without guessing.

- **The athlete side already works this way.** The athlete app saves each day's Claude feedback to `Users/{uid}/AIFeedback/{date}`. Your collection is the coach-side version: one insight about an athlete's **week**, for coaches.

## Depends on

**Nothing.** You can start today:
- The athlete data you design around already exists: `DailyStats` and `AIFeedback` are being saved from the athlete app.

- Your code runs on the dashboard **server** with `firebase-admin`. Firestore security rules and the API's login check (Devon's work) don't apply to it.

## How we work

- **Base branch: `main`.** Carlos's PR #52 merged `dashboard-dev-data-switch` into `main` on 2026-11-16, so that branch is old now. Pull `main` and branch from it.

- **When you open a PR, check the `base:` dropdown says `main`.** The P1 PR (#54) was opened against `dashboard-dev-data-switch`, so it merged there and not into `main`. PR #62 moved the schema doc to `main`.

- One branch and one PR per phase, for example `feature/coach-insights-p1-schema` and `feature/coach-insights-p2-module`.

- Matthew reviews each PR. The review is the check for this ticket. **Don't write test files or throwaway scripts**; Kam adds tests in a later ticket.

- **Never write to the real Firebase project from this ticket.** No test documents, no seed data.

## How it fits

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart LR
    coach["<b>Coach</b><br/>Athlete Info page"]

    subgraph api["Coaching Dashboard API - firebase-admin"]
        route["<b>Henry's route</b><br/>T-017: data check, Claude call"]
        store["<b>coachInsights.js</b><br/>YOU: toCoachInsightDoc,<br/>saveCoachInsight, getCoachInsight"]
    end

    subgraph fs["Firestore - Users/athleteUid"]
        daily["<b>DailyStats/date</b><br/>one finished day, from the app"]
        ci["<b>CoachInsights/windowEnd</b><br/>YOU design this"]
    end

    claude["<b>Claude API</b>"]

    coach -->|"opens the card"| route
    route -->|"reads 7 days"| daily
    route -->|"get cached insight"| store
    route -.->|"only on a cache miss"| claude
    route -->|"save new insight"| store
    store -->|"reads and writes"| ci

    style coach fill:#08427B,color:#fff,stroke:#073B6F
    style route fill:#438DD5,color:#fff,stroke:#3579B8
    style store fill:#1168BD,color:#fff,stroke:#0E5CA4
    style daily fill:#85BBF0,color:#000,stroke:#5D9FD6
    style ci fill:#1168BD,color:#fff,stroke:#0E5CA4
    style claude fill:#999,color:#fff,stroke:#888
    style api fill:#E8E8E8,color:#333,stroke:#BBB
    style fs fill:#E8E8E8,color:#333,stroke:#BBB
```

### Legend

- **Dark blue** = the coach
- **Darker blue** = your parts: the module and the collection
- **Blue** = Henry's route (T-017)
- **Light blue** = existing athlete data
- **Gray** = external (Claude)
- **Light gray boxes** = boundaries
- **Solid arrow** = always happens; **dashed arrow** = only when there's no saved insight

---

## Phases

### Phase 0: Read the inputs (no code)

- [ ] Read **the athlete data** below ("Reference: what the athlete app saves"). This is what Henry's route sends to Claude.
- [ ] Read **the card** below ("Reference: the coach card"): its three sections and the data-quality cases.
- [ ] Read **how coach access works** ("Reference: coach access").
- [ ] Read Carlos's `server/integrations/firebase/users.js` on `main`. It's the code pattern you'll copy in P2: a `create...` function that receives `{ db, FieldValue }` and returns an object of functions.
- [ ] Also skim `server/dependencies.js`, which is where those modules get registered.
- [ ] Write a list: for each card section, which fields the saved insight needs.
- **Done when:** the list is in the description of your P1 PR.

### Phase 1: Design the schema (a doc, no code) ✅ Done

> **Done 2026-11-23.** PR #54 was approved and merged, with the 4 review fixes from [[T-014_P1_Review_Schema]] made in commit `a22272c`. The doc is at **`docs/backend/coach-insights-schema.md`**, not `docs/` as planned below. See "What P1 decided" under Phase 1 for what changed from this ticket's starting points.

- [x] Create `docs/coach-insights-schema.md` (saved as `docs/backend/coach-insights-schema.md`). It must contain:

  - **The path.** The starting point is `Users/{athleteUid}/CoachInsights/{windowEnd}`, where `windowEnd` is the last day of the 7-day window (`YYYY-MM-DD`). Change it if you find a better one, and write down why.

  - **A field table:** name, type, whether it can be `null`, and what it means.

  - **The Claude reply fields** (the three card sections) and the **cost fields** (which model answered, input and output tokens). `AIFeedback` is the example to follow.

  - **What was checked:** which days went in, and the data-quality result. That lets Henry tell whether the cache is still valid (edge case 9).

  - **A flowchart** of one document, like the "One `AIFeedback` document" diagram in the reference.

  - **2 example documents** in JSON: one normal insight, and one blocked because only 2 of 7 days were recorded. Decide whether a blocked result is saved at all, and say why.

- **Done when:** Matthew approves the schema PR. ✅

#### What P1 decided (the rules P2 has to follow)

Everything below is in her doc. The section numbers refer to `docs/backend/coach-insights-schema.md`.

| Topic | Decision | Section |
|-------|----------|---------|
| Path | Kept `Users/{athleteUid}/CoachInsights/{windowEnd}`. One insight per athlete per window, shared by all of the athlete's coaches | 1 |
| Fields | `schemaVersion`, `windowStart`, `windowEnd`, `createdAt`, `performanceSummary`, `keyInsights`, `needsAttention`, `status`, `daysUsed`, `level`, `usableDays`, `totalDays`, `reasons`, `warnings`, `model`, `inputTokens`, `outputTokens` | 2 |
| `status` | Only `"generated"` or `"blocked"`. There is no `"failed"` | 2, 3 |
| `level` | `"ok"`, `"warn"` or `"block"`, the same names as Henry's `checkCoachData` | 2 |
| Card text when generated | `performanceSummary` is a string, and `keyInsights` / `needsAttention` are string arrays. An empty `needsAttention` (`[]`) means "no concerns" | 2 |
| Card text when blocked | All three are `null`, and so are `model`, `inputTokens` and `outputTokens` | 2, 3 |
| `daysUsed` | `[{ date, syncedAt }]`, one entry per DailyStats doc that exists in the window. `syncedAt` is **ISO text or `null`**, never a Firestore timestamp | 2 |
| Blocked results | **Saved**, so the reasons load without a new check | 3 |
| Claude fails | Nothing is saved, the old insight stays, and the coach sees an error | 3 |
| Claude reply format | The exact JSON the prompt returns | 6 (pulled forward from P3) |
| For Henry | How the route calls the module, and the step-by-step flow | 7 (pulled forward from P3) |
| Cache check | Reuse only if `daysUsed` matches today's days and `syncedAt` values. A `null` `syncedAt` always means "outdated" | 8 |
| Regenerate | v1 has no `regeneratedCount` and no coach Regenerate button | 8 |

### Phase 2: Code the schema

- [x] **Before you start:** the schema doc is on `main` (PR #62, merged 2026-11-23). Then pull `main` and create `feature/coach-insights-p2-module`. Keep `docs/backend/coach-insights-schema.md` open while you code; it's your spec.

- [ ] Add `server/integrations/firebase/coachInsights.js`. It exports `createFirebaseCoachInsights({ db, FieldValue })`, which returns:

  - **`toCoachInsightDoc(input)`** builds the document from the route's values, checks the shape, and throws a clear error if a required field is missing or the wrong type. It follows the P1 doc exactly.
    - Missing values become `null`, never `0`.
    - It sets `schemaVersion` and a `createdAt` of `FieldValue.serverTimestamp()`.
    - The athlete app's `toDailyStatsDoc` does the same job for `DailyStats` (see "Reference: a doc-builder example").
    - What it should throw on, all taken from the "What P1 decided" table:
      - `status` isn't `"generated"` or `"blocked"`, or `level` isn't `"ok"`, `"warn"` or `"block"`.
      - `windowStart` or `windowEnd` isn't a `YYYY-MM-DD` string.
      - `status: "generated"` with a missing card section: `performanceSummary` not a string, or `keyInsights` / `needsAttention` not arrays of strings.
      - `status: "blocked"` with `level` not `"block"`. A blocked doc saves `null` for the three card fields and the three cost fields, whatever was passed in.
      - A `daysUsed` entry without a `date`, or with a `syncedAt` that isn't text or `null`. Keep `syncedAt` exactly as given; don't turn it into a timestamp.
      - `usableDays` or `totalDays` not a number, or `reasons` / `warnings` not arrays (use `[]` when there are none).

  - **`saveCoachInsight(athleteUid, windowEnd, input)`** builds the doc with `toCoachInsightDoc` and writes it, overwriting any old one for the same window.

  - **`getCoachInsight(athleteUid, windowEnd)`** returns the saved doc, or `null` if there isn't one.

- [ ] Register it in `server/dependencies.js` as `coachInsights: createFirebaseCoachInsights(firebase)`.
  - It must be **Firebase in both modes** of the dashboard's Firebase/Postgres toggle. The toggle only switches where health data comes from. Saved insights are dashboard data, like profiles and invites, which always stay on Firebase.
  - On `main`, `createDependencies` has an `application` object holding `users` and `invitations`, under the comment "Identity, profiles, roles, rosters and invitations have one owner in both modes". **Add `coachInsights` to that object**, and add the `require` at the top next to the others. Don't put it next to `metrics`, which is the part that switches per data source.
  - The `firebase` object passed in already has `db` and `FieldValue` (see `server/integrations/firebase/admin.js`), so your factory gets what it needs.

- [ ] Check every field against `docs/backend/coach-insights-schema.md` before you open the PR. If the code made you change a rule, update the doc in the same PR.

- [ ] Open the PR with **`base: main`**.

- **Done when:** the PR is open against `main`, its code matches the schema doc, and your new or changed files add no lint errors. The whole repo has existing lint problems, so `npm run lint` won't be clean; run `npx eslint server/integrations/firebase/coachInsights.js server/dependencies.js` instead.

A starting point:

```js
// server/integrations/firebase/coachInsights.js
const SCHEMA_VERSION = 1;

function createFirebaseCoachInsights({ db, FieldValue }) {
  const insightRef = (athleteUid, windowEnd) =>
    db.collection("Users").doc(athleteUid).collection("CoachInsights").doc(windowEnd);

  function toCoachInsightDoc(input) {
    // Build every field from your P1 doc here, and throw on a bad shape.
    return { schemaVersion: SCHEMA_VERSION, createdAt: FieldValue.serverTimestamp() };
  }

  return {
    toCoachInsightDoc,
    async saveCoachInsight(athleteUid, windowEnd, input) {
      await insightRef(athleteUid, windowEnd).set(toCoachInsightDoc(input));
    },
    async getCoachInsight(athleteUid, windowEnd) {
      const snapshot = await insightRef(athleteUid, windowEnd).get();
      return snapshot.exists ? snapshot.data() : null;
    },
  };
}

module.exports = { createFirebaseCoachInsights };
```

### Phase 3: Hand off + weekly report

- [x] Add a **"Claude reply format"** section to the schema doc. Done early, in P1 (section 6).

- [x] Add a **"For Henry"** section. Done early, in P1 (section 7).

- [ ] Once P2 merges, update section 7 if the module ended up different from what it says, and add the list of what `toCoachInsightDoc` throws on (from your code).

- [ ] Tell Henry and Kam that P2 is on `main`. Henry's AI card (T-017 P4) uses it, and Kam writes its tests.

- [ ] Send Matthew a **weekly report** (in the GitHub issue or a message):
  - What you decided, and why.
  - What you changed from this ticket's starting points.
  - What's still open.
  - What you'd do next.

- **Done when:** Henry and Matthew have the doc and the report.

---

## Decisions already made

You can change any of these if you write down why in the P1 doc.

- **Window:** the 7 days ending **yesterday**. Today is never saved by the athlete app, so it's never in the window.

- **Coach-only:** the athlete never sees this insight; the athlete app has its own feedback.

- **Server-only writes:** only the dashboard API writes it, with `firebase-admin`. No browser or app code touches it.

- **`null`, never `0`,** for anything missing.

- **No real data** written to Firebase from this ticket.

## Reference: what the athlete app saves

`Users/{uid}/DailyStats/{YYYY-MM-DD}` holds one finished day per document.

| Field | Type | Content |
|-------|------|---------|
| `date` | string | The athlete's local date, same as the id |
| `schemaVersion` | number | `1` |
| `source` | string | `"fitbit"`, `"healthkit"` or `"health_connect"` |
| `device` | string or null | Watch model, if known |
| `timezone` | string | IANA zone of the phone when saved |
| `syncedAt` | timestamp | When it was saved. Henry's `dailyStats` reader hands it to the route as ISO text, which is what goes into `daysUsed` |
| `steps` | number or null | Day total |
| `vo2Max` | map or null | `{ low, high }` in ml/kg/min (a range, or one value where `low` = `high`) |
| `sleep` | map or null | `totalMinutes`, `efficiency`, `deep`, `light`, `rem`, `wake`, `bedTime`, `wakeTime`, `stages` |
| `heart` | map | `restingHeartRate`, `previousRestingHeartRate`, `zones { fatBurn, cardio, peak }`, `hr5min` (288 average-bpm values, one per 5 minutes from midnight, or `null`) |
| `workouts` | array | `[ { id, type, startTime, durationMin, avgHeartRate, calories, steps, distanceKm, paceMinPerKm, hasGps, zones } ]` |

`Users/{uid}/AIFeedback/{YYYY-MM-DD}` is the athlete's own feedback for one day, and **the closest example to your collection**.

| Field | Type | Content |
|-------|------|---------|
| `date` | string | Same as the id |
| `schemaVersion` | number | `1` |
| `headline` | string | The decision for the next session |
| `keySignals` | string[] | Up to 2 pieces of evidence, each with a number |
| `focus` | string[] | Up to 2 constraints for the next session |
| `model` | string | The model that actually answered |
| `inputTokens`, `outputTokens` | number | For cost: tokens × the model's price |
| `dataSource` | string | `source` of the day the feedback used |
| `regeneratedCount` | number | How many times Regenerate was tapped |
| `createdAt` | timestamp | `serverTimestamp()` |

Rules for both collections:
- Missing values are `null`, never `0`.
- Times are local ISO strings without an offset.
- No raw vendor payloads, no GPS routes.

## Reference: the coach card

The card has three parts:

1. **Performance summary:** how the athlete's week went.
2. **Key insights:** what the data shows, with numbers.
3. **Needs attention:** what the coach should look at or act on.

Before calling Claude, Henry's route checks whether the data is good enough. Cases from T-017 that affect what you store:

| Case | What happens | What it means for you |
|------|--------------|------------------------|
| No `DailyStats` in the window | Blocked, no Claude call | Do you save a "blocked" doc, or nothing? |
| Too few usable days (for example 2 of 7) | Blocked, no Claude call | The reasons shown to the coach, for example "Only 2 of the last 7 days were recorded" |
| Some days have no overnight sleep data | Warn: call Claude, but say what's missing | A place for warnings |
| Nothing changed since the last insight | Serve the saved one, no new call | Record which days and `syncedAt` values went in, so "changed" can be checked |
| VO2 max missing on most days | Allowed; VO2 max left out | Fields can be `null` |
| Mixed sources (`fitbit`, then `health_connect`) | Allowed | Maybe record the sources used |

The thresholds (minimum days, stale cutoff) are still open in T-017. Design fields that hold the result, not the thresholds themselves.

## Reference: coach access

- An athlete accepts a coach in the app, which adds the coach to the athlete's `Users/{athleteUid}.coachList`.

- The app also adds the athlete to the coach's `Users/{coachUid}.authorizedAthletes`. But when an athlete later **removes** a coach, only `coachList` changes.

- So **`coachList` is the one to trust.** Henry's route and Devon's access check handle this; your module doesn't check access. It's here so your doc doesn't describe access the wrong way.

- Matthew's Firestore rules change adds a rule for `CoachInsights`: no app or browser writes, and coach reads only. You have no rules work.

## Reference: a doc-builder example

In the athlete app (`SmartClothingApp/src/services/healthStore.js`), `toDailyStatsDoc(day, { source, device, timezone })` takes the day's values and returns exactly the fields of the schema, with missing values as `null` and `schemaVersion` set. `saveDailyStats` calls it, adds a `syncedAt` server timestamp, and writes with `setDoc`, overwriting by date. Your `toCoachInsightDoc` and `saveCoachInsight` are the server (`firebase-admin`) version of the same idea.

---

## Progress checklist

| Phase | Status | Owner | Branch / PR |
|-------|--------|-------|-------------|
| P0 Read the inputs | Not confirmed (her field list was due in the P1 PR description; ask her) | Haley | — |
| P1 Design the schema | **Done**: merged 2026-11-23 (PR #54 into `dashboard-dev-data-switch`, then PR #62 to `main`) | Haley | `feature/coach-insights-p1-schema` |
| P2 Code the schema | **Next**: ready to start | Haley | `feature/coach-insights-p2-module` |
| P3 Hand off + weekly report | Partly done (sections 6 and 7 written in P1) | Haley | — |

## Acceptance criteria

- [x] `docs/backend/coach-insights-schema.md` has the path, a field table with types and null rules, a document flowchart, and 2 example documents (one normal, one blocked).

- [x] The doc has the Claude reply format and a "For Henry" section.

- [x] The schema doc is on `main` (PR #62).

- [ ] `server/integrations/firebase/coachInsights.js` exports `createFirebaseCoachInsights({ db, FieldValue })` with `toCoachInsightDoc`, `saveCoachInsight` and `getCoachInsight`.

- [ ] `toCoachInsightDoc` produces exactly the fields in the doc, uses `null` (never `0`) for missing values, and throws a clear error on a bad shape.

- [ ] The module is registered as `coachInsights` in the `application` object in `server/dependencies.js`, on Firebase in both toggle modes.

- [ ] The new and changed files add no lint errors.

- [ ] The P2 PR targets `main`.

- [ ] Nothing was written to the real Firebase project.

- [ ] Matthew has the weekly report.

## Out of scope (later tickets or other people)

- **Tests:** Kam's later ticket. `server/tests/firestore.repositories.test.cjs` shows the fake-Firestore style those tests will use.
- **Verification scripts** or throwaway files.
- **Firestore security rules:** Matthew adds the `CoachInsights` rule.
- **The API's login and coach-access check:** Devon's work.
- **The Claude prompt, the Claude call, and the route:** Henry (T-017).
- **The card UI:** Henry (T-017).
- **The team-wide summary:** T-012.
- **Deployment:** the team deploys to its own servers at the end of the semester.

## Open questions

1. ~~If an athlete has two coaches, do they share one insight per window?~~ **Resolved in P1:** yes, it's stored under the athlete (section 1).
2. ~~Is a blocked result saved?~~ **Resolved in P1:** yes (section 3).
3. ~~Should the doc keep a `regeneratedCount`?~~ **Resolved in P1:** not in v1 (section 8).
4. Carlos (2026-10-26): Postgres becomes the production store for **health data**, and Firebase keeps accounts and profiles. **Mostly resolved:** `dependencies.js` on `main` keeps app data (users, invitations) on Firebase in both modes, and `CoachInsights` joins that group. `daysUsed` holds only dates and ISO `syncedAt` text, so it works if days come from Postgres later. Matthew still confirms with Carlos that `CoachInsights` stays in Firebase long term.
5. **New (Dr. Jiang, 2026-11-10):** Hannah and Haley will write the coach-card user stories for when AI feedback must **not** be generated (watch off overnight, charging, swimming, no sleep recorded, and so on). Those rules feed Henry's `checkCoachData` and land in the `level` / `reasons` / `warnings` fields this schema already has. A separate assignment will follow after the team meeting. Nothing changes in P2.

## Related Notes

- [[T-014_P1_Review_Schema]]
- [[T-014_Standup_Brief_Haley_Schema]]
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]
- [[Firestore_Health_Schema]]
- [[T-009_Save_Daily_Stats_To_Firestore]]
- [[T-009-P6_Security_Rules]]
- [[T-015_Dashboard_CI_Pipeline]]
- [[T-012_Team_Insights_AI_Feedback_PoC]]
