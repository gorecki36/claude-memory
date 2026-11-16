---
name: reference-productivity-tracker
description: "Tracker v2 (2026-11-15) logs whole turns per deliverable, correction markers (xx/rr from Vas, corrected/regression in my status line), weekly Monday digest, session-start tip; v1 numbers before Oct 2026 are undercounted 5-8x"
metadata:
  node_type: memory
  type: reference
  originSessionId: b0c18cb5-379d-4c95-92e5-dac02336bd80
  modified: 2026-11-16T18:35:09.281Z
---

Productivity tracker lives at `~/.claude/productivity/` (tracker.py, turns.py, digest.py, events.jsonl, digests/). Hooks in settings.json: UserPromptSubmit runs `tracker.py log-prompt`, Stop runs `tracker.py log-stop`.

**v2, set 2026-11-15.** Each Stop logs the whole turn (every assistant message since the last real prompt, deduped by message id, subagents included), tool calls and errors, and `deliverables` keys derived from files touched (`folder/subfolder/stem` with the 1-07 version suffix stripped) plus `versions_created`. Prompts carry `marker` and mentioned deliverables.

**Corrections, three sources:**
- `user`: Vas starts a prompt with `xx` (I got it wrong) or `rr` (I undid agreed work). Logged against the deliverable of the previous turn.
- `self`: my closing status line says `corrected` or `regression` instead of `done`. I must use these honestly; the digest reports the gap between user and self counts.
- `heuristic`: regex on correction language, proxy only, not shown individually.

**Reports:** `python3 ~/.claude/productivity/tracker.py digest --open` (weekly digest HTML, per deliverable: turns, tokens, cost, versions, corrections, regressions, errors; 8-week trend; rule-based coaching). launchd job `com.vas.productivity-digest` runs it Monday 07:00 and opens Chrome. `tracker.py tip <cwd>` prints the one-line session-start tip (wired into vault-session-start.sh). `tracker.py rebuild-turns` re-derives v2 turns from every transcript on disk.

**Known limits:** v1 turns (before 2026-10-08 and any session without a transcript) logged only the last assistant message, so output tokens are 5-8x too low; reports flag them as legacy. Role attribution from cwd defaults to personal when a session runs from ~/. Rating prompts disabled 2026-06-25; ratings now come from markers, not scores. Transcript retention raised to 365 days (`cleanupPeriodDays`) so rebuilds stay possible. COST_PER_MTOK rates are the v1 placeholders, labelled "at tracker rates".

Related: [[feedback_output_contract]], [[feedback_never_invent_unflagged]], [[feedback_story_first]].
