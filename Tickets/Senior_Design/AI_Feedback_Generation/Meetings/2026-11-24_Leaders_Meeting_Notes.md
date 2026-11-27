---
title: Team Leaders meeting, Nov 24 (AI feedback parts)
date: 2026-11-24
attendees: Dr. Jiang, Matthew, Carlos, Muhammad, Brandon, Toan and others
---

# Team Leaders meeting, Nov 24: the AI feedback parts

Only the parts about the AI feedback, the senior design team and Chris's data are here. Brandon's analytics team, the platform microservices and Carlos's middleman app are left out, except where they touch this work.

## What Matthew reported

- **Haley:**
  - She wrote the `CoachInsights` schema doc, which is merged.
  - Her save/read code is in PR #67, waiting on Matthew's review.
  - The schema has four field groups: identification, AI output, AI metadata (model, tokens) and data quality.
- **Kam:**
  - CI runs the server tests on every PR to `main`.
  - Next he tests Haley's module, then Henry's work.
- **Henry:** he does the generation and saving of the coach feedback after Haley's module.
- **Hannah + Haley:** they write the user stories for when feedback should be blocked, warned or generated.
- **Chris:**
  - Matthew meets him **Fri 11-27**.
  - He'll show Chris how the feedback works and share Matthew's and Carlos's real health data and feedback, without saying whose is whose, so Chris's opinion isn't biased.
  - The goal is to tune the feedback from his advice.
- **Real data:** Carlos downloaded about a month of his data through Health Connect, and Matthew records continuously. So two real people's data is in Firebase.

## What Dr. Jiang asked for

1. **Something that can be presented to users by the last class week (Dec 7-10).** Real data from the database. Show the insights for **different people**: Matthew's, Carlos's, and Chris's if possible.
2. **Evidence in the weekly updates:** a screenshot, a short demo video or a live demo, so the effect of the work is visible before a PR is merged.
3. **Document every design decision** and share it with the team, not just in the code. One short doc per feature: what was decided, and how it was built (1-2 pages at most).
4. **Chris's data:**
   - Check with Chris before anyone analyzes his data, and offer him updates on the results.
   - Matthew confirmed in the chat that Chris gave permission for the team to use it for research and testing.
   - Brandon will message Chris about what the analytics team does with it (Kyle).
5. **Thanksgiving:** there's no class Thu-Fri. The senior design class still meets Wed 11-25.

## Matthew's estimate for Dec 7

- The coach feedback generated and saved for real athletes.
- Probably also the rule for when feedback must not be generated.
- How much of Chris's advice gets in depends on Friday's meeting. Matthew updates the estimate at the next meeting.

## What came out of it

- The sprint: [[Sprint_2026-11-25_to_12-10]].
- New tickets: [[T-020_Coach_Prompt_Tuning_With_Chris]] (Haley) and [[T-021_Kam_AI_Feature_Tests]] (Kam).
- The decisions are in the decision log in [[README]].
