---
id: T-003-P4
title: "Phase 4: Claude feedback - app screen"
parent: T-003
area: UI / Data
status: Done
assignee: Matthew Garcia
branch: feature/insights-service
pr: — (not committed yet; the lead commits and pushes)
created: 2026-10-12
updated: 2026-10-12
---

# T-003-P4: Phase 4 - Claude feedback: app screen

Write-up of the completed Phase 4 of [[T-003_AI_Feedback_PoC]]. The first real-data Claude feedback was seen on the lead's phone on 2026-10-12, and every state was checked there.

## Summary

DailySummary now ends with an **AI Feedback** card. The first time it's used, the app asks for consent. After that, Get feedback sends the selected day's date and the athlete's signup profile to `POST /api/insights/generate`, and Claude's `{ headline, keySignals, focus }` appears as a card. The result is cached on the phone for each day, so reopening a day doesn't call Claude again. Regenerate asks for a fresh result.

## What was built

1. **`generateInsight(date, profile)`** in `src/services/insightsApi.js`. It posts to `/api/insights/generate`. The existing interceptors already add the Firebase ID token and the Fitbit token pair, and they save `refreshedTokens` even on a 502.
2. **`ageFromDob(dob)`** in `src/utils/age.js`. This is the Profile screen's age calculation, moved into a util. It also reads a Firestore Timestamp that came back from AsyncStorage as plain JSON (`{ seconds, nanoseconds }` without `toDate`), which the old inline code would have crashed on. Profile now uses it.
3. **Cache and consent helpers** in `src/utils/localStorage.js`:
   - `getCachedFeedback(date)` and `setCachedFeedback(date, insight)` use the key `aiFeedback:YYYY-MM-DD`.
   - `getAIConsent()` and `setAIConsent(value)` use the key `aiConsent`.
4. **`src/actions/insightActions.js`**:
   - `buildCoachProfile(userMetricsData)` returns `{ gender, age, height, weight, sports }`. Height is already stored in inches and weight in lbs (see `DataCollectModal` and Profile's `formatHeight`), so no conversion is needed. `"No Data"` values are passed through; the service's `sanitizeProfile` drops them.
   - `startGenerateFeedback(date, { force })`:
     - Returns the cached insight unless `force` is set.
     - On success it caches and returns `{ insight }`.
     - `NO_DATA` returns `{ reason: "NO_DATA" }` and caches nothing.
     - On an error it rejects with an `Error` whose message is the service code.
5. **`startHandleFitbitError(code)`** in `src/actions/deviceActions.js`. The "Fitbit needs a new login" handling (clear the tokens and days, then go to `not_connected`) was pulled out of `loadFitbitEntry` so the feedback request can reuse it. The day and week loaders behave the same as before.
6. **`src/components/FeedbackCard/`**: robot icon, headline, "Key signals" and "Focus" bullet lists, and a Regenerate button. The layout follows Momentum's `CoachCard`, but it's built with react-native-paper and StyleSheet, using the shared Fitbit card style.
7. **`src/components/ConsentModal/`**: a Paper modal. It says that the day's sleep, heart rate and workouts, plus gender, age, height, weight and sports, go to Claude (Anthropic); that name and email are not sent; and that the feedback is not medical advice. The buttons are **I agree** and **Not now**.
8. **`src/screens/DailySummary/AIFeedbackSection.jsx`** replaces the `ai-feedback-placeholder`:
   - States: idle (Get feedback), consent modal, loading, result, no data, and error (with Try again).
   - When the date changes, it resets and shows that day's cached result if there is one.
   - Responses for a date the user has already left are ignored.

## Files changed

All paths are under `SmartClothingApp/`.

| File | Change |
|------|--------|
| `src/services/insightsApi.js` | modified: `generateInsight` |
| `src/utils/age.js` | added: `ageFromDob` |
| `src/utils/localStorage.js` | modified: the feedback cache and consent helpers |
| `src/actions/insightActions.js` | added |
| `src/actions/deviceActions.js` | modified: `startHandleFitbitError` extracted and exported |
| `src/components/FeedbackCard/index.jsx` | added |
| `src/components/ConsentModal/index.jsx` | added |
| `src/screens/DailySummary/AIFeedbackSection.jsx` | added |
| `src/screens/DailySummary/index.jsx` | modified: the placeholder is replaced by `AIFeedbackSection` |
| `src/screens/Profile/index.jsx` | modified: uses `ageFromDob` |

## Endpoints / interfaces

- Calls the existing `POST /api/insights/generate`. Body: `{ date, profile: { gender, age, height, weight, sports } }`.
- Thunks:
  - `startGenerateFeedback(date, { force })` resolves to `{ insight, cached? }` or `{ reason }`.
  - `startHandleFitbitError(code)` resolves to `true` when it disconnected the watch.
- No reducer changes: the card keeps its own UI state, and the cache lives in AsyncStorage.

## Diagrams

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    actor A as Athlete
    participant S as AIFeedbackSection
    participant L as AsyncStorage
    participant T as startGenerateFeedback
    participant I as insights-service
    participant C as Claude
    rect rgb(40, 85, 140)
    A->>S: open DailySummary for a date
    S->>L: getCachedFeedback(date)
    L-->>S: cached insight or null
    end
    rect rgb(46, 110, 70)
    A->>S: Get feedback
    S->>L: getAIConsent()
    S-->>A: consent modal, first time only
    A->>S: I agree
    S->>L: setAIConsent(true)
    S->>T: dispatch(date)
    T->>I: POST /api/insights/generate date, profile
    I->>C: messages.create
    C-->>I: headline, keySignals, focus
    I-->>T: insight, usage
    T->>L: setCachedFeedback(date, insight)
    T-->>S: insight
    S-->>A: FeedbackCard
    end
    rect rgb(140, 50, 50)
    I-->>T: NO_DATA or COACH_API_ERROR
    T-->>S: reason or error code
    S-->>A: no-data or error text with Try again
    end
```

### Legend
- Blue block: opening a day reads only the phone cache, with no network call.
- Green block: first Get feedback, with consent, the Claude call and caching.
- Red block: no data or an error. Nothing is cached.

## Tests

| Test file | What it covers |
|-----------|----------------|
| `__test__/__unit-test__/__services-test__/insightsApi.unit.test.js` | `generateInsight`: post body and headers, the NO_DATA body, `refreshedTokens` saved on a 502 |
| `__test__/__unit-test__/__utils-test__/aiFeedbackStorage.unit.test.js` (new) | cache keys, reading it back, missing and failed reads; consent default, true, stored as a string |
| `__test__/__unit-test__/__utils-test__/age.unit.test.js` (new) | birthday before or after today, a live and a JSON Timestamp, a string, no usable date |
| `__test__/__unit-test__/__actions-test__/insightActions.unit.test.js` (new) | profile build, cache hit, force, NO_DATA, error code, Fitbit reauth disconnects the watch |
| `__test__/__unit-test__/__components-test__/FeedbackCard.unit.test.js` (new) | FeedbackCard sections and Regenerate; ConsentModal text, buttons and hidden state |
| `__test__/__integration-test__/__main-tab-test__/__main-screen-test__/PixelWatchScreens.test.js` | 7 new DailySummary tests: consent then feedback, decline, cached day across date changes, regenerate, no data, error and retry, reauth shows the connect prompt |

`npm test` (2026-10-12):
- `SmartClothingApp/`: 31 suites, 279 tests, all passed.
- `insights-service/`: 13 suites, 206 tests, all passed (unchanged).

## Manual verification

On the lead's phone, 2026-10-12 at about 11:14 PM, with real Pixel Watch data:
- [x] **Oct 11** (7h 31m sleep, 40m awake, resting HR 74, a 12-minute run at 175 bpm average): Get feedback → consent → card. Usage row: 1969 in / 130 out tokens.
- [x] **Oct 12** (about 5 h of sleep): feedback card. Usage row: 1910 in / 122 out tokens.
- [x] **Reopening a day uses the cache.** After an app restart (23:35), Oct 12 and Oct 11 showed their cards with only the day and week requests in the ngrok log, no `POST /api/insights/generate`, and no new usage row.
- [x] **Regenerate** on Oct 11 (23:37) made one Claude call, wrote one usage row and replaced the card with new wording: "Short hard run on choppy sleep - hold steady".
- [x] **No-data day:** Thu Oct 8 (no sleep, no workouts, 208 steps) shows "There's no sleep or workout recorded for this day..." after Get feedback, with no usage row, because the service returns `NO_DATA` before calling Claude.
- [x] **Screenshots** over adb (below).

The `usage-log.csv` rows from this phase:

| Time (local) | Day | Input | Output | Source |
|---|---|---|---|---|
| 23:01 | Oct 11 | 1969 | 330 | `try-coach` on the real Oct 11 day (from the ngrok inspector) with the phone's profile |
| 23:14 | Oct 11 | 1969 | 130 | phone |
| 23:14 | Oct 12 | 1910 | 122 | phone |
| 23:37 | Oct 11 | 1969 | 124 | phone, Regenerate |

The phone sent `{ gender: "male", age: 26, height: 70, weight: 262, sports: "running" }` for the profile, so `buildCoachProfile` and the units work end to end.

**First attempt failed with HTTP 503 (22:59).** The service never sends a 503. The server process (`node --watch src/server.js`) was replaced 7 seconds after the request arrived, and no response or usage row was written, so the 503 most likely came from ngrok when the upstream connection dropped. Two causes were ruled out: Claude itself (the same real day ran through `getFeedback` with `try-coach` in 7 s) and the lazy SDK `require` restarting `--watch` (tested on its own). Retrying worked. The root cause is unknown; the server terminal log from that moment would show it. The service had also been stopped by mistake at 22:45 during this session and was restarted by the lead.

**Lead's read of the Oct 11 feedback on the phone** ("Hold steady next run: sleep was fragmented"):
- Correct: it spotted that the run was a hard, peak-heavy effort ("avoid pushing into peak effort again").
- What it couldn't know: the first 0.48 mi was a straight jog; this was the first run after a few weeks of eating poorly and being less active; and the night-time wake-ups were from alarms. Claude only sees one day and no notes (a locked PoC decision), so this context is missing. This is input for the P5 evaluation.

## Screenshots

On the lead's phone, with the lead's own real data (shared with consent), 2026-10-12. The consent modal isn't shown because consent was already given on this phone; the integration tests cover it.

Top row, left to right:
- Sun Oct 11 (the run), the cached card from the first request.
- The same day after Regenerate.
- Mon Oct 12 (5h 09m of sleep), from the cache after an app restart.

Bottom row: Thu Oct 8 (no sleep, no workouts) before and after Get feedback.

![[T-003-P4_Feedback_Oct11_Cached.png|260]] ![[T-003-P4_Feedback_Oct11_Regenerated.png|260]] ![[T-003-P4_Feedback_Oct12_Cached.png|260]]

![[T-003-P4_Feedback_Oct8_Idle.png|260]] ![[T-003-P4_Feedback_Oct8_NoData.png|260]]

## Deviations from the plan

- **A card on DailySummary instead of an `AIFeedback` screen plus a Home card** (lead, 2026-10-12). DailySummary already has the date picker and was built with a placeholder for this card in P2. The master ticket's P4 section was updated.
- **`ageFromDob` util.** The ticket said to compute age "the same way as Profile". The logic was moved into a shared util instead of being copied, and Profile now uses it.
- **`startHandleFitbitError`** was pulled out of `deviceActions.js` so a reauth error on the feedback request disconnects the watch the same way the day loader does.

## Follow-ups

- The feedback cache key is per day, not per user. If someone else signs in on the same phone, they'd see the previous user's cached feedback for that day. This is fine for the PoC (one athlete per phone). Clear the `aiFeedback:` keys on logout if this goes past the PoC.
- Today's feedback is cached like any other day, so it doesn't update as the day goes on unless the athlete taps Regenerate.
- There's no way to withdraw consent in Settings yet.
- The output was much shorter from the phone (122-130 tokens) than from `try-coach` on the same day (330 tokens). Compare them in P5.
- Claude has no multi-day context (returning after weeks off) and no athlete notes (alarms woke me, the first part was a jog). P5 should judge whether a 7-day trend or a short optional note is worth adding after the PoC.
- Find the cause of the 503 (one dropped request; see Manual verification).
- Add the `Frontend/AI_Feedback` note after the merge to main (accuracy rule).

## Related Notes

- [[T-003_AI_Feedback_PoC]]
- [[T-003-P3_Claude_Feedback_Backend]]
- [[T-003-P2_App_Connect_Pixel_Watch]]
