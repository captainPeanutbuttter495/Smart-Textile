# Reading Matthew's Health Metrics

How the senior design team reads the real health data Matthew's watch has saved to Firestore since 2026-10-24: which project and account to use, how to get access, how to query it, and what every field means.

---

## Overview

Matthew wears a Pixel Watch. Each finished day, the Smart Clothing App pulls that day from the Fitbit API and saves it as **one document** in Firestore. It also saves Claude's feedback for a day whenever he taps Get feedback in the app. This is the only real athlete data in the project, so use it to build and check the Athlete Info charts and the coach AI card (T-014, T-017).

| What | Value |
|------|-------|
| Firebase project | `coach-student-invite` (the shared project the Coaching Dashboard already uses) |
| Athlete uid | `bVbnuahzZKQ8jeqnit7ZUQnMY6W2` (Matthew) |
| Daily health data | `Users/bVbnuahzZKQ8jeqnit7ZUQnMY6W2/DailyStats/{YYYY-MM-DD}` |
| Claude feedback | `Users/bVbnuahzZKQ8jeqnit7ZUQnMY6W2/AIFeedback/{YYYY-MM-DD}` |
| First saved day | 2026-10-24 |
| Schema version | `1` |
| Source | `"fitbit"`, `device` is `null` |

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart LR
    watch["<b>Pixel Watch</b><br/>Matthew"]
    fitbit["<b>Fitbit cloud</b><br/>Fitbit Web API"]
    app["<b>Smart Clothing App</b><br/>saves each finished day"]

    subgraph fs["Firestore - coach-student-invite"]
        daily["<b>Users/uid/DailyStats/date</b><br/>one doc per finished day"]
        fb["<b>Users/uid/AIFeedback/date</b><br/>only days he asked Claude"]
    end

    dash["<b>Coaching Dashboard API</b><br/>YOU: firebase-admin, read only"]

    watch -->|"syncs via the Fitbit app"| fitbit
    fitbit -->|"day data"| app
    app -->|"writes"| daily
    app -->|"writes"| fb
    dash -->|"reads"| daily
    dash -->|"reads"| fb

    style watch fill:#08427B,color:#fff,stroke:#073B6F
    style fitbit fill:#999,color:#fff,stroke:#888
    style app fill:#1168BD,color:#fff,stroke:#0E5CA4
    style daily fill:#85BBF0,color:#000,stroke:#5D9FD6
    style fb fill:#85BBF0,color:#000,stroke:#5D9FD6
    style dash fill:#438DD5,color:#fff,stroke:#3579B8
    style fs fill:#E8E8E8,color:#333,stroke:#BBB
```

### Legend

- **Dark blue** = the athlete's watch
- **Darker blue** = the Smart Clothing App (the only writer)
- **Blue** = your code in the Coaching Dashboard
- **Light blue** = the two collections you read
- **Gray** = external (Fitbit)
- **Light gray box** = the Firestore project
- **Arrows** = data flow; you only read

---

## Getting access

You don't need a new account or your own Firebase project. If you made your own project, it would be empty, because the data lives in `coach-student-invite`.

1. **Ask Carlos for the dashboard's local secret files.** This is the same step as T-017 P0:
   - `server/firebase-service-account-prototype.json`: the Firebase Admin key for `coach-student-invite`
   - the server `.env` file(s)
2. Put them where Carlos says, in your clone of the Coaching Dashboard. They're gitignored. **Never commit them, and never paste them in Slack, Discord or chat.**
3. Branch from `dashboard-dev-data-switch`. Once PR #52 merges, branch from `dev` instead.
4. Start the dashboard in local regression mode: `npm run dev:api:data-switch` in one terminal and `npm run dev` in another.
5. Pick **Firebase** in the data toggle (bottom right). The Postgres side returns 503 for health data.

The dashboard server reads with `firebase-admin` (`server/integrations/firebase/admin.js`, `initializeFirebase()`). The service-account key is what grants access, so you don't sign in as Matthew and don't need his password.

---

## Reading the data

### Through the API (once T-017 P1 is merged)

```
GET /api/athletes/bVbnuahzZKQ8jeqnit7ZUQnMY6W2/daily-stats?from=2026-10-24&to=2026-10-30
GET /api/athletes/bVbnuahzZKQ8jeqnit7ZUQnMY6W2/ai-feedback/2026-10-26
```

### In a server provider (how T-017 P1 reads it)

Read a **bounded range of days** by document id, never the whole collection:

```js
const { FieldPath } = require("firebase-admin/firestore");

async function listRange(db, athleteUid, from, to) {
  const snapshot = await db
    .collection("Users").doc(athleteUid).collection("DailyStats")
    .where(FieldPath.documentId(), ">=", from)
    .where(FieldPath.documentId(), "<=", to)
    .get();
  return snapshot.docs.map((doc) => {
    const data = doc.data();
    return { ...data, syncedAt: data.syncedAt?.toDate().toISOString() ?? null };
  });
}
```

`db` is the one returned by `initializeFirebase()`. Use the same pattern for one `AIFeedback` day: `.collection("AIFeedback").doc(date).get()`, and treat `!snapshot.exists` as "no feedback for this day".

### Rules while you work

- **Read only.** Never write, update or delete anything under Matthew's `Users/...` document. The Firestore rules don't stop you yet, so this is on you.
- **It's real personal health data.** Don't commit it, don't copy it into fixtures or seed scripts, and don't post screenshots of it outside the team.
- Writing test documents (for example `CoachInsights` in T-017 P4) happens only where your ticket says so.

---

## What to expect in the data

- **Today is never there.** The app saves a day only once it's over.
- **There can be gaps.** The app saves missed days when it's opened, but only up to 3 finished days back. A day Matthew didn't wear the watch still gets a document, but its heart-rate and sleep fields are mostly `null`.
- **Missing means `null`, never `0`.** Show "Unavailable", not 0.
- **Times are local, without an offset**, for example `"2026-10-24T23:41:30.000"`, in the doc's `timezone`.
- **The schema may change.** On 2026-10-27, Dr. Jiang asked that it be aligned with the Boracle (Postgres) schema. Keep every read inside one provider (`listRange`), so a change touches only that file. `schemaVersion` will go up if the shape changes.

---

## DailyStats fields

`Users/{uid}/DailyStats/{YYYY-MM-DD}`: one finished day. Built by `toDailyStatsDoc` in the app.

| Field | Type | Content |
|-------|------|---------|
| `date` | string | Local date, same as the doc id |
| `schemaVersion` | number | `1` |
| `source` | string | `"fitbit"` |
| `device` | string or null | Watch model; `null` for now |
| `timezone` | string | IANA zone of the phone when saved, for example `America/Los_Angeles` |
| `syncedAt` | timestamp | When the app saved it |
| `steps` | number or null | Day total |
| `vo2Max` | map or null | `{ low, high }` in ml/kg/min; one value when `low` = `high` |
| `sleep` | map or null | See below |
| `heart` | map | See below |
| `workouts` | array | See below; `[]` when there were none |

**`heart`**
- `restingHeartRate`, `previousRestingHeartRate`: bpm or `null`
- `zones { fatBurn, cardio, peak }`: minutes in each zone
- `hr5min`: **288 values**, one per 5 minutes from local midnight.
  - Slot `i` starts `i × 5` minutes after midnight (slot 0 = 00:00, slot 100 = 08:20).
  - Each value is the watch's 5-minute **average** bpm, rounded.
  - A `null` slot means no reading (watch off). Leave a gap in the chart; don't draw 0.
  - The whole field is `null` when the fetch failed or there were no readings all day.

**`sleep`**
- `totalMinutes`, `efficiency`, `bedTime`, `wakeTime`
- `deep`, `light`, `rem`, `wake`: minutes in each stage
- `stages`: the timeline, `[ { start, seconds, level } ]`.
  - On a normal night, `level` is `"wake"`, `"light"`, `"deep"` or `"rem"`.
  - On a short or "classic" night, `level` is `"asleep"`, `"restless"` or `"awake"`, and `deep` / `light` / `rem` / `wake` are `null`.

**`workouts[]`**: `{ id, type, startTime, durationMin, avgHeartRate, calories, steps, distanceKm, paceMinPerKm, hasGps, zones }`. GPS routes are never stored.

---

## AIFeedback fields

`Users/{uid}/AIFeedback/{YYYY-MM-DD}`: Claude's feedback **to the athlete** for that day. It only exists for days Matthew tapped Get feedback, so most days have none.

| Field | Type | Content |
|-------|------|---------|
| `date` | string | Same as the doc id |
| `schemaVersion` | number | `1` |
| `headline` | string | The decision for the next session |
| `keySignals` | string[] | Up to 2 pieces of evidence, each with a number |
| `focus` | string[] | Up to 2 constraints for the next session |
| `model` | string | The Claude model that answered |
| `inputTokens`, `outputTokens` | number | For cost |
| `dataSource` | string | `source` of the day it used |
| `regeneratedCount` | number | How many times Regenerate was tapped |
| `createdAt` | timestamp | When it was saved |

---

## Key Files

| File | Repo | Purpose |
|------|------|---------|
| `SmartClothingApp/src/services/healthStore.js` | smart-clothing-app | Builds and writes both documents (`toDailyStatsDoc`, `saveDailyStats`, `saveAIFeedback`) |
| `SmartClothingApp/src/actions/deviceActions.js` | smart-clothing-app | Loads each day from Fitbit and saves finished days; the auto-save goes back up to 3 days |
| `server/integrations/firebase/admin.js` | coaching-dashboard | `initializeFirebase()`: the `firebase-admin` connection you read through |
| `server/integrations/firebase/users.js` | coaching-dashboard | The provider pattern to copy for a `dailyStats` provider |

## Tests

None for this note. Tests for the dashboard reads are Kam's (T-015).

## Related Notes

- [[Firestore_Health_Schema]]
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]
- [[T-014_Coach_AI_Insights_Schema]]
- [[T-016_Watch_Wear_Check_Before_Feedback]]
- [[T-009_Save_Daily_Stats_To_Firestore]]
