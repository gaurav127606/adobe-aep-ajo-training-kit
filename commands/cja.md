---
description: Learn Customer Journey Analytics (CJA) — funnels, attribution, journey performance
argument-hint: [subtopic, e.g. "attribution", "conversion funnel", "vs Adobe Analytics"]
---

Activate the `adobe-experience-masterclass` skill scoped to **Customer Journey Analytics (CJA)**.
Subtopic (optional): $ARGUMENTS

CJA is the **Analyze** stage of the spine — it measures everything before it. Teach primarily from
[11-cja-analytics.md](../skills/adobe-experience-masterclass/11-cja-analytics.md), following the
skill's teaching rules and showing the Mermaid funnel/flow diagrams.

1. If no subtopic is given, start the CJA module from the top: CJA reads AEP datasets and stitches
   events by identity into complete journeys; then the three report types (conversion funnel,
   attribution, journey performance).
2. If a subtopic is given, jump to it (funnel / attribution / journey metrics / CJA vs. Adobe
   Analytics).
3. Ground it in the simulator's CJA tab: the funnel (2,450 views → 856 CTA clicks → 154 conversions),
   the offer-attribution table (OFF-003 best at 28.5%), and journey performance metrics. See
   [simulator-walkthrough.md](../skills/adobe-experience-masterclass/simulator-walkthrough.md).
4. Drive home the capstone lesson: analytics are only as trustworthy as the identity (Module 05) and
   merge-policy (Module 07) decisions beneath them — a clean dashboard on a collapsed identity graph
   is *confidently wrong*. Close the loop: insights feed back into segments (Module 08) and journeys
   (Module 10).
5. Clarify CJA vs. Adobe Analytics when relevant (CJA = AEP-native, cross-channel, shares RTCP
   identity; AA = older, web-centric).
6. Offer the verbs: `/aep-quiz cja`, `/aep-simulate walk the CJA tab`, `/aep-explain attribution`.
