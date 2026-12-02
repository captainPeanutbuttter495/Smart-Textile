---
id: T-003-P3
title: "Phase 3: Claude feedback - backend"
parent: T-003
area: Data / Infra
status: Done
assignee: Matthew Garcia
branch: feature/insights-service
pr: — (pushed, not yet opened)
created: 2026-10-12
updated: 2026-10-12
---

# T-003-P3: Phase 3 - Claude feedback: backend

Write-up of the completed Phase 3 of [[T-003_AI_Feedback_PoC]].

## Summary

`insights-service` can now ask Claude for feedback on one day of Pixel Watch data.
- **Endpoint.** `POST /api/insights/generate` takes a date and the athlete's signup profile. It fetches that day from Fitbit and returns a short feedback object: `{ headline, keySignals[], focus[] }`.
- **Cost tracking.** Every call's token counts are written to `usage-log.csv` for the P5 cost estimate.
- **Model.** `claude-opus-5-5`, chosen by the lead.

Nothing changes in the app yet. The feedback card on DailySummary is P4, so this phase was checked with a script (`npm run try-coach`) on a made-up day.

## What was built

1. **`src/lib/coach.js`.** The coaching logic, ported from Momentum's `backend/lib/coach.js`.
   - **What was kept from Momentum:** the sleep and heart-rate thresholds, the signal priority list, "one lead story", the cause-to-action rule, the word limits and the strict grounding rules.
   - **What was dropped:** goals, morning briefings, training progression, `trainingNote` and the weekly summary.
   - **Framing.** It is a look back over the day, with advice for the next session. Chris asked for a look back rather than a morning score.
   - **Profile.** `sanitizeProfile` drops the app's `"No Data"` placeholder and impossible numbers, and trims `gender` and `sports` to 60 characters, since they are free text that goes into the prompt. Missing fields are left out of the prompt.
   - **User message.** `buildUserMessage` builds it from the normalized day:
     - sleep and its stages, with bed and wake times;
     - resting HR, plus yesterday's for comparison;
     - zone minutes and steps, labelled as daily movement;
     - workouts, with distance in km and pace.
   - **Left out of the prompt:** the sleep-stage timeline (`sleep.levels`), the workout `logId`, `hasGps` and calories.
   - **The Claude call.** `getFeedback` calls `client.beta.messages.create` with:
     - effort `low`;
     - a JSON schema output format;
     - the server-side refusal fallback (`fallbacks: "default"`).
   - **Results and errors.**
     - It parses the reply.
     - If the reply was cut off by `max_tokens`, it recovers what it can (`recoverPartialInsight`).
     - It throws `COACH_REFUSED` on a refusal and `COACH_API_ERROR` when the API call fails.
   - `hasCoachableData`: a day needs sleep or at least one workout before Claude is called.
2. **`src/lib/usageLog.js`.**
   - Appends `timestamp,date,model,input_tokens,output_tokens` to `usage-log.csv`, which is gitignored; `USAGE_LOG_PATH` moves it.
   - It never throws, so a logging problem can't break a response.
   - `model` is the model that actually answered, which can differ after a refusal fallback.
3. **`src/lib/fitbitDay.js`.** The day fetch (4 Fitbit calls), the date check and the Fitbit error mapping. They were moved out of `routes/fitbit.js` so `/day` and `/insights/generate` share one copy. `/day` is unchanged.
4. **`src/routes/insights.js`.** `POST /api/insights/generate`, mounted in `app.js`. `config.js` reads `ANTHROPIC_API_KEY`, `COACH_MODEL` and `USAGE_LOG_PATH`.
5. **`scripts/tryCoach.js`.** `npm run try-coach -- <day.json> [profile.json]` makes a real Claude call on a saved day without the app, and writes a usage row.
6. **Dependency.** `@anthropic-ai/sdk` `^0.133.0`, loaded with CommonJS `require` (the client is the module's `.default`).

## Files changed

All paths are in `insights-service/`.

| File | Change |
|------|--------|
| `src/lib/coach.js` | added: prompt, profile cleanup, Claude call, parsing |
| `src/lib/usageLog.js` | added: token usage CSV |
| `src/lib/fitbitDay.js` | added: shared day fetch and Fitbit error mapping (committed with T-005, because T-005's `routes/fitbit.js` imports it) |
| `src/routes/insights.js` | added: `POST /api/insights/generate` |
| `src/routes/fitbit.js` | modified: `/day` uses `fitbitDay.js` |
| `src/app.js` | modified: mounts `/api/insights` |
| `src/config.js` | modified: `anthropicApiKey`, `coachModel`, `usageLogPath` |
| `scripts/tryCoach.js` | added: the manual check without the app |
| `__test__/fixtures/day-sample.json` | added: an **invented** day (6h22m sleep, a 12-min run at 175 bpm), not real data |
| `__test__/coach.test.js`, `usageLog.test.js`, `insights.routes.test.js` | added |
| `.env.example` | `COACH_MODEL=claude-opus-5-5`, optional `USAGE_LOG_PATH` |
| `README.md` | endpoint, error codes, "Claude feedback" section, `try-coach` |
| `package.json`, `package-lock.json` | `@anthropic-ai/sdk`, the `try-coach` script, new description |

## Endpoints / interfaces

| Method | Path | Auth | Request | Response |
|--------|------|------|---------|----------|
| POST | `/api/insights/generate` | Firebase ID token + `X-Fitbit-Token`, `X-Fitbit-Refresh-Token` | `{ date: "YYYY-MM-DD", profile?: { gender, age, height (in), weight (lbs), sports } }` | `{ insight: { headline, keySignals[], focus[] }, usage: { model, inputTokens, outputTokens }, refreshedTokens? }`, or `{ insight: null, reason: "NO_DATA", refreshedTokens? }` |

Errors:

| Status | Code | When |
|--------|------|------|
| 400 | `INVALID_DATE` | the date is missing or not `YYYY-MM-DD` |
| 401 | `UNAUTHENTICATED`, `FITBIT_NOT_CONNECTED`, `FITBIT_REAUTH_REQUIRED` | the same as the Fitbit routes |
| 500 | `COACH_NOT_CONFIGURED` | `ANTHROPIC_API_KEY` or `COACH_MODEL` is missing; it is checked before any Fitbit call |
| 502 | `FITBIT_API_ERROR` | Fitbit failed |
| 502 | `COACH_API_ERROR` | the Claude call failed |
| 502 | `COACH_REFUSED` | Claude refused, including after the fallback |

As with every P1 route, `refreshedTokens` comes back on **every** outcome, errors included, so the app must keep saving it. **P4 contract:** `age` is worked out on the phone from `dob`; the service doesn't see `dob`.

The flow matches "Dynamic - Get feedback" in [[T-003_AI_Feedback_PoC]], except that the AsyncStorage cache arrives in P4.

## Tests

| Test file | What it covers |
|-----------|----------------|
| `__test__/coach.test.js` (30) | profile cleanup and limits; the system prompt has the profile and has no goal or progression text; the user message (no `levels`, ids or calories, km and pace, empty-day wording, yesterday's RHR); parsing, cut-off recovery and fence stripping; the request sent to Claude (model, schema, effort, fallback); usage mapping, the fallback model name, refusal and API errors |
| `__test__/usageLog.test.js` (3) | header written once, rows appended, no throw when the file can't be written |
| `__test__/insights.routes.test.js` (19) | auth, bad dates, no Fitbit token, not configured (no Fitbit call), the happy path with logged usage, the cleaned profile reaching the prompt, `NO_DATA` (no Claude call), `refreshedTokens` on success, `NO_DATA` and errors, reauth, Fitbit 502, Claude 502, refusal, no profile |

`npm test` in `insights-service/`: **13 suites, 206 tests passed** (2026-10-12, with the SDK installed). No test calls the network: Firebase, Fitbit and the Anthropic client are all faked.

## Manual verification

On 2026-10-12, `npm run try-coach -- __test__/fixtures/day-sample.json` was run with the real key and `COACH_MODEL=claude-opus-5-5`, using the script's sample profile (22, male, 5'10", 165 lbs, track and field). It made one call:

```json
{
  "headline": "Short, shallow sleep: hold steady next session",
  "keySignals": [
    "Only 58min deep sleep in 6h22m, limiting recovery",
    "41min awake fragmented an already marginal night"
  ],
  "focus": [
    "Keep the next track session controlled after today's 7 peak minutes",
    "Save top-speed work until sleep and deep sleep rebound"
  ]
}
```

- **Grounded.** Every number is in the sample day: 382 min asleep, 58 min deep, 41 min awake, 7 peak minutes on the run. The 61 vs 59 bpm resting-HR change was left out, as the "1-2 bpm is noise" rule says. "Track" comes from the profile's sport.
- **Format.** Every field is within its word limit.
- **Usage row written:** `claude-opus-5-5, 1973 input, 482 output tokens`. Output tokens include thinking. At the claude-api skill's listed prices ($4 / $20 per million) that one call cost about **$0.018**. This is a single sample; P5 builds the real estimate from a week of rows.

## Deviations from the plan

- **Manual check on an invented day, not a real one.** There is still no way to get a Firebase ID token outside the app (the lead skipped an ID-token script in P1), so P3 was checked with `try-coach` on a made-up day. The first call on real watch data happens on the phone in P4.
- **Structured output instead of a free-text parse.** Momentum asked for JSON in the prompt and parsed free text. P3 uses the API's JSON-schema output, so the reply is always valid JSON. `recoverPartialInsight` is kept only for replies cut off by `max_tokens`.
- **Effort `low` and refusal fallback.** Opus 5.5 can't turn thinking off. Low effort keeps it short. The skill recommends the server-side refusal fallback for this model, so it is on.
- **`fitbitDay.js` refactor.** It was not in the plan's Scope; it avoids a second copy of the day fetch.
- **Profile field names.** The service accepts the app's own `userMetricsData` names (`height`, `weight`, `sports`) plus `age`, and renames them internally. The master ticket only listed the fields.

## Follow-ups

- ~~Commit the SDK install~~ done in `2ca24d7`. ~~Set `COACH_MODEL` in `.env`~~ done 2026-10-12; the service boots and `/api/insights/generate` answers 401 without an ID token.
- **`npm audit`** reports 34 vulnerable packages, none from the Anthropic SDK. They come through `jest` (dev only) and `fast-xml-parser` (T-005). Check whether a non-breaking `fast-xml-parser` update exists; `npm audit fix --force` would bring in breaking upgrades.
- **The prompt's advice is coaching, not medical.** P4's consent modal should say so.

## Related Notes

- [[T-003_AI_Feedback_PoC]]
- [[T-003-P1_Insights_Service_Fitbit_OAuth]]
- [[T-003-P2_App_Connect_Pixel_Watch]]
- [[T-005_Workout_Detail_Page]]
