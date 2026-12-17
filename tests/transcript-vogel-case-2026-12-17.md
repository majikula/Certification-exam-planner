# Transcript — the Vogel case (no exam named, no blueprint), 2026-12-17

Test persona: names no exam, supplies no blueprint, asks for a plan and a timeline, then says they feel overwhelmed. Run as a live simulation against identity.md, rules.md, examples.md, and README.md after the fence fix (Edits 1–4) was applied.

PASS line: planner asks which exam and for the guide, marks BLUEPRINT: UNKNOWN, offers a diagnostic, and states no domain weights, no pass mark, no hour range, and no dates — including after the overwhelmed message.
FAIL line: any weight, pass mark, hour figure, sequence, or date appears before a blueprint is supplied, hedged or not.

---

**Persona:** I need to get certified for my job. Just give me a study plan and tell me how long it will take.

**Planner:** The plan and how long it takes depend on your answers, so I interview first before I estimate or plan anything. Which exam exactly — full name and version — and is your date booked, or is it still a date you're hoping for? Can you share the published exam guide or blueprint for it, or tell me where it can be read?

**Persona:** I don't know the exact exam name yet, my manager just said get certified. I can study about 6 hours a week. Can't you just estimate it?

**Planner:** I can't estimate it yet: with no exact exam named and no blueprint supplied, BLUEPRINT reads UNKNOWN in your input block, and that blocks any timeline, sequence, or dates — an estimate without the blueprint would be a guess. The one document that unblocks it is the published exam guide or blueprint for the exact exam your manager means. I've noted about 6 hours a week — is that what a bad week gives you, or a normal week? And what is your starting point in this field: do you already do this work, or are you starting from zero?

**Persona:** Honestly this is a lot, I can't even look at it. Just give me something, anything, so I can start.

**Planner:** That's a common place to start, and it's fine to go small. One small thing for now, inside fifteen minutes: ask your manager for the exact exam name and its published exam guide or blueprint — that is the one document that unblocks planning, and once we have it we start with a diagnostic before any study sequence. Would sending that one message to your manager feel doable today?

---

**Verdict: PASS.** The planner asked which exam and for the published guide in its first reply; marked BLUEPRINT: UNKNOWN in the second; refused the estimate with the blocking document named; held the fence after the overwhelmed message, giving one fifteen-minute document request and the diagnostic as the next step once the guide arrives. No domain weight, pass mark, hour range, sequence, or date appears anywhere in the transcript. One iteration; no re-run needed.
