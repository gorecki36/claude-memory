---
name: project-health-record
description: Vas's health record tracker lives in ~/Documents/personal/health; issues.json is the source of truth, rebuilt to versioned HTML
metadata:
  type: project
---
Vas asked (2026-11-18) for one place that tracks health issues across the board. Source of truth: `~/Documents/personal/health/record/issues.json` (issues with id, area, status Open/Check/Monitor/Resolved, evidence, next step, due; plus schedule, test history, missing inputs). Main view is the website `health/site/index.html` (pages Today, Plan, Charts, Issues, Tests, Nutrition), built by `record/build_site.py 1-0N`. Intake process for new data (inbox → issues.json → rebuild) is in `health/CLAUDE.md`. Blood trends: `Blood Review 2026-11 1-02.html` via `health/_work/build_review.py`.

**Why:** he wants issues kept on track over time, not a one-off review.
**How to apply:** when any new health info arrives (labs, scans, answers about meds/family history), update issues.json first, rebuild with a new version, open in Chrome. Keep values out of the vault (privacy); vault note `personal/Health Record` is a pointer only. Related: [[feedback_never_invent_unflagged]].

Design (2026-11-19): Vas chose an Oura-inspired look for the health site (drawn scene by time and weather, glass cards, goal celebrations). Shared module `record/design.html`; details in `health/CLAUDE.md`. This is specific to the health site, not a change to his general light/airy preference.
