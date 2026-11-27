# Standup script: next-steps slides (14 to 17)

What to say for the four new slides in the weekly update deck: Haley, Kam, Henry, and AI feedback over a week, month and year. Read the **Say** lines out loud. Everything else is background, in case someone asks.

---

## Slide 14: Next steps for Haley (CoachInsights)

**Opening.** "Haley, your schema is approved with four changes to the doc. Once they're in, start P2 and write the code."

Background: her doc saves the coach's AI summary of an athlete's last 7 days, so a coach who reopens the page doesn't pay for a new Claude call. The changes are all to the doc; there's no code yet.

**Row 1: syncedAt as ISO text**
- **Say:** "In `daysUsed`, store each day's `syncedAt` as ISO text, like `"2026-11-15T08:00:00.000Z"`, not as a Firestore timestamp. Henry's DailyStats reader already hands it over as text. A timestamp never equals text, so the saved insight would never be reused, and every page open would pay for a new call."

**Row 2: Match the data-check names**
- **Say:** "Use the names from Henry's ticket for the data check, so nobody has to translate. Add `reasons` for why an insight was blocked. Keep `warnings` for gaps in an insight that was generated anyway. Add `usableDays` and `totalDays` so the card can show '2 of 7 days'. And replace `dataQuality` with `level`: ok, warn or block."
- If she asks why: "partial" was never defined, and "insufficient" meant the same as `status: "blocked"`. Keep `status`; her null rules depend on it.
- If she asks whether she needs to meet Henry: no. His check isn't written yet, and his ticket already fixes the names.

**Row 3: Claude fails, nothing is saved**
- **Say:** "Your doc covers the two good outcomes, generated and blocked. Add one sentence for the bad one: if Claude fails, or its reply comes back in the wrong shape, nothing is saved and the coach sees an error. That way nobody adds a third status later."
- Where it goes: section 3 of her doc.

**Row 4: No regenerate counter**
- **Say:** "The ticket asked whether you need a `regeneratedCount` like the athlete feedback has. You don't, because coaches have no Regenerate button in v1. Just write that down, so it's clear you decided it rather than forgot it."
- Where it goes: section 8 of her doc.

**Row 5: Then code P2**
- **Say:** "Then P2: `coachInsights.js` saves and reads the insight. Register it in `dependencies.js`, on Firebase in both data modes, and branch from `main`."

**Under the table**
- **Say:** "Fixes 1 and 2 change fields. Fixes 3 and 4 are decisions written down. Henry's AI card waits on your P2, so you're on the critical path."

---

## Slide 15: Next steps for Kam (tests and CI)

**Opening.** "Kam, two tracks. The CI pipeline can start today. Haley's schema tests get written from her doc now and coded once her module exists."

Background: CI means GitHub runs the tests on every pull request and shows a green check or a red X. The dashboard repo has no CI yet: there's no `.github/workflows` folder.

**Left column: CI pipeline (start now)**

1. **Add the workflow.**
   - **Say:** "Add `.github/workflows/ci.yml`. It runs on every pull request and every push to `main`, on Ubuntu with Node 22: `npm ci`, then `npm run test:backend`."
   - Background: `test:backend` is already in `package.json` on `main`. It runs everything in `server/tests/`, so he doesn't need to add a script.
2. **Prove it works.**
   - **Say:** "On a clean copy of `main`, all 108 server tests pass with no Firebase credentials, so CI needs no secrets. Get the green check, then push a broken test once, screenshot the red X, and revert it."
3. **Make it the rule.**
   - **Say:** "After the first green run, the repo admin turns on branch protection, so a red pull request can't merge into `main`. Lint waits for now: `main` has 674 lint problems, and adding lint would make every PR red."

**Right column: Haley's schema tests**

1. **Write the cases from her doc.**
   - **Say:** "Her code doesn't exist yet, so write the test cases from her doc now. A generated insight and a blocked one each build every field. Missing values are `null`, never 0. An empty `needsAttention` stays an empty list."
2. **Cover the four fixes.**
   - **Say:** "It should fail when `syncedAt` isn't text, when `level` isn't ok, warn or block, or when a generated insight is missing a section."
3. **Code them after her P2.**
   - **Say:** "When her P2 merges, put them in `server/tests/coachInsights.test.cjs` with a fake Firestore, the same style as `firestore.repositories.test.cjs`. Saving the same week again replaces the old one, and reading one that doesn't exist returns `null`. CI picks them up automatically."

**Footer**
- **Say:** "First milestone: a green CI check on your PR, running all 108 tests."

If he asks:
- **"Do I follow my T-015 ticket?"** Yes, with three updates. Branch from `main` (Carlos's PR #52 is merged). Use `test:backend` instead of adding `test:server`. There are 108 tests now, not 103.

---

## Slide 16: Next steps for Henry (Athlete Info data)

**Opening.** "Henry, you've already started: your branch has the DailyStats reader and the athletes route. That's your P1. It's close, it just needs three fixes before it becomes one small pull request to `main`."

Background: branch `dashboard-henry-locke`, last commit 2026-11-09. P1 is the server endpoint the Athlete Info page will call to get an athlete's saved days.

**Row 1: Finish the route**
- **Say:** "Your route checks the coach's access and then stops. It never sends anything back, so the page would wait forever. Finish it so it checks that `from` and `to` are real dates in the right order, refuses more than 31 days, never returns today, and responds with `{ days }` from `dailyStats.listRange`."
- Background: `server/modules/athletes/routes.js`, where his comment says `// Need to implement the date time code`.

**Row 2: Fix the date query**
- **Say:** "In `dailyStats.js`, `"__name__".documentId()` crashes on the first request, because a plain string doesn't have that function. Filter on the `date` field instead. It's always the same as the document name."
- The fix: `.where("date", ">=", from).where("date", "<=", to).orderBy("date")`

**Row 3: Trim the PR**
- **Say:** "Take out what isn't part of this work: the two new libraries in `package.json`, the lock file, the `.gitignore` edit and the dev script. The lock file alone is about 3,000 lines, and your real code is under 100."
- Background: the 5 files to keep are the Firebase reader, the Postgres 503 stub, `dependencies.js`, `routes.js` and `app.js`.

**Row 4: Then P2 and P3**
- **Say:** "Next, P2 puts Athlete Info on real data, and P3 is `checkCoachData`, the check that decides if there's enough data to call Claude. Use the names in your ticket; Haley's schema now uses the same ones."

**Row 5: AI card (P4)**
- **Say:** "Your AI card waits until Haley's P2 is merged. Your prompt returns exactly her 'Claude reply format'. If Claude fails, save nothing and show an error."

**Under the table**
- **Say:** "The goal is a 5-file PR under 100 lines: real days in Firebase mode, and a 503 in Postgres mode, which is expected for now. Your reader already returns `syncedAt` as text, which is what Haley's schema now stores, so nothing changes for you."

If he asks:
- **"Does lint have to pass?"** Not the whole repo, which has 674 problems. Just don't add new ones in your files.
- **"Which branch do I open the PR against?"** `main`.
- **"How do I test it?"** Run the API in Firebase mode and call the URL for an athlete who has DailyStats, for the 7 days ending yesterday.
- **"An extra Claude call happened that I didn't expect."** Known and accepted for now: when an athlete reopens an old day in the app, the app saves it again, so the saved insight looks out of date.

---

## Slide 17: AI feedback over a week, month and year

**Opening.** "This comes from our November 10 meeting with Dr. Jiang. She wants to see what Claude's feedback looks like over a week, a month and a year. Her main point was to measure the data before we decide what to store."

**Left column: get and measure the data**

1. **Get longer data.**
   - **Say:** "I haven't collected long-range data myself, so I reached out to Chris, who tracks his health metrics in depth. Dr. Jiang and Brandon will be cc'd on those emails. Patrick's summer dataset is the other source."
2. **Measure the size.**
   - **Say:** "First we find out how much data each type makes per day, from Patrick's CSVs. Heart rate there is about one reading every 5 seconds."
3. **Time the summaries.**
   - **Say:** "Then we time how long the 5-minute summaries take for a week and for a year. If a year is still fast, we compute them when we need them instead of storing them."

**Right column: feedback over longer windows**

1. **Start from the week.**
   - **Say:** "The coach card is already a weekly summary, Haley's and Henry's work, so the week is our starting point."
2. **Try a month and a year.**
   - **Say:** "For a month or a year, Claude gets daily summaries, not raw readings, so the cost stays low. Then we compare what it says at each length."
3. **Missing-data cases.**
   - **Say:** "Haley and Henry write user stories for missing data: the watch was off, charging, swimming, or no sleep was recorded. Each story says whether feedback is blocked, and they go into the spec."
   - Assign this explicitly. It isn't in either ticket yet.

**Footer**
- **Say:** "Five minutes isn't the standard yet. We'll research the right interval for each data type; some may need 1-minute summaries."

---

## Related Notes

- [[T-014_Coach_AI_Insights_Schema]]
- [[T-014_P1_Review_Schema]]
- [[T-014_Standup_Brief_Haley_Schema]]
- [[T-015_Dashboard_CI_Pipeline]]
- [[T-017_Coach_Athlete_Info_Real_Data_And_AI_Card]]
