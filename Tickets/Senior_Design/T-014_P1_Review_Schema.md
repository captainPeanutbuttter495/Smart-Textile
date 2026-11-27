
## How the saved insight works

When a coach opens an athlete's page, Claude writes a summary of the athlete's last 7 days. Every summary costs money. Haley's document is the **saved copy** of that summary. The second time a coach opens the page, the saved copy loads for free.

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    coach["<b>Coach</b><br/>opens Athlete Info"]
    read["<b>Henry's route</b><br/>reads the last 7 days<br/>of DailyStats"]
    check["<b>Is there a saved insight<br/>built from the same days?</b><br/>compare with daysUsed"]
    reuse["<b>Show the saved insight</b><br/>no Claude call, free"]
    quality["<b>Is the data good enough?</b><br/>at least 4 of 7 usable days"]
    blocked["<b>Save a blocked result</b><br/>reasons only, no Claude call"]
    claude["<b>Claude API</b><br/>writes the summary, costs money"]
    save["<b>Haley's module</b><br/>saves the insight and<br/>the days it used"]

    coach --> read
    read --> check
    check -->|"same days, same save times"| reuse
    check -->|"no saved insight,<br/>or the days changed"| quality
    quality -->|"no"| blocked
    quality -->|"yes"| claude
    claude --> save
    blocked --> save

    style coach fill:#08427B,color:#fff,stroke:#073B6F
    style read fill:#438DD5,color:#fff,stroke:#3579B8
    style check fill:#438DD5,color:#fff,stroke:#3579B8
    style quality fill:#438DD5,color:#fff,stroke:#3579B8
    style reuse fill:#85BBF0,color:#000,stroke:#5D9FD6
    style blocked fill:#85BBF0,color:#000,stroke:#5D9FD6
    style save fill:#1168BD,color:#fff,stroke:#0E5CA4
    style claude fill:#999,color:#fff,stroke:#888
```

### Legend

- **Dark blue** = the coach
- **Blue** = Henry's route and its two checks (T-017)
- **Darker blue** = Haley's module (T-014)
- **Light blue** = the two outcomes that cost nothing
- **Gray** = Claude, the only step that costs money

### The four groups of fields in the document

| Group                    | Fields                                                   | In plain words                                               |
| ------------------------ | -------------------------------------------------------- | ------------------------------------------------------------ |
| Which week               | `windowStart`, `windowEnd`, `createdAt`, `schemaVersion` | The 7 days this summary covers, and when it was saved        |
| What Claude said         | `performanceSummary`, `keyInsights`, `needsAttention`    | The three parts of the coach card                            |
| Was the data good enough | `status`, `dataQuality`, `warnings`, `daysUsed`          | Whether Claude was called or refused, and which days went in |
| Cost                     | `model`, `inputTokens`, `outputTokens`                   | What the call cost                                           |

**`daysUsed` is the important one.** It's a receipt: "this summary was built from these days, and each day was last saved at this time." Henry's route compares the receipt with what's in Firestore now. A match means reuse; a difference means the data changed, so ask Claude again.

---

## Glossary

| Word | Meaning |
|------|---------|
| Schema | The agreed list of fields in a saved document, with their types |
| Window | The 7 days the summary covers, ending yesterday |
| `windowEnd` | The last day of the window. It's also the document's name, for example `2026-11-15` |
| `DailyStats` | One saved day of an athlete's watch data, written by the phone app |
| `syncedAt` | When the phone app last saved that day |
| `daysUsed` | The list of days, with each one's `syncedAt`, that a summary was built from |
| Cache | A saved answer that is reused instead of being worked out again |
| Blocked | The data wasn't good enough, so Claude was not called and the coach sees the reasons |
| Schema doc (P1) | Haley's design, in words. This is what's being reviewed |
| Module (P2) | The code that saves and reads the document. Haley writes it next |
| Route | Henry's server code that the page calls. It uses Haley's module |

---

## The four fixes

### 1. Save the day's `syncedAt` as text, not as a Firestore timestamp

- **What:** in `daysUsed`, each day's `syncedAt` should be an ISO text string, like `"2026-11-15T08:00:00.000Z"`.
- **Why it matters:** Henry's `dailyStats.js` (already on his branch `dashboard-henry-locke`) hands the save time over as text. Hers stores a Firestore timestamp. Comparing those two kinds of value never matches, so the saved summary would never be reused and every page open would pay for a new call.
- **Say to Haley:** "Store `syncedAt` as the same text Henry's `dailyStats` gives you. It also keeps the field working if the days come from Postgres later."

### 2. Use the names from Henry's ticket for the data check

Henry hasn't written his data check yet . His ticket already fixes what it returns: `checkCoachData(days, { today })` → `{ ok, level, usableDays, totalDays, reasons, warnings }`, with `level` being `"ok"`, `"warn"` or `"block"`. Copy those names, and Henry builds P3 to the same spec later. 

- **What:**
  - Add `reasons` (string[]): why the insight was blocked. Use `[]` when it was generated. In example 4.2, the "Only 2 of the last 7 days" sentence moves from `warnings` to `reasons`.
  - Keep `warnings` (string[]) for an insight that was generated with something missing. Use `[]` when there are none.
  - Add `usableDays` and `totalDays` (numbers), so the card can show "2 of 7 days" without reading it out of a sentence.
  - Replace `dataQuality` with `level` (`"ok"`, `"warn"` or `"block"`), copied straight from the check. "partial" was never defined, and "insufficient" repeated `status: "blocked"`. Keep `status`, because her null rules depend on it.
- **Why it matters:** if the field names differ, one side has to translate, and that's where mistakes happen.

### 3. Say what happens when Claude fails

- **What:** add this to section 3 of her doc (or as a short section 3b):
  > If the Claude call fails (error or timeout), or its reply isn't valid JSON in the section 6 format, nothing is saved: `saveCoachInsight` is not called, any saved insight for that window is left as it is, and the coach sees an error. `status` is only ever `"generated"` or `"blocked"`, so there is no failed status. The next page open tries again.
- **Why it matters:** `status` has only two values. Without this line, someone might invent a third value later, or save a half-made insight.

### 4. Say there's no regenerate counter in the first version

- **What:** add this to section 8 of the doc:
  > v1 has no `regeneratedCount`. Coaches have no Regenerate button in v1, so a new Claude call happens only when the section 8 check finds that the window's days or their `syncedAt` values changed. If Regenerate is added later, add `regeneratedCount` (number, starting at 0) then.
- **Why it matters:** the ticket asked her to decide this, and the doc doesn't mention it.
