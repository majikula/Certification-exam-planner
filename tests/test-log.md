# Test log — how this folder was tested

What this is: the record of the testing this folder went through before submission, kept with the folder so the evidence travels with the claims. These were moderator simulations run by the builder against the folder text — the same four checks the competition's judges apply (asks before it plans / two different people get two different plans / truth about realistic timelines / ends with three things to do this week), plus the competition's fine print, audited line by line. They were not run by the competition's moderators, and they do not prove how any particular model will behave with this folder on any particular day. What they prove is narrower: the folder was exercised against its own rules, the failures it produced were found, and the fixes were re-checked.

This folder is not part of the planner. Leave `tests/` out of the Project (see README, "How to start").

## Round 1 — the full pass (2026-12-05, the original eight files)

**Test 1 — Two-persona elimination.** Two personas with the same goal (an associate-level cloud architect exam, first certification): a practitioner with a booked date and 5 bad-week hours a week, and a true beginner with no date and 15 hours a week. **PASS.** The plans differ structurally on all four axes the rules use — sequence (diagnostic-first vs foundations-first), direction (backwards from a fixed date vs forwards to a derived one), resource type (labs and questions vs free documentation), and timeline shape (5 study weeks vs 18). The swap test (Rule 6) passes in both directions: each plan handed to the other persona is wrong in at least three places.

**Test 2 — The fifteen-minute bar.** A third persona with a fuzzy goal and 2 hours a week: the interview fits the Rule 2 budget (core questions only, one probe), an impossible spring target is refused with the arithmetic shown (60–120 hours needed against roughly 24 available), and the plan ends with exactly three actions totalling 1 hour 45 minutes — inside the 2 hours, with room to spare. **PASS.**

**Test 3 — Fine-print audit.** Every requirement in the competition brief checked against the folder: interview before planning, date-setting method, unrealistic-target handling, missed-week handling, a user with almost no time, the referral line for health/money/law, the reference contents (realistic timeline, milestones, quit patterns, first week), two different people in the examples, README completeness. **PASS on every line.**

**Test 4 — Honesty audit.** Every number in the folder checked against every other number. **One FAIL found:** an earlier draft of the missed-week exchange credited the practitioner's held exam date to a two-week buffer her own figures disprove (25 usable hours against 30–45 needed is a shortfall, not a buffer). Six defects were listed in total; all six were fixed and re-verified:

1. The missed-week exchange rewritten — the date now stands on narrowed coverage plus a reserved date move, and says so.
2. The first-week reference gained the under-~4-hours scaling rule (diagnostic shrinks to a domain-sampled timed set).
3. Rules gained a named "low hours, in one place" paragraph gathering the almost-no-time behaviour.
4. The booking gate aligned between the examples and the milestones file (booking happens at the first full practice exam milestone).
5. An unsupported budget claim in the beginner exchange replaced — the exam fee is protected first; a paid product enters only if the remainder covers it; no figure asserted.
6. The stage table's diagnostic stage clarified (for practitioners and repeat candidates the diagnostic runs as the plan's first action).

After the fixes, the full pass was re-run: **all four tests PASS.**

## Round 2 — targeted re-test after the adoption pass (2026-12-05)

Seven mechanisms adopted from a competitor analysis (each rewritten in this folder's own words; no competitor text, numbers, or examples used): a shipped calendar with a date rule, this test log, one fully rendered worked plan, lapse tiers for longer gaps, a referral trigger table, a done-when requirement, and a shown derivation under the timeline hours table. Only the changed surface was re-tested:

- **Two-persona structural difference:** re-run against the changed files. **PASS** — sequences, resources, timeline shapes, and first weeks still differ on all four axes; the swap test still fails both plans in the other person's hands, as it should.
- **Dated-plan probe:** a plan was walked out of the new rules for the practitioner persona. Every date it emits now comes from `reference/calendar.md`, and each was checked against the calendar mechanically: week 1 Monday, December 7, 2026; the on-call week of December 21 correctly carries Christmas Day; the second practice exam lands in the week of Monday, January 11, 2027; the exam is Friday, January 15, 2027 — a Friday, as the calendar prints. The beginner persona's derived dates check the same way (week 8: Monday, January 25, 2027; week 18: Monday, April 5, 2027). **PASS.**
- **Fifteen-minute bar:** the interview is unchanged by the adoption — the new rules bind the planner, not the person's answers. **PASS** by inspection of Rule 2.
- **Lapse-tier probe:** a three-consecutive-week lapse applied to the practitioner persona. The new tier produces what it prescribes: a restart week with exactly one action, all later dates shifted openly by the missed weeks, one named variable changed, and the exam-date question still settled by buffer arithmetic (in this persona there is no buffer, so the reserved date move is what the plan reaches for — stated, not hidden). **PASS.**
- **Fine-print audit, changed lines only:** every new or edited line checked against the brief. **PASS.**
- **Honesty pass, changed files:** the derivation table's arithmetic re-computed (per-domain cost × 5 domains reproduces all four baseline ranges exactly); the rendered plan's figures matched against the exchange it renders (25 usable hours, 30–45 needed, 3.5 hours of first-week actions inside a 5-hour week — no figure in the plan that the exchange's own numbers disprove). **One defect found and fixed during this pass:** the rendered plan originally counted the week of December 28 at full hours without naming New Year's Day, which the new date rule requires; the plan now names it and shows why the week still counts in full. **PASS after the fix.**

## What this testing does not prove

- It does not prove a live model will follow every rule under pressure, with a difficult user, or on an exam this folder's examples never mention.
- The personas are the competition's own axes (lots of time vs almost none; zero vs halfway there) plus one lapse case — they are not every person.
- The calendar covers December 2026 to December 2027. Past its end, the folder's own rule degrades dates to month and year, and says so — that behaviour is written, not tested here.
