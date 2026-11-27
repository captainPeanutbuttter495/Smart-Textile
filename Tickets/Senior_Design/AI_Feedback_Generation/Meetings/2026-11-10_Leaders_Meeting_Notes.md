---
title: "2026-11-10 Leaders Meeting: AI feedback notes"
date: 2026-11-10
participants: Matthew, Carlos, Dr. Jiang (plus Toan, Brandon, Kamal, Muhammad)
---

# 2026-11-10 Leaders Meeting: AI feedback notes

The full transcript is in [[2026-11-10_Leaders_Meeting_Transcript]]. These notes cover only the parts about **when AI feedback should be generated**, plus the data-size discussion that came with it.

## The problem Matthew raised

- If the watch wasn't worn for part of the day (charging, swimming, studying with it off), when is a day still good enough to generate feedback?
- Sleep matters most: recovery advice depends on it. A 2-hour daytime gap may be fine if sleep and workouts were recorded.
- If sleep data is insufficient, the watch wasn't worn, or the athlete was barely active, feedback might need to be disabled.

## What Dr. Jiang asked for

1. **List the possibilities.** Write down the real-world cases where data will be missing, and how the system should handle each one.
2. **Write them as user stories and scenarios**, including how the system presents each case, thinking about real use of the app.
3. **Put them in the specification** as the "unexpected cases" the system has to deal with.
4. **Hand it to the team:** Matthew can ask Haley (and Henry) to help write these.

## Other ideas and decisions

- **Tell Claude about missing data (Dr. Jiang's idea).** When a day looks missing, tell the AI, so it can leave that day out or normalize it from the days around it.
  - **Matthew's concern:** a longer prompt means more tokens and more cost. He prefers to detect missing data in code before calling Claude.
- **The 5-minute summaries are not a standard yet.**
  - Dr. Jiang: research which interval fits each data type. Heart rate might use 5 minutes; other data may need 1 minute.
  - Use Patrick's dataset to measure how much data each type generates.
  - Time how long preprocessing takes for a week and for a year. If a year is still fast, do it in the app rather than storing summaries.
  - Carlos: 5-minute summaries keep the Claude input, and so the cost, under control.
  - **Status:** left out of T-019 and not ticketed yet.
- **Sleep quality.** Matthew wants to learn what makes "good sleep" (total minutes, REM and deep sleep) from Brandon or the AI team, so that "insufficient sleep data" can be defined.
- **Chris's long-term data.** Matthew is asking Chris for months of health data. Dr. Jiang asked to be cc'd, along with Brandon, on that email.

## What came out of it

- [[T-019_Coach_AI_Guardrail_User_Stories]]: Hannah and Haley write the coach-card stories (created 2026-11-23).
- The athlete-side cases stay with Matthew in [[T-016_Watch_Wear_Check_Before_Feedback]].
