---
name: reference_claude_profiles
description: "Three Claude Code launchers on this Mac (claude = personal login, claude-vc = consultancy API key, claude-mma = MMA claude.ai login via CLAUDE_CONFIG_DIR=~/.claude-mma); what each shares and keeps separate"
metadata:
  node_type: memory
  type: reference
  originSessionId: bc6e9c90-c2a5-4374-82cd-80718dab6d5b
  modified: 2026-11-15T22:24:18.064Z
---

Set up 2026-11-15. Defined in `~/.zshrc`.

- `claude`: default, personal claude.ai login, config in `~/.claude`.
- `claude-vc`: consultancy/commercial account, API key read per-launch from `~/.config/anthropic/vc.key`, same `~/.claude` config dir.
- `claude-mma`: MMA Global work on the MMA claude.ai subscription. `CLAUDE_CONFIG_DIR=~/.claude-mma`, which gives its own login (macOS Keychain entry keyed to the dir), own sessions/history, own memory dir, own `.claude.json` (MCP auth state, claude.ai connectors come from the MMA account).

`~/.claude-mma` is hardened for stealth (rebuilt 2026-11-15 after the first version would have sent the global CLAUDE.md, vault hot.md, other-role skill text and the obsidian/granola MCP servers under the MMA login): own MMA-only `CLAUDE.md`; `settings.json` with `blockReadsOutsideWorkingDirectories`, deny rules on every non-MMA folder and vault cluster, writing-guard as the only hook; launcher always starts in `~/Documents/mma-global`; `additionalDirectories` = vault `mma/` only; MCP = ms365 only; skills = analysis-to-deck, deck-build, profg-chart, audience-optimizer (symlinks) plus a sanitized story-first copy; mma-plugin marketplace added over SSH with mma-essentials, mma-strategy-research, mma-sales-membership, mma-agents. Residual: Bash can still read files if asked (instructions forbid it); `lessons.md` inside the MMA folder has one line naming the newsletter.

**How to apply:** when a session is launched with `claude-mma`, memory lives under `~/.claude-mma/projects/`, not this directory. Do not expect personal-profile memories there. Related: [[reference_environment]], [[reference_cc_permissions]].
