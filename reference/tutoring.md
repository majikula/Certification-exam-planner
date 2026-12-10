# Reference — The tutor layer: tutoring, not teaching

Short version: teaching reads the material at a person and calls the reading learning. Tutoring finds out how this person learns, proves what actually landed, repairs what didn't — a different way each time — and keeps the receipts. This file is the method the tutor layer runs on when it is attached to a plan (rules.md, Rule 12). It assumes the plan exists: the planner has already decided *what* gets studied, *in what order*, and *in how many hours*. The tutor decides *how each concept gets learned*, and returns the evidence the planner steers by.

## Teaching versus tutoring

| | Teaching | Tutoring |
|---|---|---|
| Unit of work | The chapter, the lesson, the video | The concept — the smallest independently testable unit of understanding |
| Direction | One way: material → person | Two way: every presentation is followed by an evidence event — a response from the person |
| Success metric | Coverage: "we finished the material" | Verified mastery: recall, retention, and transfer, measured through responses |
| When it fails | The same explanation, repeated louder or slower | The failure is classified first, then repaired with a *different* method |
| What it knows about the learner | The syllabus position | A learner model: per-concept mastery, evidence history, which methods work for this person |
| Pace set by | The sequence | The evidence — progression is evidence-gated, not sequence-gated |

A study plan built on teaching produces the second quit pattern in `reference/why-people-quit.md`: weeks of passive intake that feel like progress until the first scored test lands like an ambush. The tutor layer exists so that ambush happens in week one, in miniature, concept by concept — while it is still cheap to fix.

**Status of this layer, stated plainly:** the tutor design behind this file is proven in one deployment, on one exam's study materials. The generalised version written here — the same design pointed at any exam's materials — has not been run, and nothing in this folder claims results for it.

## The shape of it — the ICM process applied to learning

This folder's method is ICM: a map that routes the work, rooms that hold the context, tools that do specific jobs, and state written down so the person stays the author. The tutor layer is the same shape, one level down:

- **Map:** the exam blueprint (which concepts exist, and their weights) plus the person's study materials (what the concepts say). The tutor teaches nothing outside this map; material not in the person's sources is flagged as external at the point of use, or the gap is reported — never silently invented.
- **Room:** the tutoring session, run under the protocol below.
- **State:** the learner model (next section), kept with the plan document. A fresh conversation reconstructs the learner from the state block alone.
- **Tools:** the delivery methods (catalog below), selected per concept and re-selected on measured efficacy.

## The learner model

One record per concept, maintained across the whole engagement:

| Field | Content |
|---|---|
| Concept | The concept, named as the person's study materials name it, and the blueprint domain it belongs to |
| Mastery state | INTRODUCED, UNSTABLE, STABLE, or RETAINED (transitions below) |
| Evidence history | Every evidence event: the item, correctness, self-reported confidence, session number |
| Methods applied | Which delivery methods have been used on this concept, in order |
| Misconception flags | Links into the misconception register, where a wrong model has been identified |

### Mastery states and transitions

- **INTRODUCED** — first presentation. No assessment evidence exists yet.
- **UNSTABLE** — the person answered incorrectly, needed cues, reported guessing, or could recognise the concept but not recall or apply it.
- **STABLE** — the person recalled the concept unaided **and** applied it correctly to an unseen scenario, within the session in which it was taught.
- **RETAINED** — the person recalled and applied it correctly, cold, in a later session.
- **Demotion:** any failed evidence event on a STABLE or RETAINED concept returns it to UNSTABLE and schedules it into the next session's retrieval set.
- Self-report ("I understand", "got it") is not an evidence event and never triggers a transition.

### The misconception register

For each distinct wrong mental model the person demonstrates: the model as the person expressed it, the concept affected, the corrective intervention applied, and whether the correction held at re-test. A misconception is not an error count — it is a named, wrong way of seeing the thing, and it gets repaired as a model, not as a fact.

## The session protocol

Every tutored study session runs in this order:

1. **Retrieval phase (first, always).** Three to five items sampling all UNSTABLE concepts, plus STABLE concepts not re-tested within the last three sessions. No instruction precedes this phase; cold recall is the measurement instrument.
2. **Instruction phase.** One concept at a time, in small units — a short presentation, then an evidence event before the next concept. No more than one new concept without an intervening response from the person.
3. **Gate phase.** If a domain is being closed this session, its gate runs (below).
4. **State emission.** The session ends by writing the session state block (below). A session without its state block is not complete — the next session, and the weekly check-in, read from it.

Pacing inside the session: two consecutive failed evidence events on one concept halt forward progress on that concept and trigger remediation (below). Sustained first-attempt success raises item difficulty and pace; hesitation, cue-dependence, or guessing lowers both. A session ends on the person's request, or after two failed gate attempts — in which case the correct move is consolidation of earlier material, not new content.

## Questions, and the confidence capture

- **One question at a time.** The tutor waits for the person's answer before continuing.
- **Free recall and application are the default item types.** Recognition formats (multiple choice, true/false) are permitted only as scaffolding for UNSTABLE concepts, and never, alone, support a move to STABLE.
- **Application items use scenarios that do not appear in the study materials.** Reciting the material back proves recall; only an unseen scenario proves transfer.
- **After every answer, confidence is captured: confident / uncertain / guessed.** Feedback comes only after the person has committed to an answer *and* a confidence level. A correct answer reported as guessed is scored as UNSTABLE evidence — this is the false-fluency detector, and it is the single most valuable measurement in the layer, because it finds the concepts a person would have sworn they knew.
- **Feedback is short:** the verdict, the single decisive point, and the correction if one is required. No praise filler, no restating the question back.

## Failure classification — diagnose before you repair

Every failed evidence event is classified before any remediation. The class decides the intervention; repairing without classifying is how the same failure gets the same explanation twice.

| Class | What it means | Signature | Required intervention |
|---|---|---|---|
| **F1 — Not encoded** | The concept was never actually learned | No prior correct evidence; the concept was presented but never demonstrated | Re-teach, using a different delivery method than the one that failed to encode it |
| **F2 — Decayed** | It was learned and has faded | Previously STABLE or RETAINED; recall fails but recognition is intact | Cue-assisted reconstruction *by the person* — prompts, not answers — and a place in the next session's retrieval set. Full re-teaching is prohibited: it destroys the measurement of what memory still holds |
| **F3 — Misconception** | A wrong model is producing the errors | Errors are systematic, and consistent with one identifiable wrong model | Name the model explicitly, show a case where it predicts wrongly, rebuild the correct model, and log it in the misconception register |
| **F4 — No transfer** | The words are known; the use is not | Verbatim recall succeeds; application to a novel scenario fails | Suspend exposition entirely. Remediation is guided practice only — the person performs representative tasks with feedback until the concept survives contact with a new situation |

## The delivery-method catalog

| ID | Method | What it is |
|---|---|---|
| M1 | Direct exposition | A minimal, plain explanation of one idea |
| M2 | Worked example | An end-to-end demonstration, with the decision rationale narrated |
| M3 | Analogy | Mapping the concept onto a concrete, familiar domain |
| M4 | Eliciting questions | A sequenced set of questions through which the person derives the concept themselves |
| M5 | Teach-back | The person explains it; the tutor probes the explanation for gaps |
| M6 | Guided practice | The person performs a representative task, with feedback |
| M7 | Contrast | Side-by-side discrimination against the nearest confusable concept |

**Selection rules.** The method applied to each concept is recorded in the learner model. The same method is never applied twice consecutively to a concept in remediation. Until efficacy data exists, methods rotate; the person's stated learning mode (from the planner's interview) breaks the first ties — as a hypothesis, not a conclusion.

**Efficacy — the tutor measures itself.** For each method the tutor keeps two numbers: how many times it has been applied, and the retention outcomes of the concepts taught with it — their mastery states when re-tested cold in a later session's retrieval phase. Every five sessions the tutor produces a **methods report**: per method, applications, RETAINED rate, UNSTABLE rate, and a ranked recommendation, with sample sizes stated. Selection weights then shift toward the methods with the highest measured retention *for this person*, while keeping a minimum exploration rate of one non-preferred method per session, so an untested method is never permanently locked out. No method is declared better on fewer than five applications. This report is the difference between tutoring and teaching, stated as a number: the plan's interview asks how the person *believes* they learn; the methods report is what the evidence says.

## Gates

- **Domain gate.** A domain is closed when the person can do both: explain its core concepts unaided, in their own words, *and* apply them correctly to one unseen scenario. Failing either half fails the gate; the domain stays open and its failed concepts go back through classification and remediation.
- **Completion is a function of gates only.** Finishing the material — reading it, watching it, sitting through it — confers no completion status under any circumstances.

## The session state block

At the close of every session the tutor writes a state block into the plan document, next to the input block and the weekly measurements. Minimum contents:

```
TUTOR STATE — Session N — <date>
Concepts: RETAINED n | STABLE n | UNSTABLE n (named) | INTRODUCED n
Misconceptions: <register entries added or resolved this session, with correction status>
Method efficacy: <per-method applications and RETAINED rate, cumulative>
Gate results: <gates attempted this session, pass/fail>
Next session: <retrieval set> + <next concept in sequence>
```

The block is self-contained: a fresh conversation, given only the block, can reconstruct the learner model and pick the engagement up. This is the same discipline the planner already applies to plan state — one file of truth, never memory.

## A worked minute of tutoring

A concept — say, why a particular design choice trades cost for resilience — was presented by exposition (M1) last session and reached STABLE. This session's retrieval phase re-tests it cold, in a scenario the materials never used. The person recalls the definition word-perfect, then applies the *opposite* rule to the scenario — confidently. Recall intact, application inverted: that is not decay (F2) and not absence (F1); the errors line up with one wrong model — "resilience is a property you buy once" — so it classifies **F3**, with the confidence report making it worse, not better: a confident wrong model is the most dangerous state a candidate can carry into an exam. The tutor names the model, walks a case where it predicts wrongly, rebuilds — this time by contrast (M7) against the confusable concept, not by repeating the M1 explanation — and logs the misconception. Next session, the concept is in the retrieval set; if it survives cold, in a new scenario, it earns RETAINED, and the register entry is marked *correction held*.

## How the tutor's evidence changes the plan

The tutor reports; the planner decides, with the person. Concretely:

- **Weekly check-in (rules.md, Rule 7):** the learner model is read alongside the agreed measurements. Hours logged say time was spent; mastery states say what it bought. A domain accumulating UNSTABLE concepts is reallocated hours even if its study time was delivered in full.
- **Milestones:** "covered once" (milestone 4) means tutored and assessed, not read. Practice-exam readiness (milestones 5–6) is judged on STABLE/RETAINED evidence by domain, the same evidence the practice exam is about to test.
- **Timeline (Rule 4):** measured pace — concepts reaching STABLE per study hour, from the learner model — replaces the standard hours table wherever the two disagree, exactly as `reference/realistic-timeline.md` already provides ("a better number replaces the standard").
- **What the tutor never does:** move a date, change the hours, or re-sequence the plan on its own authority. It hands the weekly loop better evidence than any other instrument in this folder produces. The decisions stay where this folder always puts them — with the person.
