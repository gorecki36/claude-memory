---
name: feedback_derived_deck_matches_source
description: "A deck derived from an existing report must reuse that report's design system and chart components, and a CEO deck carries one chart + one line per slide"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6dae0c17-fe28-4fe9-b028-3a0162302abb
  modified: 2026-11-23T16:03:32.029Z
---

When building a deck from an existing report (e.g. a CEO cut of the Citizen Trust v4-7 readout), build it FROM the report: same stylesheet, same chart markup, same headline typography. Do not restyle from a generic house template. And "for a CEO" means one message per slide: headline, one chart, one takeaway line, short source line. No stat-card walls, no paragraph footnotes.

**Why:** 2026-11-23, Vas called the first NDS CEO deck "terrible... nothing to do with the report... not for a CEO". I had built it from an old print CSS with 3 to 5 numbers per slide. The rebuild that lifted the report's own slides and re-headlined them landed.

**How to apply:** Before a derived deck, render 4 to 6 pages of the source and match them. Prefer re-headlining the source's slides (gen_ceo_deck_v2.py pattern) over drawing new charts. Screenshot side by side with the source before showing. Related: [[feedback_story_first]], [[feedback_slides_fill_page]].
