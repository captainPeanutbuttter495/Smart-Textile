---
id: T-001-P8
title: "Phase 8: AI feedback through generate-from-day"
parent: T-001
area: Data / AI
status: Done (built and lead checks 2026-11-16)
assignee: Matthew Garcia
branch: feature/health-connect
pr: —
created: 2026-11-07
updated: 2026-11-16
---
9
# T-001-P8: Phase 8 - AI feedback

Phase 8 of [[T-001_Android_Health_Connect]].

## Summary

`POST /api/insights/generate` fetches the day from Fitbit, so feedback has been broken since 2026-10-30. Add `POST /api/insights/generate-from-day`, where the phone sends the day it already built. iOS (T-010) needs the same endpoint, so it's built once, here.

## Scope

**Service (`insights-service/`), specified in T-010 P1:**

1. `src/lib/validateDay.js`: `validateDay(raw)` keeps only known fields, clamps numbers, caps array lengths, and throws `INVALID_DAY` otherwise. The day now comes from the client, so it can't be trusted or be a way to inject prompts.
2. `src/routes/insights.js`: `POST /generate-from-day` with `requireFirebaseUser`. Body `{ date, profile, day }`, with the same responses as `/generate`. Share the Claude half with `/generate` through a small helper.
3. Tests: `__test__/validateDay.test.js` and supertest cases for the route.

**App:**

4. `src/services/insightsApi.js`: `generateInsightFromDay(date, profile, day)`.
5. `startGenerateFeedback` in `insightActions.js` sends the day and saves with `dataSource: "health_connect"`. The Fitbit reauth handling comes off this path.
6. Tests for both.

## Changes from the 2026-11-16 plan review

The scope above was written before any code. Reviewed with the lead on 2026-11-16, after P3-P7:

1. **The usage log gets a `source` column** (`fitbit`, `health_connect`, later `healthkit`), as T-010 P1 specified. The body carries `source`, and an unknown value is `400 INVALID_SOURCE`. An existing CSV keeps its old rows; only its header line is updated.
2. **The coach prompt no longer says "Pixel Watch".** It says "a smartwatch", because the co-lead wears a Galaxy Watch. Missing zones are written as "no data", not as zero minutes (Health Connect zones are `null` with no date of birth).
3. **The phone trims the day before sending.** `hr5min`, `sleep.levels`, `vo2Max` and `logId` are dropped, so the body is about 1 KB and the JSON body limit stays as it is.
4. **The phone answers no-data itself** when the day has no sleep and no workouts, with no network call. The service keeps its own check.
5. **Android only.** `startGenerateFeedback` branches on `Platform.OS === "android"`. The Fitbit path and its reauth handling stay for other platforms until P9, the same pattern as P5-P7.
6. **The card comes back on Android.** The hide added to DailySummary in P5 is removed, and `INVALID_DAY` gets its own error text on the card.

Known and unchanged:

- The phone's feedback cache is keyed by date only. A date that got feedback in the Fitbit days shows that card until Regenerate.
- Today's unfinished day can get feedback, and it stays cached until Regenerate.

### What `validateDay` does

The day now comes from the client, so the service rebuilds it with only the fields the prompt uses:

| Input | Rule |
|-------|------|
| `day` isn't an object, `day.date` differs from the body's `date`, `workouts` isn't an array | `400 INVALID_DAY` |
| Numbers (minutes, heart rate, steps, distance, pace) | Kept inside a sane range, otherwise `null` |
| `bedTime`, `wakeTime`, `startTime` | Must look like `YYYY-MM-DDTHH:MM`, otherwise `null` |
| Workout `type` | Run, Weights, Walk or Workout. Anything else becomes Workout |
| `workouts` | At most 20, and one without a duration is dropped |
| Any other key | Dropped |

No free text from the phone reaches the prompt.

## Checklist

- [x] `validateDay.js` + tests
- [x] `/generate-from-day` + tests
- [x] `source` column in the usage log + tests
- [x] Coach prompt wording and missing zones + tests
- [x] App calls it; `dataSource` is `health_connect`
- [x] Feedback card shown on Android (screen tests; not yet seen on the phone)
- [x] `npm test` green in `insights-service/` (272 tests, 2026-11-16)
- [x] `npm test` green in `SmartClothingApp/` (35 suites, 576 tests, 2026-11-16)
- [x] Lead checks done (2026-11-16)
- [x] Write-up

## Lead checks

Run the service with `npm start`, not `npm run dev`. A restart under `npm run dev` can kill a generate call partway through.

- Get feedback on yesterday works, and the text matches that day.
- `AIFeedback/{date}` has the model, token counts and `dataSource: "health_connect"`.
- Regenerate increases `regeneratedCount` by 1.
- Reopening the day uses the cache, with no new paid call.
- A day with no data shows the no-data message, with no paid call.
- The new row in `insights-service/usage-log.csv` ends with `health_connect`.
- With the service stopped, the card shows the "can't reach" text and Try again.

## Diagrams

### Dynamic - Get feedback

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    actor A as Athlete
    participant App as Smart Clothing App
    participant S as insights-service
    participant C as Claude API
    participant FS as Firestore AIFeedback

    rect rgb(40, 85, 140)
        A->>App: taps Get feedback
        App->>S: POST generate-from-day with date, profile, day
        S->>S: verify token, validateDay
    end
    rect rgb(46, 110, 70)
        S->>C: coach prompt with the day
        C-->>S: headline, keySignals, focus
        S-->>App: insight and usage
        App->>FS: saveAIFeedback, dataSource health_connect
    end
```

### Legend

- **Blue block** = the phone sends the day and the service checks it
- **Green block** = the Claude call and the save

## Write-up

Built 2026-11-16. Tests: `insights-service` 272, `SmartClothingApp` 35 suites and 576 tests.

**Phone check over adb, 2026-11-16 (Galaxy A17, service on `npm start` behind the tunnel):**

| Check | Result |
|-------|--------|
| Card is shown on Android | Yes, with the consent dialog on the first tap |
| Get feedback on Sun Nov 15 | Feedback returned, and its numbers match the day (118 min awake, 6h 41m asleep) |
| Usage log | The header gained `source` and old rows were kept; the new row ends with `health_connect` |
| Regenerate | New text, one more `health_connect` row |
| Reopen the day | The cached card is shown, no new row |
| Service stopped, tunnel up | First showed "Something went wrong (Request failed with status code 502)"; fixed, now "Can't reach the insights service. Is it running?" with Try again |
| Try again with the service back | Feedback returned for Sat Nov 14 |

**Found on the phone and fixed:** with the service down the tunnel answers 502 with no error code, so the card showed the raw axios message. `getErrorCode` now reads a 502, 503 or 504 with no error code as "Network Error". A 502 that carries a code, such as `COACH_API_ERROR`, is unchanged.

**Not checked by Claude:**

- The `AIFeedback/{date}` fields and `regeneratedCount`. There are no Firestore credentials on the laptop, so this is a console check for the lead. The app logged no save error.
- A no-data day on the phone. Every day back to Oct 23 has sleep. The screen and action tests cover it.

## Related Notes

- [[T-001_Android_Health_Connect]]
- [[T-001-P7_Rings_And_Workouts]]
- [[T-001-P9_Retire_Fitbit]]
- [[T-010_iOS_Apple_Watch_AI_Feedback_PoC]]
- [[T-003_AI_Feedback_PoC]]
