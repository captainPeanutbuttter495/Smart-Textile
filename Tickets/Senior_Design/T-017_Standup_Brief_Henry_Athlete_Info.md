# T-017 Standup Brief: Henry, Athlete Info on real data + coach AI card

Henry switches the coach's Athlete Info page from fake data to the real data the athlete app saves, then adds an AI card that only calls Claude when the week's data is good enough.

---

## The big picture

Today a coach opens Athlete Info and sees charts built from **fake** data (`HeartRateDataHC`, `SleepDataHC`, `VO2MaxDataHX`). The real data lives in `DailyStats`, one doc per athlete per day, which the athlete app already saves. Henry connects the page to that, then puts an AI summary on top.

| Phase | What | Question it answers |
|-------|------|---------------------|
| P0 | Get it running | Can Henry see the page locally? |
| P1 | Server: read the data | Can the API hand out `DailyStats`? |
| P2 | Page: show the data | Does the coach see real charts? |
| P3 | The "is it enough?" check | Is this week worth sending to Claude? |
| P4 | The AI card | Claude summary, saved so it isn't paid for twice |

P1 and P2 are the **real data** half. P3 and P4 are the **AI card** half.

---

## P0: Set up (no code)

**Goal:** get the dashboard running on their laptop and see the current page.

- Backend: `npm run dev:api:data-switch`. Frontend: `npm run dev`, in a second terminal.
- Flip the bottom-right toggle to **Firebase**.
- Open Athlete Info for a real athlete, and read Carlos's route and data-reader files to learn the patterns.

**Why:**
- Carlos's branch has a set way to add routes and data readers. Copying it means Carlos's and Devon's work plugs in without rewrites.
- Local mode checks the Firebase sign-in but skips the coach-access check, so Henry doesn't wait on Devon.

**Done when:** the page runs and Henry says they're ready.

---

## P1: A server route that reads DailyStats

**Goal:** one API endpoint that returns an athlete's days.

```
GET /api/athletes/<athleteId>/daily-stats?from=2026-10-19&to=2026-10-25
-> { days: [ DailyStats doc, DailyStats doc, ... ] }
```

**What Henry builds:**
1. **A data reader** that queries Firestore for those dates.
2. **A Postgres placeholder** that answers "not available yet", because Carlos's Firebase/Postgres toggle needs both sides.
3. **The route.** It:
   - checks the input (a real id, real dates, at most 31 days)
   - leaves out today, which is never saved
   - calls `authorize(...)`, one line
   - returns the days

**Why:**
- In Carlos's new setup the browser no longer reads Firestore directly; everything goes through the API. So the page needs a route.
- `authorize(...)` is the hook Devon's code uses later to make sure a coach only sees their own athletes. Henry leaves the hook and doesn't write the check.
- When the platform/Postgres side is ready, someone replaces the placeholder and the page keeps working unchanged.

**Done when:** the route returns real days with Firebase selected.

---

## P2: Athlete Info shows real data

**Goal:** the coach's charts show the athlete's real week.

| Chart | Reads from | Note |
|-------|-----------|------|
| Heart rate | `heart.hr5min` | Labelled "5-minute averages"; gaps where the watch wasn't worn |
| VO2 max | `vo2Max { low, high }` | Fix the zone colours: real values are about 30-60, not 0-100 |
| Sleep | `sleep.stages` | A real stage timeline (deep / light / REM / wake), not just totals |
| Workouts | `workouts[]` | A simple list |

Anything that isn't collected says **"Unavailable"**, never 0.

**Day drill-down:** the coach clicks a day and sees that day on its own: its charts, plus the athlete's own AI feedback for that day. The athlete app already saves that feedback (`AIFeedback`), so this is a small read route and **no new Claude call**.

**Why:**
- It's what Dr. Jiang asked for: real data on the dashboard, not fake data.
- A 0 looks like a real reading ("0 hours of sleep") and misleads the coach.
- After this phase the page stops using the old routes, so Matthew can delete them.

**Done when:** the page shows a real week, and the Network tab shows only the new route. A screenshot goes in the PR.

---

## P3: The "is this week good enough?" check

**Goal:** one function that looks at 7 days and answers **ok**, **warn** or **block**, with a plain reason.

```
checkCoachData(days) -> { level: "block", reasons: ["Only 2 of the last 7 days were recorded."] }
```

**The main cases** (the ticket lists all 11):

| Case | Result |
|------|--------|
| No data at all | Block |
| Fewer than 4 usable days out of 7 | Block |
| Newest day more than 2 days old | Warn |
| Newest day more than 7 days old | Block |
| Watch off overnight, so the sleep number is fake | Warn, and that night doesn't count |
| VO2 max missing | Fine; it's just left out |

**Why:**
- **Money:** a Claude call on bad data costs the same as one on good data. Blocking saves paying for useless answers.
- **Trust:** if the AI says "you slept 2 hours" when the watch was just off, the coach stops trusting the card. "Not enough data this week" is honest.
- **A pure function** (days in, answer out, no database) is easy for Kam to test later. It runs on the server, so a blocked week never reaches Claude.

**Done when:** the PR description walks through each case and what the function returns.

---

## P4: The AI card (waits on Haley's T-014)

**Goal:** a card on Athlete Info with three parts: **performance summary**, **key insights** and **needs attention**.

**When a coach opens the card:**
1. The server reads the athlete's last 7 days (P1).
2. It runs the check (P3). If blocked, it shows the reasons and stops. **No Claude call.**
3. It looks for **Haley's saved insight**. If the data hasn't changed, it shows the saved one. **No Claude call.**
4. Otherwise it calls Claude, saves the answer through Haley's code, and shows it.

**Why a week, not a day:**
- Coaches act on **patterns** ("resting HR up 3 days in a row", "under 6 h of sleep on 4 of 7 nights"), not on one bad night.
- The athlete already gets a daily AI feedback, so a daily coach summary would mostly repeat it.
- The 7-day window moves every morning, so the card still refreshes once a day, at about the same number of Claude calls as a daily one.
- For a single day, the coach uses the day drill-down from P2.

**Why:**
- **It waits on Haley** because steps 3 and 4 use Haley's `coachInsights` code and reply format. Henry writes the prompt to match.
- **No Regenerate button** in this version keeps costs down: a new call only happens when there's new data.
- **Henry's own Anthropic key** goes in the server's `.env`, never in the browser. Henry gets and manages it.

**Done when:** opening the card twice calls Claude only once, and a blocked athlete shows reasons with no call.

---

## How it connects to the other tickets

```
Haley (T-014)  ->  where the AI answer is saved  --+
                                                   +-->  Henry P4 uses both
Henry P1-P3    ->  real data route, page, check  --+
Kam (T-015)    ->  later tests Henry's check and Haley's module, runs them in CI
```

## What Henry does NOT do

- Login and "which coach sees which athlete": Devon
- Tests: Kam
- The saved-insight schema: Haley (T-014)
- Deleting the old routes and moving Team Insights' heart-rate chart: Matthew

## Blockers today

- **None for P0-P3.**
- P4 waits on Haley's module being merged, and on Henry's own API key.
- Production use waits on Devon's login work. Henry's local mode doesn't.

---

## Related Notes

- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]
- [[T-014_Standup_Brief_Haley_Schema]]
- [[T-015_Standup_Brief_Kam_CI]]
