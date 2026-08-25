---
description: Learn Real-Time CDP (RTCDP) — the audiences & activation application built on AEP
argument-hint: [subtopic, e.g. "audiences", "activation", "destinations", "vs AEP"]
---

Activate the `adobe-experience-masterclass` skill scoped to **Real-Time Customer Data Platform
(RTCDP)**. Subtopic (optional): $ARGUMENTS

RTCDP is not a single module — it's the "collect profiles → build audiences → activate them"
*application packaged on top of AEP*. It spans the **Segment → Activate** stretch of the spine.
Teach the RTCDP thread across three module files:

- [01-ecosystem-overview.md](../skills/adobe-experience-masterclass/01-ecosystem-overview.md) —
  where RTCDP sits relative to AEP (AEP is the engine; RTCDP is the audiences/activation product on
  it).
- [08-segmentation.md](../skills/adobe-experience-masterclass/08-segmentation.md) — audiences as
  continuously evaluated conditions (Segment).
- [09-destinations-activation.md](../skills/adobe-experience-masterclass/09-destinations-activation.md)
  — sending audiences out to drive action (Activate).

1. First, disambiguate AEP vs. RTCDP for the learner (the #1 confusion): **AEP** is the foundation
   layer (ingest → model → identity → profile); **RTCDP** is the application that turns that
   foundation into audiences and activates them to destinations. They share one core.
2. If no subtopic is given, teach the thread in order: profiles (brief recap) → segmentation →
   destinations & activation, using each module's Mermaid diagrams.
3. If a subtopic is given (audiences / activation / destinations / consent & governance / count
   mismatches), jump to the matching module section.
4. Ground it in the simulator: the four pre-built segments and their activation into AJO as journey
   entry conditions, plus the CSV export as a simple batch destination. See
   [simulator-walkthrough.md](../skills/adobe-experience-masterclass/simulator-walkthrough.md).
5. Emphasize the "audience counts rarely match across platforms" reality and why (match rate,
   hashing, consent, timing) — a classic RTCDP practitioner gotcha.
6. Offer the verbs: `/aep-learn segmentation`, `/aep-learn activation`, `/aep-quiz rtcdp`.
