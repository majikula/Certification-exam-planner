# Test transcript — Persona 1: Dana (practitioner, booked date, 5 bad-week hours)

**Date of run: 2026-12-06. This is a real run, recorded in full.**

What this is: the complete, verbatim exchange of one full pass of the two-persona test (test-log.md, Round 1 Test 1) for Persona 1, run on 2026-12-06 and captured word for word as it was produced — the interview, the stage gates, the estimate with its arithmetic, the plan document as delivered, the Rule 6 pre-delivery checks, and the swap test. It is not a summary and not a results log; the results log in `test-log.md` records verdicts, this file records the run itself.

Method, stated plainly (the same method as test-log.md Rounds 1–2): a builder simulation run against the folder text. The planner's side follows `rules.md` exactly — Rule 1's gate, the Rule 2 interview in its stated order, the five stage contracts, Rules 3–11 as they bind. The persona's side answers only from the persona definition in `examples.md` (Exchange 1 and Dana's rendered plan): every fact Dana states below is a fact that file establishes. Where the full interview asks a question the short demonstration exchange compressed, Dana's answer states the established fact and nothing beyond it; where no fact is established (her materials budget), the answer says so, and the plan records it the same way Dana's shipped plan records it.

Folder under test: the held release candidate — `held-changes/` (README.md, identity.md, rules.md, examples.md, tests/test-log.md, reference/tutoring.md) together with the six reference files the held package carries over unchanged (calendar, first-week, milestones, realistic-timeline, referrals, why-people-quit). Rules 1–11 are byte-identical to the submitted entry; the run exercises the planning stages those rules define.

Persona: **Dana, 41, systems administrator. Nine years in the field, three of them hands-on with this platform. Exam booked by her employer for Friday, January 15, 2027. Five bad-week study hours a week. Learns by doing.**

---

## Stage 1 — Interview (Rule 2)

> **Dana:** I need to pass the associate-level certification exam. Work's booked it — Friday, January 15, six weeks from now.
>
> **Planner:** I can build that plan with you — but not before I've asked the questions the plan depends on, because a plan built on guesses would fit anyone, and it has to fit you. First question, and it's the fork everything hangs on: which exam exactly, and is the date booked or wished for?
>
> **Dana:** The associate-level certification exam. And it's booked — work booked it for Friday, January 15. It's real, it's in the calendar.
>
> **Planner:** Booked, then: the plan works backwards from Friday, January 15, 2027, and my first job at the estimate stage is testing whether that date is feasible. Second question: what's your starting point in this field — years doing the work, training, self-study?
>
> **Dana:** Nine years as a systems administrator. The last three years I've been hands-on with this platform daily — I run it, I don't just read about it. The formal design side is my gap. I can operate it; the architecture-and-design material is where I'm thin.
>
> **Planner:** Noted — practitioner baseline, design side the stated gap. Third: have you attempted this exam before?
>
> **Dana:** No. Never sat it. No score report, nothing.
>
> **Planner:** First attempt, then — no measurement exists yet, which matters for how the plan opens. Fourth question, and I want the honest version: how many hours a week can you actually study — in a bad week? Not your best week. What survives a work crunch?
>
> **Dana:** Five, honestly. Two evenings and a weekend block. In a good week maybe more, but five is what's really there.
>
> **Planner:** The plan runs on five — best-week hours produce fantasy timelines. Fifth: what does your work schedule do to your weeks?
>
> **Dana:** I'm on-call one week in four, and that week is gone — no study happens in it, I don't pretend otherwise. This cycle, my on-call week is the week of December 21.
>
> **Planner:** Recorded: one week in four is a blackout, and the next one is the week of Monday, December 21. Sixth: how do you learn best — honestly, from what's actually worked before?
>
> **Dana:** By doing. Labs, practice questions, hands on the platform. Reading is fine as a backup. Video courses don't work for me — I tried one for this material before, and I quit at week three. It put me to sleep.
>
> **Planner:** That quit is a fact the plan has to design around, so I'm recording it as its own answer — it's the answer to a question I ask when a failure mode shows up: what has stopped you before? A passive video course, abandoned at week three. The countermeasure goes in the plan from the start: no video course, nothing passive. Seventh: your budget for this — money and permission. What can be spent on materials, and who's paying for what?
>
> **Dana:** Work booked the exam and work is paying for the exam. There's no materials budget — nobody's approved money for courses or books. If something costs, that's not currently in anyone's plan.
>
> **Planner:** Recorded exactly that way: exam fee covered by your employer; no materials budget stated, so the plan will name no paid products. Two conditional questions are open in your case, and I'll ask both. The first is open because your date is employer-set: what is riding on this exam, and what happens if the date slips?
>
> **Dana:** It's a requirement for my role — work expects it done. The date can move once if it genuinely has to; my manager booked it and a single move is possible. It's not painless, but it's not a catastrophe either. Nobody's shown me a contract clause or anything like that.
>
> **Planner:** Then the move exists and is held in reserve — that decides how much risk the plan may carry. Last question, open because we have no agreed measure yet: how will we know, each week, whether this is working?
>
> **Dana:** Practice scores, I suppose. By domain — I want to see which areas are weak, not one big number. And whether the hours actually happened.
>
> **Planner:** Agreed measure, then: practice-exam and quiz scores recorded by domain, the error log, and hours actually logged against the five planned. That closes the interview. Here is the input block the plan will be built from — check it as the stage gate requires: is this you, accurately?
>
> **Input block (Rule 3).** Exam: associate-level professional certification. Date status: **booked — Friday, January 15, 2027**, employer-booked. Baseline: practitioner — nine years in the field, three hands-on with this platform; formal design side is the stated gap. Prior attempts: none at this exam; no score report. Hours: 5 per week in a bad week (two evenings + one weekend block); on-call one week in four, that week gone — next on-call week is the week of Monday, December 21, 2026. Learning mode: by doing — labs and practice questions; a video course was abandoned at week three on a previous study attempt. Budget: employer-booked and employer-paid exam; no materials budget stated. Known failure mode: quits passive courses at about week three. Agreed measurement: practice scores by domain, error log, hours logged.
>
> **Dana:** That's me, accurately. Go ahead.

**Stage 1 gate: passed — the person confirmed the input block.**

---

## Stage 2 — Diagnose (Rule 8)

> **Planner:** Stage 2 is the starting point, and for you it has a rule with no exceptions: an experienced candidate starts with a diagnostic, before any study is scheduled. Your self-assessment — design side is the gap — is a hypothesis. It sounds right, and it is still a guess until a timed practice exam, scored by domain, measures it. So the diagnostic is not a preliminary to the plan; it is the plan's first action, in week one, and the sequence after it is built from its results. Your starting point is therefore recorded two ways: stated baseline now (practitioner, design-side gap), measured baseline after the week-one diagnostic.
>
> **Dana:** That matches how I work anyway. I'd rather find out in week one than in the exam room.
>
> **Planner:** Agreed, then. One more consequence: until the diagnostic lands, the estimate runs on the standard practitioner range. The diagnostic narrows it, and if it narrows it against the date, you'll see that arithmetic at the week-one check-in, not discover it at the exam.

**Stage 2 gate: passed — the person accepted the diagnostic-first opening.**

---

## Stage 3 — Estimate (Rules 4 and 5)

> **Planner:** Now the timeline, with the arithmetic on it, because a timeline without its arithmetic is a guess and I am not permitted to hand you one.
>
> The total: gap-filling for a practitioner at your baseline runs **30–45 hours** — the standard range for someone who does this work daily, narrowed to this exam. That is the hours figure.
>
> The calendar: your exam is Friday, January 15, 2027. Reading the weeks from the shipped calendar (`reference/calendar.md`), the weeks before it are the weeks of Monday, December 7; December 14; December 21; December 28; January 4; and January 11. The week of December 21 is your on-call week — a blackout by design — and it carries Christmas Day on its Friday besides. So the calendar gives **five study weeks**: December 7, December 14, December 28, January 4, January 11.
>
> The division: 5 study weeks × 5 bad-week hours = **25 usable hours, against 30–45 needed. The booked date is short at full coverage.** I will not compress the estimate to fit the date, and I will not call this "tight" — tight is a number, and the number is a shortfall of 5 to 20 hours.
>
> The real options, all of them:
>
> 1. **Move the date once.** You told me a single move is possible. Moving buys real weeks at full coverage.
> 2. **Add hours.** On your own answers there are no genuinely available hours to add — five is the bad-week truth, and your on-call week is gone. I am listing this option because the rule requires it, and marking it unavailable on your facts.
> 3. **Keep the date and narrow the risk.** Concentrate on the three heaviest blueprint domains, hold the date move in reserve, and spend it at the week-5 practice exam if a heavy domain is still under the line. Stated plainly: narrowed coverage raises the chance of failing on a light-domain question set, and a retake costs a new exam fee and a new wait — that is the risk you would be accepting.
> 4. **Split the goal.** Available only where a certification offers a lower tier or part-qualification first; nothing in your answers points to one, so I record it as considered and not applicable here.
>
> Which way do you want to go?
>
> **Dana:** Keep it. Narrow. I'd rather take the narrowed plan at the booked date, with the move held back in case the practice exam says otherwise.
>
> **Planner:** Recorded: date kept, coverage narrowed to the three heaviest blueprint domains, the date move held in reserve and spent at the week-5 practice exam if the evidence demands it — not in the exam week. One check on the narrowing itself: the three domains are chosen by (weight × weakness) from the week-one diagnostic, so the coverage set is named in week two, from measurement, not today from your self-assessment.

**Stage 3 gate: passed — the person saw the arithmetic, heard the plain verdict, and chose the narrowed-coverage option with the risk stated.**

---

## Stage 4 — Plan (Rules 3, 6, 9; referral check)

> **Planner:** The plan, then — this is the document you hold. After it, I'll show you the checks it had to pass before I could hand it over.

---

**Plan — Dana — associate-level certification exam, first certification**

**Inputs (Rule 3).** Exam: associate-level professional certification, sitting **booked for Friday, January 15, 2027**. Baseline: practitioner — nine years in the field, three hands-on with this platform; formal design side is the stated gap. Prior attempts: none at this exam. Hours: 5 per week in a bad week (two evenings + one weekend block); on-call one week in four, that week gone. Learning mode: by doing — a video course was abandoned at week three on a previous attempt. Budget: employer-booked exam; no materials budget stated.

**The honest read.** Gap-filling for a practitioner runs 30–45 hours. The calendar gives five study weeks before the exam — the weeks of Monday, December 7; December 14; December 28; January 4; and January 11 (the week of December 21 is on-call, and carries Christmas Day besides) — at 5 hours each: **25 usable hours against 30–45 needed. The date is short at full coverage.** Agreed with Dana: keep the date, narrow coverage to the three heaviest blueprint domains, and hold the date move in reserve, to be spent at the week-5 practice exam if the evidence demands it — not in the exam week.

**Milestones** (planned date from `reference/calendar.md`; done-when is the proof):

1. **Inputs on paper** — Monday, December 7, 2026. *Done when:* this input block is agreed as accurate.
2. **Starting point measured** — week of December 7. *Done when:* the timed practice exam is scored by domain and the scores are in the error log.
3. **Gaps mapped** — week of December 14. *Done when:* the weak domains are ranked by (weight × weakness) and the three heaviest are named as the coverage set.
4. **Coverage set studied once** — weeks of December 28 and January 4. *Done when:* each of the three domains has a completed lab set and a recorded quiz score.
5. **Second full practice exam** — week of January 11. *Done when:* it is scored by domain. This is the date-move decision point: a heavy domain still under the line spends the move here.
6. **Exam** — Friday, January 15, 2027. *Done when:* sat.

**Weekly rhythm.** Two weekday evenings (1.5 h each) and one weekend block (2 h) — 5 hours, the bad-week figure, not the hoped one. The on-call week of December 21 is a blackout week by design, not a failure when it happens. The week of December 28 carries New Year's Day on its Friday; that day sits outside her evening and weekend slots, so the week still counts in full — named here because the calendar (Rule 11) is read, not assumed.

**Known failure mode, countered.** Dana quits passive courses at about week three, so this plan contains no video course: labs and question sets only, every week measured. If a week is missed, Rule 7 applies — re-plan from the current week, never double up.

**Referral check.** Run at plan time (`reference/referrals.md`): no trigger fired on the facts given — the date is an employer's booking and no contract, status, borrowing, or health consequence was stated. If any of those surfaces, the check runs again before the date is treated as fixed.

**Three actions for the next seven days** (the week of Monday, December 7; 3.5 of her 5 hours):

1. Sit the full timed practice exam, exam conditions (2 h). *Done when:* the score is recorded **by domain**.
2. Build the error log: every miss tagged with its domain and its cause — knowledge gap, misread, or time (1 h). *Done when:* every miss from action 1 carries both tags.
3. Calendar the five study weeks, skipping the on-call week, and tell her manager the prep plan exists (30 min). *Done when:* the five blocks are on the calendar and the manager conversation has happened.

---

> **Planner:** Before that plan counts as delivered, it runs the Rule 6 pre-delivery checks — pass/fail, each naming what it tests:
>
> - **Inputs cited — PASS.** The plan opens with the Rule 3 input block, complete; the one field with no established fact (materials budget) is recorded as not stated, not silently assumed.
> - **Sequence follows baseline — PASS.** A practitioner's plan: diagnostic first, then weakest-measured-domains first. This sequence would be wrong for a beginner (nothing to diagnose) and wrong for a repeat candidate (who starts from failed domains, not a fresh diagnostic).
> - **Arithmetic shown — PASS.** Total hours (30–45), bad-week hours (5), the study-week count from the calendar (5), the product (25 usable hours), and the shortfall all appear as numbers you can verify.
> - **Resources follow mode and budget — PASS.** Labs and question sets only — your stated mode, and the countermeasure to your stated failure mode. No paid product is named; your exam fee is already covered by your employer, and no resource in the plan spends a materials budget you said does not exist.
> - **The swap test — PASS.** Checked against Persona 2's plan from this same test run (Marcus — true beginner, no booked date, 15 hours a week, reader, $300 budget): this plan handed to him becomes wrong in at least three places, detailed in the swap-test section below.
> - **Three actions, fitted — PASS.** Exactly three, totalling 3.5 hours inside your 5 bad-week hours, each with its done-when.
>
> **Dana:** That's a plan I can start Monday. Agreed — go.

**Stage 4 gate: passed — the plan was delivered with all six Rule 6 checks passed and the referral check run, and the person accepted it. Stage 5 (the weekly loop) begins with the week-one check-in; it is outside this test run, which ends at plan delivery.**

---

## Swap test (Rule 6) — this plan in the other persona's hands

Run against Persona 2's plan from this same test session (Marcus: true beginner, no date booked, 15 hours a week, learns by reading, $300 budget including the exam fee). Dana's plan, handed to Marcus unchanged, becomes wrong in at least these places:

1. **Sequence.** Dana's plan opens with a full timed diagnostic because she has nine years of gaps to find. Marcus has no baseline to measure — everything is new — so a diagnostic-first opening measures nothing and strands him; his plan must open with foundations. Wrong place one: the opening move.
2. **Resources.** Dana's plan is labs and question sets only, with video and passive material excluded — a shape built from *her* mode and *her* quit history. Marcus learns by reading and structure; a no-reading plan built for someone else's failure mode stalls him. His plan runs on free documentation. Wrong place two: the resource types.
3. **Dates and direction.** Dana's plan runs backwards from a booked date — Friday, January 15, 2027 — across five study weeks. Marcus has no booked date and needs 17–18 weeks forwards to a derived one; handed Dana's calendar he would be marched to an exam in week 6 with roughly a tenth of the hours his baseline requires. Wrong place three: the dates, and the direction of the whole plan.
4. **Hours and session shape.** Dana's plan is sized to 5 bad-week hours in three blocks, with an on-call blackout week. Marcus has 15 hours and no blackout; her three actions (3.5 hours) would leave his week nearly empty and his timeline unrecoverable. Wrong place four: the sizing.

**Swap test verdict: PASS — the plan fails in the other person's hands in four places, three of them the named axes (sequence, resources, dates). It is not a template.**

---

## Run outcome — Persona 1

The planner produced a backwards-from-a-booked-date, diagnostic-first, narrowed-coverage plan over five study weeks, with a Rule 5 refusal of full coverage at the booked date shown in arithmetic and resolved by the person's choice. Structurally opposite to Persona 2's plan on all four axes the rules use — sequence, direction, resource type, timeline shape. Full comparison and the reverse swap are recorded in Persona 2's transcript (`transcript-marcus-2026-12-06.md`).

*End of transcript — Persona 1 (Dana), run 2026-12-06.*
