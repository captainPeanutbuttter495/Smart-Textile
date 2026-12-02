---
id: T-016
title: Only allow AI feedback when the watch was worn enough (wear check from the 5-minute heart-rate timeline)
area: Data / AI
priority: Medium
status: Draft
assignee: Matthew Garcia
github_issue: —
created: 2026-10-25
updated: 2026-10-25
---

# T-016: Only allow AI feedback when the watch was worn enough

## Summary

Today the service calls Claude for any day that has a sleep log or a workout (`hasCoachableData` in `insights-service/src/lib/coach.js`). It can't tell a short night from a night the watch wasn't worn. This ticket uses the day's 5-minute heart-rate timeline (`heart.hr5min`, 288 slots, from T-009 P1) to measure how long the watch was worn. When too little of the day or night was recorded, the app says so, and the paid Claude call is skipped or made with a "partial data" warning.

## Why

- **Wrong feedback (lead, 2026-10-25):** the lead slept about 1:00 to 9:15 AM but only put the watch on at 6:30. Fitbit logs about 2.5 h as the main sleep. The prompt's first rule ("sleep < 6h = insufficient recovery, lead with it", `coach.js`) then produces "Back off after short sleep", which isn't true. The prompt says to use the thresholds "unless the data looks incomplete", but it never says what incomplete looks like.
- **Cost:** every Get feedback or Regenerate is a paid Claude call. Spending money on a day without the full picture gives feedback that's wrong, or that the athlete won't trust (more Regenerates, see `regeneratedCount` in [[T-009_Save_Daily_Stats_To_Firestore]]).
- **The signal already exists:** in `hr5min`, a `null` slot means the watch had no reading for that 5 minutes, which almost always means it wasn't on the wrist. No extra Fitbit calls and no extra writes are needed.

## User stories (to explore before building)

Each story needs a decision: **block** the call, **allow with a warning** (the prompt is told what's missing), or **allow** as is.

1. **Watch off for part of the night** (the 2026-10-25 case): no heart rate from midnight until the bedtime of the logged sleep, and bedtime is late (for example after 4 AM). The sleep total is not real.
2. **Watch off all night, worn all day:** no sleep log, but a workout. Today this is allowed (a workout is enough). Should feedback cover only the workout and say sleep is unknown?
3. **Watch charging for 1-2 hours during the day:** small daytime gap. Probably allow.
4. **Watch worn only for the workout:** a run is recorded, almost nothing else. Workout-only feedback, or block?
5. **Watch never worn:** no sleep, no workouts. Already blocked (`NO_DATA`).
6. **Heart-rate call failed** (`hr5min` is `null`, not an array of nulls): wear time is unknown, not zero. Fall back to today's behavior rather than blocking.
7. **Today, still in progress:** the day isn't over, so coverage is always low. The check has to count only the hours that have passed, or not apply to today.

## Scope (draft)

1. **Wear coverage from `hr5min`** (`insights-service`, next to `hasCoachableData`):
   - day coverage = non-null slots / slots that have passed (288 for a finished day);
   - overnight coverage = non-null slots from 00:00 until the sleep's `wakeTime`;
   - an "off before bedtime" flag: no readings between 00:00 and `bedTime`, with bedtime after a cutoff.
2. **Decide the thresholds** from the user stories. Starting points to test against real days: about 80% day coverage (about 19 of 24 h) and about 90% overnight coverage. The lead's idea is "worn about 24 hours".
3. **Gate or warn:**
   - below the threshold, the service returns a new reason (for example `PARTIAL_DATA`, with the coverage) instead of calling Claude;
   - or it calls Claude with a line in the prompt ("Watch worn 6h40m overnight; sleep before 06:30 was not recorded") and a prompt rule telling Claude not to lead with sleep when it's partial.
4. **App:** the feedback card shows why (for example "Your watch wasn't worn long enough last night for feedback") instead of the button. No call, no `AIFeedback` write.
5. Optional: store the coverage in `DailyStats` (for example `wearMinutes`), so the dashboard can see it too. This is a non-breaking new field.

## Out of scope

- Changing what `DailyStats` stores for sleep. The document records what the watch saw; the check only changes how the feedback reads it.
- Manual sleep logs in the Fitbit app (worth a test, but separate).
- Health Connect and HealthKit coverage (T-001, T-010). The same `hr5min` shape works for them once they build it.

## Acceptance criteria

- [ ] Wear coverage is computed from `heart.hr5min`, with tests for a full day, the late-bedtime night, a daytime charging gap, and `hr5min: null`
- [ ] The day from 2026-10-25 (watch on at 06:30) does not produce "short sleep" feedback
- [ ] Below the threshold, no Claude call is made and the app explains why
- [ ] `hr5min: null` (failed call) keeps the current behavior
- [ ] `npm test` passes in `insights-service/` and `SmartClothingApp/`

## Reference material

- `insights-service/src/lib/coach.js`: `hasCoachableData`, the sleep thresholds and signal priority in the system prompt
- `insights-service/src/lib/normalizeDay.js`: `pickMainSleep`, `heart.hr5min`
- `insights-service/src/routes/insights.js`: the `NO_DATA` response
- `SmartClothingApp/src/actions/insightActions.js`: how the app handles a reason instead of an insight

## Estimate

About 1 day after T-009 is done. The hard part is choosing thresholds that block bad days without blocking normal ones (charging, a loose band). Test them against a week of the lead's real `DailyStats` docs first.

## Related Notes

- [[T-009_Save_Daily_Stats_To_Firestore]]
- [[T-009-P1_Service_HR5min_VO2Max]]
- [[T-003_AI_Feedback_PoC]]
- [[T-001_Android_Health_Connect]]
- [[T-010_iOS_Apple_Watch_AI_Feedback_PoC]]
