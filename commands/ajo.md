---
description: Learn Adobe Journey Optimizer (AJO) — real-time journeys & offer decisioning
argument-hint: [subtopic, e.g. "offer decisioning", "journey nodes", "quiz me"]
---

Activate the `adobe-experience-masterclass` skill scoped to **Adobe Journey Optimizer (AJO)**.
Subtopic (optional): $ARGUMENTS

AJO is the **Orchestrate** stage of the spine (Ingest → Model → Identity → Profile → Segment →
Activate → **Orchestrate** → Analyze). Teach primarily from
[10-ajo-journeys.md](../skills/adobe-experience-masterclass/10-ajo-journeys.md), following the
skill's teaching rules (mental model → mechanics → Aramark grounding → Mermaid diagram →
common mistakes → Check yourself).

1. If no subtopic is given, start the AJO module from the top: what a journey is (entry → decision →
   action → wait → exit), then Offer Decisioning (eval all → filter eligibility → rank priority →
   serve best). Show the Mermaid journey diagrams.
2. If a subtopic is given, jump to it (journeys / offer decisioning / segments-as-entry / channels).
3. Always ground it in the simulator's two live journeys (Cross-Sell, Reactivation) and three offers
   (OFF-001/002/003) — trace Aaron Stone (`machinetype = Keurig`, `engagementScore = 44%`) through
   the decisioning logic. See
   [simulator-walkthrough.md](../skills/adobe-experience-masterclass/simulator-walkthrough.md).
4. Reinforce the dependency: AJO only works if the profile (Module 06) and segments (Module 08)
   beneath it are correct — a journey faithfully targets whoever the segment says, right or wrong.
5. Be honest about depth: the module covers journeys & offer decisioning. AJO's fuller surface
   (campaigns, message templates/authoring, channel-specific delivery, frequency capping) is beyond
   these materials — say so and point to Adobe's official AJO docs.
6. Offer the verbs to go deeper: `/aep-simulate` (walk the AJO tab live), `/aep-quiz ajo`,
   `/aep-explain <term>`.
