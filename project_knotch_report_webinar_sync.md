---
name: project_knotch_report_webinar_sync
description: "Knotch report and webinar deck must stay in sync; two generators, shared slides come from the report generator, seven webinar-only slides need hand mirroring"
metadata:
  node_type: memory
  type: project
  originSessionId: 1cdc26fd-88fc-434e-8d72-20784bf137b8
  modified: 2026-11-18T00:00:00.000Z
---

Knotch deliverables (as of 2026-11-03) live in `~/Documents/mma-global/knotch/`:
- Report: `gen_survey_report_v3.py` -> `Knotch survey report 3-xx.html` (+ PDF via headless Chrome). 45 slides: foreword, goal, methodology, exec summary (verdicts), agenda, Part A (3 Knotch slides), Part B (4 chapters), six moves. Design: black/gold/warm grey, bare line icons, light-gold tint for Knotch data, agenda strip on every divider.
- Webinar deck (Nov 11 2026, "AI and the Changing Consumer Journey"): `gen_webinar_deck.py` imports the report generator -> `Webinar deck 3-xx.html`. Final 3-07 (2026-11-10), 16 slides: cover, agenda, methodology, Part A divider, 54x pair, embedded flow (Andrew's ask, report slide 9), visitor lanes, touch, asks, Part B divider, sense vs measure, intent diverging bars, see-and-act, Q21 chart, rebuild panels (budgets, agents, held back), Summarizing (verdicts). Six moves, leaders vs laggards, Q07/Q14/Q16/Q30, closing divider and panel slide were all cut by Vas. Report 3-50 approved by Andrew 2026-11-09, unchanged since.
- Vas's spoken opening (no findings; AI changed discovery and the on-site journey; keeps evolving; brand view vs consumer behavior) is in the vault note `mma/Knotch — AI Customer Journey.md` (2026-11-11 block).
- Run of show: `Webinar run of show 1-00.html`.

**Why:** Vas asked (2026-11-03) that any change made to the report is also made to the relevant webinar slides and vice versa.

**How to apply:** Methodology, Part A touch slide, Q21 chart and verdicts are shared code: rebuild BOTH decks after any edit and name both new version numbers. Seven webinar-only slides (54x pair, embedded flow, visitor lanes, asks, sense vs measure, intent bars, rebuild panels) are in the webinar generator and must be mirrored by hand. Live Chrome text runs wider than the headless PDF font, so verify layouts with a live screenshot, not only the PDF. Always say which deck is open in Chrome; Vas mistook the webinar deck for the report once.
