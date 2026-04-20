---
name: claude-md-creator
description: Use this skill to create a new CLAUDE.md from user-provided context (PRD, project notes, description), or to analyze/improve an existing CLAUDE.md when the user explicitly asks. Trigger phrases include "create a CLAUDE.md", "generate CLAUDE.md", "write a CLAUDE.md for this", "make me a CLAUDE.md from this PRD", "please analyze this CLAUDE.md", "review my CLAUDE.md", "improve my CLAUDE.md".
---

# claude-md-creator

Generate or audit a `CLAUDE.md` — a context-injection file loaded into Claude every session. This skill encodes best practices so outputs default to high-signal, scannable files rather than generic documentation.

## Philosophy — the only quality gate

CLAUDE.md is **a context-injection file, not documentation**. Every line consumes context-window budget every session. Before including any line, ask: **"If I remove this line, will Claude make a mistake?"** If no, cut.

Corollaries:
- Exclude things Claude already knows (standard language conventions, framework basics).
- Exclude linter-enforced rules (the linter is authoritative).
- Exclude file-by-file descriptions (Claude can read files).
- Exclude frequently-changing data (goes stale).
- Prefer `@`-imports over inlining long SOPs.

## Mode router

1. If the user said any of: *"please analyze this CLAUDE.md"*, *"review my CLAUDE.md"*, *"improve my CLAUDE.md"*, or a paraphrase clearly asking to audit an existing file → **Analyze mode**.
2. Otherwise → **Create mode** (default).

Ambiguous invocations route to create mode.
