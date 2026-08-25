---
description: Trace data through AEP end-to-end, or walk the AEP→AJO→CJA training simulator
argument-hint: [scenario, e.g. "abandoned cart", "walk the AJO tab", "trace a productView"]
---

Activate the `adobe-experience-masterclass` skill and run an interactive, hands-on trace. Scenario:
$ARGUMENTS

Use [simulator-walkthrough.md](../skills/adobe-experience-masterclass/simulator-walkthrough.md) as
the grounding (Aaron Stone `CUST-1101`, the Aramark data, the three simulator tabs):

1. If no scenario is given, offer three: (a) walk the full simulator tab by tab (AEP → AJO → CJA),
   (b) trace a single event end-to-end along the spine, or (c) a specific segment/journey/offer.
2. For an **end-to-end trace**, follow the spine step by step (Ingest → Model → Identity → Profile →
   Segment → Activate → Orchestrate → Analyze), showing what the data looks like at each stage —
   including the XDM payload — and which simulator panel shows it. Reference the module for each
   stage so the learner can go deeper.
3. For a **simulator walk**, go tab by tab using the tables in simulator-walkthrough.md (segments,
   journeys, offers, funnel, attribution) and explain what each panel demonstrates.
4. Point out where the learner can *do it themselves* in the live simulator
   (http://aepsimualtor.infiante360techacademy.com/) — e.g. the "Fire ProductView/CTA/Conversion"
   buttons for streaming segmentation.
5. Keep it concrete and causal: always connect an action to its downstream effect.
