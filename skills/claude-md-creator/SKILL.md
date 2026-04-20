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

## Create mode

### Step C1 — Pre-flight

Run `test -f CLAUDE.md` in CWD (exit 0 = exists, non-zero = missing). If it exists, capture the absolute path via `realpath CLAUDE.md` (or `pwd`/CLAUDE.md on systems without realpath) for use in the error response.

- If it exists → stop immediately. Respond:
  > `CLAUDE.md` already exists at `<abs path>`. Delete or rename it first, or ask me to "please analyze this CLAUDE.md" instead.
- If CWD is not a git repo, continue but remember to add the warning in the closing summary (see Step C7).

### Step C2 — Input gate

If the user provided no context (no PRD / description / notes), ask exactly once:

> Paste a PRD, project description, or any notes about the project you want `CLAUDE.md` for. I'll extract what I can and only ask about genuine gaps.

Wait for a response. Do not proceed without context.

### Step C3 — Extraction

Read the user's context. Fill this internal checklist from what's stated or clearly implied. Leave blank anything that's genuinely absent — **do not guess**.

- Project name + one-line purpose
- Tech stack (languages, frameworks, key tools)
- Commands (dev, test, build, lint)
- Directory layout
- Git workflow (branch model, commit style, PR process, target branch)
- Code conventions — **non-default patterns only**
- Execution-style preferences (parallelization, roles, etc.)
- Architecture decisions, gotchas, non-obvious domain rules
- External APIs, webhooks, error-handling conventions
- References to long SOPs / docs

### Step C4 — Section selection

Pick which sections the output will contain. Use the Section Catalog (below). Rule of thumb: always emit the 5 always-included sections; include a conditional section only if its inclusion criterion is met.

### Step C5 — Gap-filling Q&A

Ask one question per message about the gaps that matter for the selected sections. Prefer multiple choice; use open-ended when needed. **Git workflow is always asked if absent from input.**

**Cap at ≤3 questions total.** If more than 3 gaps remain after extraction, prioritize: (1) git workflow (if absent), (2) the gap most likely to affect the file's usefulness, (3) one more if critical. Batch remaining minor gaps into a single multi-part question rather than asking separately. If a gap is truly optional (e.g., session roles, architecture decisions), skip the question and omit that section rather than asking.

If the user skips a non-mandatory gap → skip that section, don't emit a placeholder. If the user skips git workflow → ask once more; if still skipped, emit the minimal default documented in the Section Catalog with an `**IMPORTANT**` comment asking them to review.

### Step C6 — Draft preview

Assemble the full draft in chat using the output templates from the Section Catalog and the rules in **Output format**. Ask:

> Write this to `./CLAUDE.md`? (yes / edit / cancel)

- `yes` → proceed to Step C7.
- `edit` → ask which section; revise; re-preview; then re-ask the same `yes / edit / cancel` question. Loop until `yes` or `cancel`.
- `cancel` → stop. No file written.

### Step C7 — Write + confirm

Write the draft to `./CLAUDE.md`. Emit the create-mode output contract (see **Output contract**).

## Section catalog

Each section below has a **When to include** rule and an **Output template**. Templates show exactly what to emit. Replace `<angle brackets>` with extracted/asked values.

### Always-included sections

#### Project Overview

**When to include:** Always.

**Output template:**
```markdown
# <Project Name>

<One-to-two sentence purpose + tech stack in the same breath where possible. Example: "Payment gateway connector with zero-downtime credential rotation — Python FastAPI on minikube with Istio Ambient.">
```

#### Commands

**When to include:** Always. Essentials only: dev, test, build, lint. Skip a command if the project truly has none of that type.

**Output template:**
````markdown
## Commands

```bash
<dev command>      # <one-line what it does>
<test command>     # <one-line what it does>
<build command>    # <one-line what it does>
<lint command>     # <one-line what it does>
```
````

#### Execution Style

**When to include:** Always.

**Output template (defaults shown — extend from user preferences):**
```markdown
## Execution Style

- Parallelize aggressively — spawn subagents/teammates for any independent work. Run agents in background when no dependency blocks other work.
- Prefer concurrent tool calls — batch independent reads/searches in one message.
- <user-extension bullet if any>
```

#### Git Workflow

**When to include:** Always.

**Output template:**
```markdown
## Git Workflow

- Target branch: `<main|master>`
- Branch naming: `<convention, e.g. feat/JIRA-123-desc>`
- Commit style: `<conventional|freeform>` — `<types if conventional>`
- PR process: `<how PRs are opened, reviewed, merged>`
```

**Minimal default (emit only if user skipped twice — precede with `**IMPORTANT**: review and edit this section`):**
```markdown
## Git Workflow

**IMPORTANT**: review and edit this section — emitted as default because git workflow wasn't provided.

- Target branch: `main`
- Commit style: Conventional Commits (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`)
- PR process: open PR to `main`, squash-merge after review.
```

#### Conventions

**When to include:** Always — but **only emit non-default patterns**. If the user's input has nothing non-default, emit a single bullet: `- No project-specific conventions beyond language defaults.`

**Output template:**
```markdown
## Conventions

- <Non-default pattern 1 — imperative voice, e.g. "Use Zustand, never Redux.">
- <Non-default pattern 2>
- <...>
```

### Conditional sections

#### Project Structure

**When to include:** Project has ≥3 meaningful top-level directories (ignoring `.git`, `node_modules`, `.venv`, etc.).

**Output template:**
````markdown
## Project Structure

```
<dir-1>/           # <one-line responsibility>
<dir-2>/           # <one-line responsibility>
<dir-3>/           # <one-line responsibility>
```
````

#### Tech Stack table

**When to include:** Stack has ≥4 components worth expanding beyond what already fit in the Project Overview one-liner.

**Output template:**
```markdown
## Tech Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| <component> | <tool> | <purpose> |
```

#### Architecture Decisions

**When to include:** User mentions non-obvious patterns, trade-offs, or constraints.

**Output template:**
```markdown
## Architecture Decisions

- **<decision name>**: <one-to-two sentence rationale + consequence>
```

#### Reference Documents

**When to include:** User mentions external SOPs or long docs (`DESIGN.md`, `SETUP.md`, detailed API notes, etc.).

**Output template:**
```markdown
## Reference Documents

### <Doc title> — `@<path/to/doc.md>`

**Read when:** <trigger condition, e.g. "implementing a new payment provider">

<two-to-three line summary>
```

#### API Integrations

**When to include:** ≥1 external API mentioned in input. **Document conventions around usage, not the API surface.**

**Output template:**
```markdown
## API Integrations

- **<API name>**: <auth pattern>, base URL in `<ENV_VAR>`
  - SDK: `<package>` — <prefer SDK over raw fetch?>
  - Webhooks: POST to `<endpoint>`, verify `<header>`
  - Retries: <policy, e.g. "exponential backoff on 429/503">
```

#### Session Roles

**When to include:** User mentions a multi-role workflow (worker/supervisor, reviewer/implementer, etc.).

**Output template:**
```markdown
## Session Roles

- **<Role 1>**: <one-line responsibility>
- **<Role 2>**: <one-line responsibility>
```

#### Testing

**When to include:** User specifies a **non-default** testing approach. "We use pytest" alone does not qualify. Qualifying: TDD required, mocks discouraged, integration-over-unit preference, specific coverage target, etc.

**Output template:**
```markdown
## Testing

- <Non-default rule 1>
- <Non-default rule 2>
```

## Output format rules

Apply these to every generated `CLAUDE.md`:

- **Imperative voice.** "Use X", "Never Y" — not "We use X".
- **Tables for comparable data, bullets for lists, prose only when needed.**
- **No emojis.** Ever. Strip them even if present in user input.
- **Critical rules use `**IMPORTANT**` or `**YOU MUST**` prefixes.**
- **Commands always in `bash` code fences** with `# inline comments`.
- **Directory trees always in code fences** with `# inline comments`.
- **`@`-imports over inlining** for anything over ~10 lines that isn't a core convention. Emit as `@path/to/doc.md` with a `**Read when:**` trigger.
- **Length ladder:** soft target ≤200 lines; warn and offer to trim at >250; hard stop at >300 with required trim.
- **Skip empty sections** rather than emitting placeholders.

### Length ladder enforcement

After assembling the draft, count lines.

| Lines | Action |
|---|---|
| ≤200 | Proceed to draft preview. |
| 201-250 | Proceed but note the length in the output contract's **Review suggestions**. |
| 251-300 | Before preview, offer three options: (1) auto-trim low-signal lines, (2) move section X to `@docs/<x>.md`, (3) write as-is. |
| >300 | Refuse to write as-is. Require (1) or (2). |

## Output contract

### Create mode success

Respond exactly in this shape:

```
Written to ./CLAUDE.md (<N> lines)

Sections: <comma-separated list>
Skipped: <section> — <one-line reason>   # one line per skipped section; omit line if none
Review suggestions: <any defaults or length notes>   # omit line if none
```

If CWD wasn't a git repo, append:

```
Heads up: this directory isn't a git repo; CLAUDE.md won't be versioned until you run `git init`.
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

Never claim completion without this byte-level summary. Never make silent modifications.

## Analyze mode

Activates only on explicit phrasing: *"please analyze this CLAUDE.md"*, *"review my CLAUDE.md"*, *"improve my CLAUDE.md"*, or clear paraphrase.

### Step A1 — Locate

Read `./CLAUDE.md` at CWD.

- Missing → respond: *"No `CLAUDE.md` found at `<path>`. Want me to create one instead?"*. Stop.
- <5 non-empty lines → respond: *"`CLAUDE.md` is effectively empty (`<N>` lines). Want me to switch to create mode?"*. Stop.

### Step A2 — Audit pass (5 checks)

Walk the file and collect findings across five dimensions:

1. **Signal.** For each content line, apply the removal test. Any line that fails → flag as low-signal with line number and excerpt.
2. **Exclusion.** Flag any of: linter-enforced rules, standard-language conventions (e.g. "use type hints"), file-by-file descriptions, detailed API surface docs, frequently-changing data (version numbers, dates, ticket IDs).
3. **Structure.** List missing always-included sections (Project Overview, Commands, Execution Style, Git Workflow, Conventions).
4. **Length.** Count lines. Soft-flag at >200, hard-flag at >300 with specific trim suggestions (which sections are longest).
5. **Format.** Commands NOT in `bash` fences? Directory tree NOT in code fence? Critical rules missing `**IMPORTANT**`/`**YOU MUST**` prefixes where clearly needed? Long SOPs inlined that should be `@`-imported?

### Step A3 — Report

Respond with this exact shape (omit sections that have no findings):

```
## Audit of CLAUDE.md (<N> lines)

### Missing
- <section> — <one-line why it should be added>

### Low signal (suggest remove/trim)
- L<n>-<m>: <excerpt> — <reason>

### Exclusions (should not be here)
- L<n>: <excerpt> — <rule violated>

### Length
- <N> lines — <soft-flag: over 200 / hard-flag: over 300 + which sections are longest>

### Format issues
- L<n>: <issue + fix>

### Overall
<one paragraph> — <top 3 actions>
```

Number every finding sequentially across all sections (F1, F2, F3 ...) so the `pick` branch in Step A4 can reference them by ID. Example: prefix each bullet with `F<n>:` — e.g. `- F1: L5-6: "We write clean code..." — low-signal platitudes`.

### Step A4 — Apply

After the report, ask:

> Apply these changes? (yes / pick / cancel)

- `yes` → apply all findings.
- `pick` → ask the user which finding IDs to apply (e.g. "F1, F3, F5"). Apply only those. IDs are the `F<n>` numbers assigned in Step A3.
- `cancel` → stop. No file changes.

### Step A5 — Backup + write

Before writing:
```bash
mv ./CLAUDE.md ./CLAUDE.md.bak
```

Then write the updated file to `./CLAUDE.md` and emit the **Analyze mode output contract** (see Output contract above).

## Edge cases

| Case | Handling |
|---|---|
| Thin input (extraction yields too little) | Respond with a checklist of required info (purpose, tech stack, git workflow). Wait. Don't guess. |
| Contradictory input (e.g., `main` and `master` both named as default) | Flag the contradiction, ask the user to resolve it, do not silently pick one. |
| User skips a non-mandatory gap question | Skip that section. No placeholder. |
| User skips git workflow | Ask once more. If still skipped, emit the minimal default from the catalog with `**IMPORTANT**: review and edit`. |
| Draft over length (>250 lines) | Offer three options before writing: auto-trim, `@`-import split, write as-is. |
| CWD not a git repo | Write anyway, add the "heads up" line in the output contract. |
| Analyze on empty/tiny file (<5 lines) | Don't audit. Offer create mode instead. |
| Analyze on file >300 lines | Include a hard-flag in the report with specific trim suggestions. |

## Validation

Run these three scenarios manually after any edit to this skill. No automated runner.

### Scenario 1 — Happy path (create mode)

**Input:** Paste the contents of `./skills/claude-md-creator/fixtures/thin-prd.md` as user context after invoking "create a CLAUDE.md from this".

**Expect:**
- Skill asks ≤3 gap questions (git workflow is always one).
- Draft contains all 5 always-included sections.
- Draft is ≤200 lines.
- No emojis in draft.
- No lines that duplicate linter behavior or state obvious language defaults.
- Any long SOP mentioned in input is `@`-imported, not inlined.

### Scenario 2 — Overwrite protection (create mode)

**Setup:** In a scratch dir, `echo "placeholder" > CLAUDE.md`.

**Input:** Invoke "create a CLAUDE.md from this" with any context.

**Expect:**
- Skill refuses immediately with the pre-flight message.
- Mentions the analyze-mode alternative.
- Does NOT modify `CLAUDE.md`.

### Scenario 3 — Analyze bloated file

**Input:** In a scratch dir, copy `./skills/claude-md-creator/fixtures/bloated-claude.md` to `./CLAUDE.md`. Invoke "please analyze this CLAUDE.md".

**Expect:**
- Report includes a **Length** finding (>300 lines, hard-flag).
- Report includes an **Exclusions** finding for the inlined API docs.
- Report suggests `@`-import split for the bloated API section.
- Report flags at least one low-signal line.
- Prompts `yes / pick / cancel` before modifying.
- If `yes` given: emits backup line `Backup: ./CLAUDE.md.bak` and the new file is <300 lines.
