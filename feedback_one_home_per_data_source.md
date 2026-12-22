---
name: feedback_one_home_per_data_source
description: In decision/benchmark maps, give each data source one home; don't pair imprecise survey items with observed data or spread a partner across many rows
metadata:
  type: feedback
---
When mapping decisions to research assets, give each source one clear home. Observed data (e.g. MediaRadar spend) owns its decisions outright; don't prop it up with directional survey items . A partner study (e.g. Analytic Partners external factors) is its own track, not an input sprinkled across several decisions.

**Why:** Vas, 2026-12-21, on the benchmarking assessment 1-00: "I don't understand why you keep trying to force-fit this... We can never be as precise, so consolidate the media spend with MediaRadar as one thing and move on. Then the analytic partners become their own thing."

**How to apply:** Before filling a cell, ask whether this source is the best answer to that decision or just a related one. If not the best, leave the cell empty. Related: [[feedback_dont_force_connections]], [[feedback_structural_fit_check]].

**Hard removals (Vas, 2026-12-21, repeated):** the budget hold/change decision and the cut-first decision are out of the benchmarking decision list, and Wpromote is not a source there. Never reintroduce them or mention their removal in version notes. Needs with no known method stay listed as "Need, method open" (like working vs non-working).

**Also removed for good (2026-12-21, Vas angry it resurfaced):** any decision about how often or when budget moves (mid-year change, reallocation frequency between channels): MMA cannot track frequency, so it never appears in any form, including survey items like Performance M13. Also removed: retail media, agency roster/in-house, agency pitch, martech contracts, media prices paid vs market, measurement vendor choice (reframed as spend on measurement + state of measurement). Before shipping a new version, grep the output for every removed concept, not just the ID.
