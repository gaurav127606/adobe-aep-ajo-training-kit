---
description: Start the Adobe Experience Platform masterclass — the foundation & full learning path
argument-hint: [topic, or leave blank to start from zero]
---

Activate the `adobe-experience-masterclass` skill scoped to **Adobe Experience Platform (AEP)** —
the foundation layer the whole ecosystem is built on. Topic (optional): $ARGUMENTS

AEP is the left half of the spine: **Ingest → Model → Identity → Profile → Segment** (Modules
02–08). It's the engine; AJO, CJA, RTCDP, and Target are powered by it.

1. If no topic is given, this is the main on-ramp: start at
   [01-ecosystem-overview.md](../skills/adobe-experience-masterclass/01-ecosystem-overview.md),
   show the spine Mermaid diagram, and lay out the full learning path from
   [learning-path.md](../skills/adobe-experience-masterclass/learning-path.md). Then teach Module 01
   and offer to continue module by module.
2. If a topic is given, map it to the right AEP module and teach that: ingestion → 02, schemas → 03,
   schema registry → 04, identity → 05, profile → 06, merge policies → 07, segmentation → 08.
   (For AJO use `/ajo`, CJA use `/cja`, audiences/activation as a product use `/rtcdp`.)
3. Follow the skill's teaching rules: one module at a time, mental model → mechanics → Aramark
   grounding → Mermaid diagram → common mistakes → Check yourself, always placing the concept on the
   spine and naming what breaks downstream.
4. Ground everything in the Aaron Stone / Aramark running example
   ([simulator-walkthrough.md](../skills/adobe-experience-masterclass/simulator-walkthrough.md)).
5. Offer the verbs and sibling launchers: `/aep-learn`, `/aep-explain`, `/aep-simulate`, `/aep-quiz`,
   and `/ajo`, `/cja`, `/rtcdp` for the connected applications.
