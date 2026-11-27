---
id: T-012
title: "Team Insights AI Feedback PoC: Claude reads a team's health metrics and gives the coach one overall assessment"
area: Coaching Dashboard / Data / AI
priority: High
status: Draft
assignee: Senior design AI group (Hannah + 2)
github_issue: —
created: 2026-10-17
updated: 2026-10-17
---

# T-012: Team Insights AI Feedback PoC: Claude reads a team's health metrics and gives the coach one overall assessment

**Master ticket, for the senior design team (Coaching Dashboard repo).** It holds the proposal, the architecture and the **progress checklist**. The lead presents it to Dr. Jiang at the Team Leaders meeting on **Tue 2026-10-20**. Each phase is developed separately. When a phase is finished, a write-up `T-012-Px_*.md` goes in this folder, and the checklist below is updated.

---

## User story

> A user with the **coach** role signs in to the Coaching Dashboard and lands on their dashboard. They open **Team Insights** to check on the team's overall health. At the top of the page, a **Team AI assessment** card shows Claude's overall read of the team over the last 7 days. It covers how the team slept and recovered, how hard they trained, who stands out and should be checked on, and what to focus on. The coach can regenerate it, and opening the page again shows the saved assessment without a new Claude call.

## Summary

[[T-003_AI_Feedback_PoC]] proved the pattern for **one athlete**: real watch data -> a stateless backend -> Claude -> a feedback card in the app. Nobody has tried it for **a group** yet, in the app or on the dashboard.

This proof of concept does it for a small real team: the lead, Carlos, and later Christopher (a volleyball student athlete). Each person's daily health metrics are saved to Firebase (`Users/uid/DailyStats/date`). The Coaching Dashboard's **Insights API** (`server/server.js`, on Render) reads the coach's roster for the last 7 days and turns it into a compact table. It sends that to Claude with athlete names replaced by labels, and saves the result for the coach. The **Team Insights** page shows it in a new card.

The PoC answers three questions for Dr. Jiang:
1. **Can Claude give a useful team-level assessment from several athletes' data at once?** Does it notice who differs, and does it stay grounded in the data?
2. **What does it cost?** Tokens per call grow with athletes x days. Measure at 2-3 athletes, then project to 50-60.
3. **What infrastructure does it need** to move from Firebase to the Boracle platform later?

## Why

- **Dr. Jiang (Team Leaders meeting, 2026-10-13):**
  - Three senior design students, including Hannah, work on the AI feature and should "mimic" the lead's work on the Coaching Dashboard and learn how to integrate Claude.
  - The lead should save real data to Firebase, so the team can build Team Insights views for multiple members.
  - Cost matters: about one call per athlete per day, and roughly $0.30 per athlete per month in her estimate.
  - See the meeting notes in [[T-003-P6_Presentation_Walkthrough]].
- **The lead and Carlos (2026-10-16):**
  - Displaying one athlete's data on the dashboard is a plain Firebase read ([[T-011_Dashboard_Athlete_Health_Page]]).
  - The interesting work, and a good chunk of work for the rest of the semester, is the **group summary** on Team Insights, the page where coaches already compare athletes.
  - Start with the lead and Carlos, then add Christopher, who has a very different profile (lifelong athlete).
- **Coaches look at teams, not one athlete at a time.** Toan and Carlos asked on 2026-09-25 to "generate once and let both apps read it". This ticket is the coach-side half of that.
- **It extends the T-003 work instead of repeating it.** It reuses T-003's prompt rules (grounding, tone), output style, caching idea and cost method, and adds what's new: many athletes in one prompt, privacy labels, and a server-side cache.

---

## Current state (checked 2026-10-17)

`coaching-dashboard` @ `origin/main` `7cde460`:

- **Team Insights works with live data.** It loads the coach's roster with `GET /api/getUsers?coachId=` (from the coach's `authorizedAthletes`). It charts raw series from `/api/team/heart-rate` with bounded reads: at most 20 athletes, 7 days and 20,000 rows (`server/data/teamHeartRate.cjs`). Sleep, VO2 max and respiratory rate are switched off with a 503 ("temporary containment") until they have bounded queries. There is **no AI**.
- **The Insights API has no auth.** It runs on Render with a Firebase service account and verifies no token on any route. The fix is planned as SEC-1 (dashboard repo, `tickets/SEC-1/`), not built. A route that spends money on Claude **must not** ship without auth, so this ticket adds auth to its own routes (see P2).
- **The roster array is set outside the dashboard.** Nothing in the dashboard repo writes `authorizedAthletes` (dashboard backlog). Test rosters are set up by hand.
- **The health data is old.** The newest sample in the project was from 2025-03-27 (dashboard backlog, 2026-09-05), and Carlos isn't sure which existing data is real and which is fake.

Smart Clothing side (`feature/insights-service`, not on `main`):

- Per-day metrics exist **only in memory** today. [[T-009_Save_Daily_Stats_To_Firestore]] (Draft) will save the lead's days to `Users/uid/DailyStats/date`, and [[T-007_Save_AI_Feedback_To_Firestore]] (Draft) will save each athlete's own feedback.
- **The lead's source has a hard end date.** The Fitbit Web API shuts off on **2026-10-30**. After that, the lead's data needs Health Connect ([[T-001_Android_Health_Connect]]) or an Apple Watch ([[T-010_iOS_Apple_Watch_AI_Feedback_PoC]]).
- **Carlos records with an Apple Watch** (decided 2026-10-17; he is not keeping the Samsung watch). His data reaches Firestore through the iOS app, [[T-010_iOS_Apple_Watch_AI_Feedback_PoC]], which saves with the same shared schema as the lead's Android app.
- **Christopher records with WHOOP.** Dr. Jiang put Health Connect and HealthKit ahead of WHOOP, so he joins later, on one of those two paths, or not at all in this PoC.

---

## Decisions (proposed, for Dr. Jiang to confirm)

| Decision | Proposal | Why |
|----------|----------|-----|
| Where it lives | **Team Insights** page (`/team-insights`), a new card above the charts | Coaches already compare athletes there. The roster and date range already exist |
| Who calls Claude | The dashboard's **Insights API** (Express on Render), new module `server/ai/` | Keeps the Anthropic key off the browser, and the API already reads Firestore with firebase-admin |
| What Claude reads | One **compact row per athlete per day** from `DailyStats`, for the last 7 days | One document per athlete per day costs very few Firestore reads and tokens. Raw heart-rate series are too big for a prompt |
| Data contract | `DailyStats` as defined in [[T-009_Save_Daily_Stats_To_Firestore]], with a `source` field | Any writer (Fitbit now, Health Connect / HealthKit next, Boracle later) fills the same shape, so the dashboard doesn't care where the data came from |
| Privacy | Athletes become **A, B, C** in the prompt, and the server maps the labels back to names. Name, email and uid are never sent to Anthropic | Less personal data leaves the system |
| Profile per athlete | Sport, age band (for example 20-24), sex, and a coarse experience level if the athlete has one | Lets Claude separate a lifelong athlete from a beginner (Chris, 2026-09-21) without sending exact personal details |
| Output | JSON: `headline`, `teamSignals[]`, `athletesToCheckOn[label, reason]`, `focus[]`, `dataGaps[]` | Same style as T-003's `headline / keySignals / focus`, plus the two things a team view needs |
| When it runs | **On demand** (Generate / Regenerate), cached per coach per week | Simplest PoC. The automatic daily run Dr. Jiang liked comes after the PoC |
| Cache and usage | `Users/coachUid/TeamFeedback/weekEnd`: the result, the athlete labels, model, input and output tokens, and when it was created | Render's disk isn't persistent, so the usage log lives in Firestore. It is also the data P4 uses for the cost estimate |
| Auth | `Authorization: Bearer <Firebase ID token>`, `verifyIdToken`, **coach role**, and **roster check**, on the new routes only | A route that spends money can't be open. The middleware is written so SEC-1 can reuse it everywhere |
| Model | Start with the same model as T-003 (`claude-opus-5-5`, effort low, JSON-schema output). Compare one cheaper model in P4 | Comparable with T-003. Pick the exact ids and prices with the `claude-api` skill at build time, not from memory |
| Spend guard | The senior design team **creates and owns its own Anthropic key** (the lead's key is not shared), with a **monthly spend limit**, plus at most N generations per coach per day | No surprise bills, and the team owns its cost data |
| Storage, long term | Firebase for the PoC. **Boracle platform (Postgres)** when the middleman pipeline is ready | Dr. Jiang: both apps will eventually read from Boracle (2026-10-13) |

---

## Architecture (target state, C4)

Same mermaid conventions as the vault: dashed borders = new in this ticket, gray = external, gray dashed = planned later.

### Level 1 - System Context

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    athletes["<b>Athletes</b><br/>lead, Carlos, later Christopher<br/>wear a watch every day"]
    coach["<b>Coach</b><br/>checks on the whole team"]

    app["<b>Smart Clothing App</b><br/>saves each athlete's day<br/>to Firebase"]
    dash["<b>Coaching Dashboard</b><br/>Team Insights page<br/>+ Team AI assessment"]

    fs["<b>Firebase</b><br/>Auth + Firestore<br/>DailyStats, TeamFeedback"]
    claude["<b>Claude API</b><br/>Anthropic"]
    boracle["<b>Boracle platform</b><br/>Postgres, via the middleman app<br/>(later)"]

    athletes -->|"uses"| app
    app -->|"writes daily stats"| fs
    coach -->|"opens Team Insights"| dash
    dash -->|"reads roster and 7 days,<br/>caches the assessment"| fs
    dash -->|"one call per team,<br/>labels instead of names"| claude
    app -.->|"later"| boracle
    dash -.->|"later reads from"| boracle

    style athletes fill:#08427B,color:#fff,stroke:#073B6F
    style coach fill:#08427B,color:#fff,stroke:#073B6F
    style app fill:#1168BD,color:#fff,stroke:#0E5CA4
    style dash fill:#1168BD,color:#fff,stroke:#0E5CA4,stroke-dasharray: 5 5
    style fs fill:#999,color:#fff,stroke:#888
    style claude fill:#999,color:#fff,stroke:#888
    style boracle fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
```

### Legend

- **Dark blue** = people
- **Blue** = our systems; **dashed border** = changed by this ticket (the dashboard)
- **Gray** = external systems; **gray dashed** = planned, not part of the PoC
- **Dashed arrow** = later relationship

### Level 2 - Container

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    coach["<b>Coach</b><br/>Browser"]

    subgraph sys["Coaching Dashboard"]
        spa["<b>Web SPA</b><br/>React 18, Vite, Tailwind<br/>Team Insights + TeamAIAssessmentCard<br/>Netlify"]
        api["<b>Insights API</b><br/>Node, Express, firebase-admin<br/>+ server/ai team feedback<br/>Render, ANTHROPIC_API_KEY"]
    end

    subgraph data["Firebase project"]
        auth["<b>Firebase Auth</b><br/>ID tokens"]
        stats[("<b>Users/uid/DailyStats</b><br/>one doc per athlete per day")]
        roster[("<b>Users/coachUid</b><br/>role, authorizedAthletes")]
        cache[("<b>Users/coachUid/TeamFeedback</b><br/>assessment + token usage")]
    end

    writers["<b>Writers</b><br/>Smart Clothing App T-009,<br/>Health Connect / HealthKit next"]
    claude["<b>Claude API</b>"]

    coach -->|"HTTPS"| spa
    spa -->|"sign in, getIdToken"| auth
    spa -->|"Bearer ID token<br/>POST /api/team/insights/generate"| api
    api -->|"verifyIdToken"| auth
    api -->|"role + roster"| roster
    api -->|"7 days, bounded reads"| stats
    api -->|"read / write"| cache
    api -->|"messages.create"| claude
    writers -->|"write daily"| stats

    style coach fill:#08427B,color:#fff,stroke:#073B6F
    style spa fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
    style api fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
    style auth fill:#999,color:#fff,stroke:#888
    style stats fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style roster fill:#85BBF0,color:#000,stroke:#5D9FD6
    style cache fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style writers fill:#999,color:#fff,stroke:#888
    style claude fill:#999,color:#fff,stroke:#888
    style sys fill:#E8E8E8,color:#333,stroke:#BBB
    style data fill:#E8E8E8,color:#333,stroke:#BBB
```

### Legend

- **Dark blue** = the coach
- **Blue dashed** = containers changed by this ticket
- **Light blue** = Firestore collections; **dashed** = new (`DailyStats` comes from T-009)
- **Gray** = external systems and the writers outside this repo
- **Light gray boxes** = boundaries

### Level 3 - Components, Insights API

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    spa["<b>Web SPA</b>"]

    subgraph api["Insights API - server/"]
        route["<b>routes/teamInsights.cjs</b><br/>GET latest, POST generate"]
        guard["<b>middleware/requireCoach.cjs</b><br/>verifyIdToken, role coach,<br/>roster check"]
        loader["<b>ai/teamDays.cjs</b><br/>roster -> DailyStats, 7 days,<br/>max 20 athletes"]
        table["<b>ai/teamTable.cjs</b><br/>labels A B C, compact rows,<br/>data gaps"]
        prompt["<b>ai/teamCoach.cjs</b><br/>system prompt, user message,<br/>JSON schema, parse"]
        store["<b>ai/teamFeedbackStore.cjs</b><br/>cache by coach and week,<br/>usage fields"]
    end

    fs[("<b>Firestore</b>")]
    claude["<b>Claude API</b>"]

    spa --> route
    route --> guard
    route --> store
    route --> loader
    loader --> table
    table --> prompt
    prompt --> claude
    guard --> fs
    loader --> fs
    store --> fs

    style spa fill:#999,color:#fff,stroke:#888
    style route fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
    style guard fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
    style loader fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style table fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style prompt fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style store fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style fs fill:#999,color:#fff,stroke:#888
    style claude fill:#999,color:#fff,stroke:#888
    style api fill:#E8E8E8,color:#333,stroke:#BBB
```

### Legend

- **Blue dashed** = new route and middleware
- **Light blue dashed** = new library modules (pure functions where possible, so they are easy to test)
- **Gray** = callers and external systems
- **Light gray box** = the API boundary

`teamTable.cjs` and `teamCoach.cjs` don't import Firebase or the Anthropic SDK directly; they take data and a client as arguments. That keeps them testable with `node --test` like `server/tests/teamHeartRate.hotfix.test.cjs`.

### Level 3 - Components, Web SPA

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    page["<b>pages/TeamInsights.jsx</b><br/>existing roster, range, charts"]

    subgraph feat["features/team-ai/"]
        card["<b>components/TeamAIAssessmentCard.jsx</b><br/>headline, signals, check on,<br/>focus, data gaps, states"]
        api["<b>api/teamInsightsApi.js</b><br/>apiUrl + Bearer ID token"]
    end

    server["<b>Insights API</b>"]

    page --> card
    card --> api
    api --> server

    style page fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
    style card fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
    style api fill:#85BBF0,color:#000,stroke:#5D9FD6,stroke-dasharray: 5 5
    style server fill:#999,color:#fff,stroke:#888
    style feat fill:#E8E8E8,color:#333,stroke:#BBB
```

### Legend

- **Blue dashed** = the page (one new card) and the new component
- **Light blue dashed** = the new API helper
- **Gray** = the backend
- **Light gray box** = the new feature folder (follows the repo's `features/<name>/` layout)

### Dynamic - Coach gets a team assessment

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    actor C as Coach
    participant S as Team Insights page
    participant A as Insights API
    participant F as Firestore
    participant L as Claude

    rect rgb(40, 85, 140)
        C->>S: open Team Insights
        S->>A: GET /api/team/insights/latest with ID token
        A->>A: verifyIdToken, role coach
        A->>F: TeamFeedback for this week?
        F-->>A: hit
        A-->>S: saved assessment, no Claude call
    end
    rect rgb(46, 110, 70)
        C->>S: tap Generate or Regenerate
        S->>A: POST /api/team/insights/generate with ID token
        A->>F: roster from authorizedAthletes
        A->>F: DailyStats for each athlete, last 7 days
        A->>A: label athletes A B C, build compact table
        A->>L: messages.create, team table and rules
        L-->>A: JSON headline, teamSignals, athletesToCheckOn, focus, dataGaps
        A->>F: save result, labels, tokens
        A->>A: map labels back to names
        A-->>S: assessment
        S-->>C: Team AI assessment card
    end
    rect rgb(140, 50, 50)
        A-->>S: 403 not your roster, 422 NOT_ENOUGH_DATA, 429 daily limit, 502 COACH_API_ERROR
        S-->>C: clear message, Retry where it helps
    end
```

### Legend

- **Blue block** = reading the saved assessment (free)
- **Green block** = generating a new one (one Claude call for the whole team)
- **Red block** = the failure paths

### Data pipeline - from the watch to the coach

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart LR
    w1["<b>Lead</b><br/>Pixel Watch, Fitbit<br/>until 2026-10-30"]
    w2["<b>Carlos</b><br/>Apple Watch<br/>on an iPhone"]
    w3["<b>Christopher</b><br/>WHOOP today<br/>(later)"]

    p1["<b>Smart Clothing App</b><br/>T-009 save day"]
    p2["<b>Smart Clothing App - iOS</b><br/>T-010 HealthKit<br/>+ the same save"]

    stats[("<b>DailyStats</b><br/>same shape for everyone")]
    dash["<b>Team AI assessment</b>"]

    w1 --> p1
    w2 -.-> p2
    w3 -.-> p2
    p1 --> stats
    p2 -.-> stats
    stats --> dash

    style w1 fill:#08427B,color:#fff,stroke:#073B6F
    style w2 fill:#08427B,color:#fff,stroke:#073B6F
    style w3 fill:#08427B,color:#fff,stroke:#073B6F,stroke-dasharray: 5 5
    style p1 fill:#438DD5,color:#fff,stroke:#3579B8
    style p2 fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style stats fill:#85BBF0,color:#000,stroke:#5D9FD6
    style dash fill:#438DD5,color:#fff,stroke:#3579B8,stroke-dasharray: 5 5
```

### Legend

- **Dark blue** = athletes; **dashed** = joins later
- **Blue** = writers and features we build; **dashed** = new in this ticket
- **Gray dashed** = a writer that is planned but not built yet (T-010)
- **Light blue** = the shared Firestore document
- **Dashed arrow** = not available yet

This is the main **risk** to show Dr. Jiang: a real *team* needs Carlos's iOS path (T-010) working, and the lead needs a new path after the Fitbit shutoff on 2026-10-30. Both save the same `DailyStats` document, so the dashboard doesn't change when the source does.

---

## The team table (what Claude actually reads)

One row per athlete per day, built from `DailyStats`. Labels only, no names. Missing values stay empty and are listed under data gaps.

| Athlete | Profile | Date | Sleep h | Deep min | REM min | Resting HR | RHR change | Cardio + peak min | Workouts | Steps |
|---|---|---|---|---|---|---|---|---|---|---|
| A | volleyball, 20-24, M, lifelong | 10-14 | 7.4 | 82 | 95 | 52 | -1 | 38 | Weights 55m | 9,800 |
| B | none, 30-34, M, recreational | 10-14 | 5.1 | 41 | 60 | 64 | +2 | 14 | Run 12m 1.0 mi | 6,200 |
| ... | | | | | | | | | | |

*(The numbers above are invented to show the shape; they are not real data.)*

System prompt rules (carried over from T-003's `coach.js`):
- Mention only what is in the table.
- Compare athletes to their **own** week first, then to the team.
- Treat missing data as missing, never as zero.
- Don't diagnose.
- Plain language for a coach.
- Keep it short.

---

## Cost model (to be measured, not guessed)

- **Per call:** input tokens ~ system prompt + (athletes x days x tokens per row); output ~ a few hundred tokens. P1 measures tokens per row with the token-counting endpoint. P4 measures real calls.
- **Per month:** cost per call x calls per team per month. Compare **one call per team per day** with **one per week**.
- **Compare with T-003:** individual feedback is one call per athlete per day, which for 50-60 athletes is 50-60 calls a day. A team assessment is **one call per team** no matter how many athletes, but each call is bigger. The PoC shows where the crossover is.
- **Reference point:** T-003's real phone calls used about 1,900-2,000 input and 120-130 output tokens for one athlete-day ([[T-003_AI_Feedback_PoC]], P5 inputs). The P6 slides estimated about $0.01 per call for one athlete; P4 recomputes with current prices from the `claude-api` skill.
- **Firestore:** a 7-day team read is athletes x 7 documents (for example 60 x 7 = 420 reads), plus 2-3 for the roster and cache. That is small next to the free tier's daily reads. **Writes** are the concern Carlos raised; they come from the app side and are sized in [[T-009_Save_Daily_Stats_To_Firestore]], not here.

---

## Scope by phase

### Phase 0 - Team data readiness (lead + Carlos; development waits for real data)
- **Accounts:** athlete accounts for the lead, Carlos and later Christopher, plus a **test coach** whose `authorizedAthletes` lists them (set by hand in the Firebase console or with an admin script; record how).
- **Writers:** the lead's days go in through [[T-009_Save_Daily_Stats_To_Firestore]] (before 2026-10-30). Carlos's days go in through the iOS app ([[T-010_iOS_Apple_Watch_AI_Feedback_PoC]]) with the same save code and schema. Christopher joins later, once a supported path (Health Connect or HealthKit) works for him.
- **Shared sessions:** the three athletes do the same activities in the same week (a 1-mile run, a hike, a weights session). Note the dates, so P4 can check whether the assessment tells them apart.
- **Real data only.** No fake or seed data is written to Firebase (the lead's decision, 2026-10-17); mixed real and fake data is the problem Carlos already hit with the old data. Development starts once at least one week of real `DailyStats` exists for the lead. Unit tests use small in-memory fixtures in the test files, never Firestore documents.
- **Anthropic key:** the senior design team creates **its own** key (the lead's isn't shared) and sets a monthly spend limit. It goes in Render's environment and their local `.env`, never in git.
- Write-up `T-012-P0_Team_Data_Readiness.md`.

### Phase 1 - Server: team days and the team table
- `server/ai/teamDays.cjs`: `loadTeamDays(db, coachUid, endDate)` reads `authorizedAthletes` (at most 20 athletes) and each athlete's `DailyStats` for 7 days, with a date-range query, not a full read. Reuse the bounded-read approach of `teamHeartRate.cjs`.
- `server/ai/teamTable.cjs`: `buildTeamTable(days, profiles)` returns the labels (A, B, C in roster order), the compact rows, `dataGaps` (for example "B: no sleep on 2 of 7 nights") and a `hasEnoughData` flag (at least 2 athletes with at least 3 days each).
- `GET /api/team/insights/preview` (coach only): returns the table **without** calling Claude, so the team can check the input and measure tokens.
- Tests with `node --test` on in-memory fixtures: labels, missing values, gaps, the 20-athlete cap, and a coach who isn't on the roster.
- Write-up `T-012-P1_Team_Table.md`.

### Phase 2 - Server: Claude team feedback
- Add `@anthropic-ai/sdk`. Choose the model and parameters with the `claude-api` skill (start from T-003's choice for comparability).
- `server/middleware/requireCoach.cjs`: Bearer token -> `verifyIdToken` -> `role === "coach"` -> sets `req.coachUid`. Written so SEC-1 can reuse it on every route.
- `server/ai/teamCoach.cjs`: `buildSystemPrompt()`, `buildUserMessage(table)`, `getTeamFeedback(client, table)`. JSON-schema output `{ headline, teamSignals[], athletesToCheckOn[{ label, reason }], focus[], dataGaps[] }`, parsed defensively like T-003's `parseInsight` / `recoverPartialInsight`.
- `server/ai/teamFeedbackStore.cjs`: get/save `Users/coachUid/TeamFeedback/weekEnd` with `{ result, labels, model, inputTokens, outputTokens, athletes, days, createdAt }`.
- **`TeamFeedback` is this team's to design (lead, 2026-10-21).** T-009 no longer reserves it: the path and fields above are a suggestion. Settle the final shape and its Firestore rule (no client writes; reads only by the owning coach) here, and add it to [[Firestore_Health_Schema]] when it's built.
- Routes:

  | Method | Path | Result |
  |--------|------|--------|
  | GET | `/api/team/insights/latest?weekEnd=` | Saved assessment or `null` |
  | POST | `/api/team/insights/generate` `{ weekEnd }` | New assessment, saved; errors `401`, `403`, `422 NOT_ENOUGH_DATA`, `429 DAILY_LIMIT`, `500 COACH_NOT_CONFIGURED`, `502 COACH_API_ERROR` |

- Labels are mapped back to names only in the response, never in what is sent to Anthropic.
- Daily limit: at most N generations per coach per day (start with 5), counted from the store.
- Tests with a fake Anthropic client: prompt has no names or uids, JSON parsing, the error codes, cache hit, limit.
- Write-up `T-012-P2_Claude_Team_Feedback.md`.

### Phase 3 - Web: Team AI assessment card
- `src/features/team-ai/api/teamInsightsApi.js`: `getLatest(weekEnd)` and `generate(weekEnd)` with `apiUrl()` and the Firebase ID token. This is the first page to send a token; follow Team Insights' `res.ok` pattern, but **show** errors instead of rendering empty (dashboard backlog).
- `src/features/team-ai/components/TeamAIAssessmentCard.jsx`: headline, team signals, "Check on" list with names, focus, data gaps, the week it covers and when it was generated. States: loading, nothing yet (Generate), result (Regenerate), not enough data, error with Retry, daily limit reached.
- Place it at the top of `src/pages/TeamInsights.jsx`, for the week ending on the page's selected end date (default: yesterday).
- A short note on the card: "AI-generated from the last 7 days of watch data. Check with the athlete before acting."
- Vitest + Testing Library tests for each state (`vitest-fetch-mock`).
- Write-up `T-012-P3_Team_AI_Card.md` with screenshots.

### Phase 4 - Evaluation and cost
- Generate the assessment on **real** data (the lead and Carlos, plus Christopher if he has joined) for at least two weeks, including the shared-session week.
- Check the output by hand: Is every claim supported by the table? Does it tell the athletes apart after the same run, hike and lift? Does "check on" pick the right person? Compare it with each athlete's own T-003 feedback for the same days.
- Cost table from the saved token counts: per call at 2-3 athletes, then projected to 20 and 50-60, for one call per team per **day** and per **week**, for two models. Put it next to T-003's per-athlete cost.
- Write-up `T-012-P4_Evaluation_And_Cost.md`.

### Phase 5 - Report to Dr. Jiang
- A short deck or doc: what was built, a real assessment (with consent), the cost table, what it missed, and the decisions for next semester. Those decisions are the automatic schedule, Boracle storage, the athlete consent wording, and who pays.
- Write-up `T-012-P5_Report.md`.

---

## Progress checklist

### Phase status

| Phase | Status | Branch / PR | Write-up |
|-------|--------|-------------|----------|
| P0 Team data readiness | Not started | — | — |
| P1 Server: team table | Not started | — | — |
| P2 Server: Claude team feedback | Not started | — | — |
| P3 Web: Team AI card | Not started | — | — |
| P4 Evaluation and cost | Not started | — | — |
| P5 Report to Dr. Jiang | Not started | — | — |

### P0
- [ ] Dr. Jiang approves the proposal (2026-10-20)
- [ ] Athlete accounts + test coach roster set up, and how it was done is recorded
- [ ] The lead's `DailyStats` are being written (T-009) before 2026-10-30
- [ ] Carlos's `DailyStats` are being written from the iOS app (T-010)
- [ ] Shared sessions done (run, hike, weights); dates recorded
- [ ] The team's own Anthropic key with a spend limit, in Render and local `.env`
- [ ] Write-up

### P1
- [ ] `teamDays.cjs` with bounded reads + tests
- [ ] `teamTable.cjs` (labels, rows, gaps, enough-data rule) + tests
- [ ] `GET /api/team/insights/preview`; tokens per row measured
- [ ] Write-up

### P2
- [ ] SDK installed; model chosen with the `claude-api` skill
- [ ] `requireCoach.cjs` + tests
- [ ] `teamCoach.cjs` + tests (no names or uids in the prompt)
- [ ] `teamFeedbackStore.cjs` + tests
- [ ] `latest` and `generate` routes with all error codes + tests
- [ ] Write-up

### P3
- [ ] `teamInsightsApi.js` with the ID token
- [ ] `TeamAIAssessmentCard` with every state + tests
- [ ] On Team Insights, deployed to Netlify + Render
- [ ] Screenshots; write-up

### P4
- [ ] Two weeks of real assessments
- [ ] Hand review (grounding, telling athletes apart, check-on accuracy)
- [ ] Cost table: 2-3 athletes measured, 20 and 50-60 projected, daily vs weekly, two models
- [ ] Write-up

### P5
- [ ] Report or deck for Dr. Jiang; write-up

---

## Testing convention

Follow the dashboard repo's own conventions (`Project/Testing.md` in the Coaching Dashboard vault):
- **Server:** `node --test` files in `server/tests/`, added to `npm run test:run`. Firestore and the Anthropic client are passed in as fakes, so no test makes a network call.
- **Web:** Vitest + Testing Library + `vitest-fetch-mock`.
- `npm run lint`, `npm run build` and `npm run test:run` pass before each merge.

## Out of scope

- The athlete's own Health page and own AI feedback on the dashboard ([[T-011_Dashboard_Athlete_Health_Page]]).
- The coach home page's real data (Carlos is staffing it, per Dr. Jiang 2026-10-13).
- Automatic daily or weekly generation and notifications (after the PoC).
- Raw heart-rate series, VO2 max and respiratory rate in the prompt.
- WHOOP integration.
- Moving storage to the Boracle platform.
- Full SEC-1 (auth on every API route) and SEC-2 (Firestore rules). This ticket only protects its own routes.

## Acceptance criteria

- [ ] A coach signed in to the deployed dashboard sees the Team AI assessment card on Team Insights. Generate returns a headline, team signals, athletes to check on (with names), focus items and data gaps for the last 7 days of their roster.
- [ ] Every claim in the assessment can be traced to the team table; missing data is reported as a gap, not treated as zero.
- [ ] Reopening the page shows the saved assessment with no new Claude call. Regenerate makes one new call and overwrites it.
- [ ] The prompt sent to Anthropic contains labels only: no names, emails or uids (checked by a test).
- [ ] The routes reject a missing or invalid token (401), a non-coach (403), and a coach asking about athletes outside their roster (403).
- [ ] The Anthropic key is only in server environment variables, with a spend limit; nothing secret is in the repo or the browser bundle.
- [ ] Every saved assessment records model, input tokens and output tokens. A cost table for 2-3 athletes (measured) and 50-60 (projected) exists.
- [ ] `npm run lint`, `npm run build` and `npm run test:run` pass.

## Open questions (for 2026-10-20)

1. Is a **team-level** AI assessment on Team Insights the right next step for the senior design AI group?
2. **Data:** the lead (Pixel Watch, then a new path after 2026-10-30) and Carlos (Apple Watch, T-010) record for the PoC. Is Christopher's data needed now or later?
3. **Firestore schema:** approve the shared daily-stats and feedback schema ([[T-009_Save_Daily_Stats_To_Firestore]]) as the contract both apps and the dashboard use until Boracle.
4. **Schedule:** on demand for the PoC, then daily or weekly automatic? (Dr. Jiang liked an automatic end-of-day summary for athletes.)
5. **Budget:** the senior design team owns its own Anthropic key. Who pays for it (lab, ARCS or Boracle), and what monthly limit?
6. **Consent:** does sending three volunteers' summarised data (labels only) to Anthropic need anything beyond their written OK for a PoC?

## Estimate

About 3-4 weeks for the senior design group **after** the saving tickets (T-009 and T-010's save) land and a week of real data has accumulated (T-009 saves every day from P3 on; there's no backfill); P4 then needs two more weeks of real data. The riskiest parts are **P0's data** (Carlos's iOS path and the lead's path after the Fitbit shutoff) and **auth** (the first token-checked routes in the dashboard API).

## Related Notes

- [[Tickets/README|Tickets]]
- [[T-003_AI_Feedback_PoC]]
- [[T-003-P6_Presentation_Walkthrough]]
- [[T-007_Save_AI_Feedback_To_Firestore]]
- [[T-009_Save_Daily_Stats_To_Firestore]]
- [[T-011_Dashboard_Athlete_Health_Page]]
- [[T-001_Android_Health_Connect]]
- [[T-010_iOS_Apple_Watch_AI_Feedback_PoC]]
