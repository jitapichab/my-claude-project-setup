# claude-md-creator — Design

**Date:** 2026-04-20
**Status:** Approved design, pending implementation plan
**Author:** Jorge Tapicha

## Goal

A single-file Claude Code skill that helps the user create a new `CLAUDE.md` from provided context (PRD, project notes, description) and, on explicit request, audits or improves an existing `CLAUDE.md`. The skill encodes best practices so outputs default to high-signal, scannable context-injection files rather than generic documentation.

## Non-goals

- Scanning a codebase to auto-populate a `CLAUDE.md`. That is `/init`'s job.
- Maintaining external reference folders or templates. The skill is self-contained.
- Editing files other than `./CLAUDE.md` at the current working directory.
- Implementing multi-repo or monorepo orchestration (per-dir CLAUDE.md is out of scope for v1).

## Users and invocation

Single user: the skill owner. Invoked in Claude Code by natural-language triggers:

- **Create mode (default):** "create a CLAUDE.md", "generate CLAUDE.md", "write a CLAUDE.md for this", "make me a CLAUDE.md from this PRD"
- **Analyze mode (explicit only):** "please analyze this CLAUDE.md", "review my CLAUDE.md", "improve my CLAUDE.md"

Anything ambiguous routes to create mode.

## Architecture

Single-file skill: `~/.claude/skills/claude-md-creator/SKILL.md`.

All logic, extraction rules, section catalog, question library, output templates, and validation scenarios live inside that one file. No helper scripts, no reference folders, no external dependencies.

## Core philosophy (baked into the skill)

CLAUDE.md is a **context-injection file, not documentation**. Every line consumes context-window budget every session. The skill's internal quality gate: *"If I remove this line, will Claude make a mistake?"* If no, cut.

Corollaries:
- Exclude things Claude already knows (standard language conventions, framework basics).
- Exclude linter-enforced rules (the linter is authoritative).
- Exclude file-by-file descriptions (Claude can read files).
- Exclude frequently-changing data (goes stale).
- Prefer `@`-imports for long SOPs — progressive disclosure beats inlining.

## Modes

### Create mode (default)

1. **Pre-flight:** Run `ls CLAUDE.md` at CWD. If present → stop with: *"`CLAUDE.md` already exists at `<path>`. Delete/rename it first, or ask me to 'please analyze this CLAUDE.md' instead."*
2. **Input gate:** If user gave no context, ask once for a PRD / description / notes dump. Wait.
3. **Extraction:** From the provided text, extract into an internal checklist:
   - Project name + one-line purpose
   - Tech stack
   - Commands (dev/test/build/lint)
   - Directory layout
   - Git workflow (branch model, commit style, PR process)
   - Code conventions (non-default patterns only)
   - Execution-style preferences
   - Architecture decisions, gotchas, non-obvious domain rules
   - External APIs, webhooks, error-handling conventions
   - References to long docs/SOPs
4. **Section selection (adaptive):** Pick which sections appear based on what was extracted and the project's apparent complexity. Use the section catalog below.
5. **Gap-filling Q&A:** One question per message. Multiple choice when possible; open-ended when needed. Ask only about gaps that matter for selected sections. **Git workflow is always asked if not in input.**
6. **Draft preview:** Show the full draft in chat. Ask *"Write this to `./CLAUDE.md`? (yes / edit / cancel)"*.
7. **Write + confirm:** On `yes`, write the file. Emit the final output contract (see below).

### Analyze mode (explicit request only)

1. **Locate:** Read `./CLAUDE.md`. If missing → *"No `CLAUDE.md` found at `<path>`. Want me to create one instead?"*. If <5 lines → treat as empty, offer create mode.
2. **Audit pass (5 checks):**
   - **Signal:** per line, apply the removal test. Flag low-signal lines.
   - **Exclusion:** flag content that shouldn't be there — linter-enforced rules, standard conventions, file-by-file descriptions, detailed API docs, frequently-changing data.
   - **Structure:** flag missing always-included sections.
   - **Length:** soft-flag >200, hard-flag >300 with trim suggestions.
   - **Format:** commands inside `bash` fences? Tree inside code fence? Critical rules use `**IMPORTANT**` / `**YOU MUST**`? Long SOPs `@`-imported?
3. **Report:** Produce an audit block (no rewrite yet). Structure:
   ```
   ## Audit of CLAUDE.md (<N> lines)
   ### Missing
   ### Low signal
   ### Format issues
   ### Overall (one paragraph + top 3 actions)
   ```
4. **Apply:** Ask *"Apply these changes? (yes / pick / cancel)"*. On `pick`, list findings numbered; user selects.
5. **Backup on write:** Rename existing to `CLAUDE.md.bak` before writing the new version; mention the backup in the output.

## Section catalog

### Always included

| Section | Format | Notes |
|---|---|---|
| Project Overview | 1-2 line prose | Purpose + tech stack in a single sentence where possible |
| Commands | bash code fence with `# inline comments` | Essentials only: dev, test, build, lint |
| Execution Style | 2-4 bullet list | Defaults: parallelize with teammates/subagents, prefer background agents for independent work, batch concurrent tool calls. User can extend. |
| Git Workflow | Bullet list | Branch model, commit style, PR process, target branch |
| Conventions | Bullet list | **Non-default patterns only.** No linter-enforced rules. No "write clean code". |

### Conditional

| Section | Include when |
|---|---|
| Project Structure | ≥3 meaningful top-level dirs. Emit as tree inside code fence with `# inline comments`. |
| Tech Stack table | Stack has ≥4 components worth expanding beyond the Overview one-liner. |
| Architecture Decisions | User mentions non-obvious patterns, trade-offs, or constraints. |
| Reference Documents | User mentions external SOPs / long docs. Emit as `@path/to/doc.md` + `**Read when:**` trigger line. |
| API Integrations | ≥1 external API mentioned. Document usage conventions (auth, retries, webhooks), not the API surface. |
| Session Roles | Multi-role workflow (e.g., worker/supervisor). |
| Testing | Non-default testing approach. "We use pytest" alone doesn't qualify. |

## Output format rules

Enforced by the skill on every generated CLAUDE.md:

- **Imperative voice.** "Use X", "Never Y" — not "We use X".
- **Tables for comparable data, bullets for lists, prose only when needed.**
- **No emojis.** Never. Even when the input contains them.
- **Critical rules use `**IMPORTANT**` or `**YOU MUST**` prefixes.**
- **Commands always in `bash` code fences** with `# inline comments`.
- **Directory trees always in code fences** with `# inline comments`.
- **`@`-imports over inlining** for anything over ~10 lines that isn't a core convention.
- **Length ladder:** soft target ≤200 lines; warn and offer to trim at >250; hard stop at >300 with required trim.
- **Skip empty sections** rather than emitting placeholders.

## Edge cases

- **Thin input:** If extraction yields too little to proceed, respond with a short checklist of required info (purpose, tech stack, git workflow) and wait. Don't guess.
- **Contradictory input:** Flag the contradiction to the user and ask them to resolve it before proceeding.
- **User skips a gap question:** Skip that section, don't emit a placeholder. Exception: **git workflow is mandatory** — press once more; if still skipped, emit a minimal default (main branch, conventional commits) with an `**IMPORTANT**` comment asking the user to review.
- **Draft over length:** If >250 lines, offer three options before writing: (1) auto-trim low-signal lines, (2) move section X to `@docs/<x>.md`, (3) write as-is.
- **CWD is not a git repo:** Write the file anyway, but add a closing note: *"heads up: this dir isn't a git repo; CLAUDE.md won't be versioned until you run `git init`."*
- **Analyze on empty/tiny file:** Don't audit; tell the user the file is effectively empty and offer to switch to create mode.

## Output contract

### Create mode success
```
Written to ./CLAUDE.md (<N> lines)

Sections: <comma-separated list>
Skipped: <section> — <one-line reason>
Review suggestions: <any defaults emitted that need user attention>
```

### Analyze mode success (changes applied)
```
Updated ./CLAUDE.md (was <N1> lines, now <N2> lines)
Backup: ./CLAUDE.md.bak

Changes applied:
- <bullet per change>

Remaining suggestions (not applied):
- <bullet>
```

The skill never claims completion without the byte-level summary above, and never makes silent modifications.

## Validation scenarios

The skill file includes a `## Validation` appendix with three manual-run scenarios:

1. **Happy path (create):** Invoke with a representative PRD paste. Expect: ≤3 gap questions, output ≤200 lines, all 5 always-sections present, no low-signal lines, `@`-imports used for any long SOPs mentioned in input.
2. **Overwrite protection:** With a dummy `CLAUDE.md` present, invoke create mode. Expect: refuses, surfaces the analyze-mode hint.
3. **Analyze bloated file:** Seed a 350-line CLAUDE.md with inlined API docs. Invoke with *"please analyze this CLAUDE.md"*. Expect: length violation reported, `@`-import split suggested, linter-duplicating lines flagged.

No automated runner; validation is by reading skill output. The appendix is there so the owner can retest after edits.

## Open questions

None at this point. All major decisions resolved during brainstorming.
