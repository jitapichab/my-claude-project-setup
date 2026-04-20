# claude-md-creator Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a single-file skill at `~/.claude/skills/claude-md-creator/SKILL.md` that generates a new `CLAUDE.md` from user-provided context (create mode) and audits an existing `CLAUDE.md` on explicit request (analyze mode).

**Architecture:** One `SKILL.md` file, no helper scripts, no reference folders. The file encodes: trigger metadata (frontmatter), mode router, create-mode flow (pre-flight, extraction checklist, gap-filling Q&A, section catalog with output templates, draft preview, write contract), analyze-mode flow (5 audit checks, report template, apply flow with backup), output-format rules, edge-case handling, and a manual validation appendix.

**Tech Stack:** Markdown (skill authoring format). No code. Skill runs inside Claude Code as natural-language instructions the assistant follows.

**Source of truth:** Skill developed in this repo at `./skills/claude-md-creator/SKILL.md` (version-controlled). Installed to `~/.claude/skills/claude-md-creator/SKILL.md` by copy (final task).

**Design spec:** `docs/superpowers/specs/2026-04-20-claude-md-creator-design.md`

---

## File Structure

| Path | Responsibility |
|---|---|
| `./skills/claude-md-creator/SKILL.md` | The skill itself — source of truth, committed to this repo. |
| `~/.claude/skills/claude-md-creator/SKILL.md` | Installed copy — what Claude Code actually loads. Written by the final task. |
| `./skills/claude-md-creator/fixtures/thin-prd.md` | Fixture input for validation scenario 1 (happy path). |
| `./skills/claude-md-creator/fixtures/bloated-claude.md` | Fixture input for validation scenario 3 (analyze). |

Rationale: the skill is one file because its value is a conversational flow + embedded best-practice knowledge, not tooling. Fixtures live alongside for future retesting after edits.

---

### Task 1: Scaffold skill directory + frontmatter

**Files:**
- Create: `./skills/claude-md-creator/SKILL.md`

- [ ] **Step 1: Create directory**

Run:
```bash
mkdir -p ./skills/claude-md-creator/fixtures
```

- [ ] **Step 2: Write SKILL.md with frontmatter and top-level router**

Write to `./skills/claude-md-creator/SKILL.md`:

````markdown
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
````

- [ ] **Step 3: Verify frontmatter is valid**

Run:
```bash
head -4 ./skills/claude-md-creator/SKILL.md
```
Expected: frontmatter block with `name: claude-md-creator` and a `description:` line.

- [ ] **Step 4: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "feat(skill): scaffold claude-md-creator with frontmatter + router"
```

---

### Task 2: Create-mode flow

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (append section)

- [ ] **Step 1: Append Create-mode section**

Append to `./skills/claude-md-creator/SKILL.md`:

````markdown

## Create mode

### Step C1 — Pre-flight

Run `ls CLAUDE.md` in CWD.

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

If the user skips a non-mandatory gap → skip that section, don't emit a placeholder. If the user skips git workflow → ask once more; if still skipped, emit the minimal default documented in the Section Catalog with an `**IMPORTANT**` comment asking them to review.

### Step C6 — Draft preview

Assemble the full draft in chat using the output templates from the Section Catalog and the rules in **Output format**. Ask:

> Write this to `./CLAUDE.md`? (yes / edit / cancel)

- `yes` → proceed to Step C7.
- `edit` → ask which section; revise; re-preview.
- `cancel` → stop. No file written.

### Step C7 — Write + confirm

Write the draft to `./CLAUDE.md`. Emit the create-mode output contract (see **Output contract**).
````

- [ ] **Step 2: Verify file parses and flow is readable**

Run:
```bash
wc -l ./skills/claude-md-creator/SKILL.md
```
Expected: ~70-90 lines.

- [ ] **Step 3: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "feat(skill): add create-mode flow to claude-md-creator"
```

---

### Task 3: Section catalog — always-included sections

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (append section)

- [ ] **Step 1: Append Section Catalog (always-included part)**

Append to `./skills/claude-md-creator/SKILL.md`:

````markdown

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
````

- [ ] **Step 2: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "feat(skill): add always-included section catalog"
```

---

### Task 4: Section catalog — conditional sections

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (append section)

- [ ] **Step 1: Append conditional section templates**

Append to `./skills/claude-md-creator/SKILL.md`:

````markdown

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
````

- [ ] **Step 2: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "feat(skill): add conditional section templates"
```

---

### Task 5: Output format rules + contracts

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (append section)

- [ ] **Step 1: Append Output format rules + Output contract**

Append to `./skills/claude-md-creator/SKILL.md`:

````markdown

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
````

- [ ] **Step 2: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "feat(skill): add output format rules and mode output contracts"
```

---

### Task 6: Analyze mode

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (append section)

- [ ] **Step 1: Append Analyze mode section**

Append to `./skills/claude-md-creator/SKILL.md`:

````markdown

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

### Format issues
- L<n>: <issue + fix>

### Overall
<one paragraph> — <top 3 actions>
```

### Step A4 — Apply

After the report, ask:

> Apply these changes? (yes / pick / cancel)

- `yes` → apply all findings.
- `pick` → list findings numbered; user selects IDs; apply only selected.
- `cancel` → stop. No file changes.

### Step A5 — Backup + write

Before writing:
```bash
mv ./CLAUDE.md ./CLAUDE.md.bak
```

Then write the updated file to `./CLAUDE.md` and emit the **Analyze mode output contract** (see Output contract above).
````

- [ ] **Step 2: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "feat(skill): add analyze mode with 5 audit checks and apply flow"
```

---

### Task 7: Edge cases + validation appendix

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (append section)
- Create: `./skills/claude-md-creator/fixtures/thin-prd.md`
- Create: `./skills/claude-md-creator/fixtures/bloated-claude.md`

- [ ] **Step 1: Append Edge cases + Validation appendix**

Append to `./skills/claude-md-creator/SKILL.md`:

````markdown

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
````

- [ ] **Step 2: Create fixture `thin-prd.md`**

Write to `./skills/claude-md-creator/fixtures/thin-prd.md`:

```markdown
# OrbitLite

Lightweight payment webhook receiver. Forwards Stripe and Adyen webhooks into our internal queue after signature verification.

Tech: Python 3.12, FastAPI, uvicorn, Redis for idempotency keys.

Commands:
- `make dev` - run locally
- `make test` - run pytest
- `make lint` - run ruff

We use conventional commits and work on `main`. PRs are squash-merged after one review.

Non-default rules:
- Never log raw webhook bodies (PCI).
- Every handler must verify signature before reading body.
- Redis key for idempotency: sha256(provider + event_id), TTL 24h.

See `@docs/webhook-signing.md` for the detailed signing algorithm.
```

- [ ] **Step 3: Create fixture `bloated-claude.md`**

Generate a deliberately bloated CLAUDE.md (320+ lines) with inlined API docs. Write to `./skills/claude-md-creator/fixtures/bloated-claude.md`:

````markdown
# Bloated Example

This is a sample CLAUDE.md that violates several best practices. Used by claude-md-creator's Scenario 3 validation.

## Project Overview
This project is a web application. We write clean code. We use types everywhere. We follow SOLID principles. We practice DRY. We practice YAGNI. We practice KISS. We do code reviews on every PR. We strive for high quality. We care about performance.

## Tech Stack
Node.js, TypeScript, Express, PostgreSQL, Redis, Docker, Kubernetes, GitHub Actions, Jest, ESLint, Prettier, Husky, Lint-staged, Commitlint, Conventional Commits, Semantic Release.

## Directory Structure
- src/index.ts - entry point
- src/routes/users.ts - user routes
- src/routes/posts.ts - post routes
- src/routes/comments.ts - comment routes
- src/routes/likes.ts - like routes
- src/routes/follows.ts - follow routes
- src/models/user.ts - user model
- src/models/post.ts - post model
- src/models/comment.ts - comment model
- src/models/like.ts - like model
- src/models/follow.ts - follow model
- src/controllers/users.ts - user controller
- src/controllers/posts.ts - post controller
- src/controllers/comments.ts - comment controller
- src/controllers/likes.ts - like controller
- src/controllers/follows.ts - follow controller
- src/services/auth.ts - auth service
- src/services/mail.ts - mail service
- src/services/notifications.ts - notifications service
- src/utils/helpers.ts - helpers
- src/utils/validators.ts - validators
- src/utils/formatters.ts - formatters

## Lint rules
- Use 2 spaces for indentation
- Use single quotes
- Use semicolons
- Max line length 100
- No unused variables
- No console.log
- No any type
- Use const over let when possible
- Use arrow functions
- Use template literals
- Use destructuring
- Use spread operator
- Use optional chaining
- Use nullish coalescing
- Prefer async/await over promises
- Handle all promise rejections
- No floating promises
- No implicit any
- Strict null checks
- Use interfaces over type aliases when possible

## Stripe API Reference

### POST /v1/charges
Creates a charge. Parameters:
- amount (integer, required): Amount in smallest currency unit
- currency (string, required): Three-letter ISO currency code
- source (string, required): Payment source ID
- description (string, optional): Arbitrary description
- metadata (object, optional): Key-value metadata
- capture (boolean, optional): Whether to immediately capture
- statement_descriptor (string, optional): Statement descriptor
- receipt_email (string, optional): Email to send receipt to
- shipping (object, optional): Shipping information
- customer (string, optional): Customer ID
- application_fee_amount (integer, optional): Application fee
- transfer_data (object, optional): Transfer data
- transfer_group (string, optional): Transfer group
- on_behalf_of (string, optional): Account ID
- return_url (string, optional): Return URL for 3DS
- setup_future_usage (string, optional): off_session or on_session

### POST /v1/customers
Creates a customer. Parameters:
- email (string, optional): Customer email
- name (string, optional): Customer name
- phone (string, optional): Customer phone
- description (string, optional): Customer description
- metadata (object, optional): Key-value metadata
- address (object, optional): Customer address
- shipping (object, optional): Shipping info
- payment_method (string, optional): Payment method ID
- invoice_prefix (string, optional): Invoice prefix
- preferred_locales (array, optional): Preferred locales
- tax_exempt (string, optional): Tax exempt status
- balance (integer, optional): Starting balance

### POST /v1/subscriptions
Creates a subscription. Parameters:
- customer (string, required): Customer ID
- items (array, required): Subscription items
- application_fee_percent (number, optional): Application fee percent
- backdate_start_date (integer, optional): Backdate start
- billing_cycle_anchor (integer, optional): Billing anchor
- billing_thresholds (object, optional): Billing thresholds
- cancel_at (integer, optional): Cancel at timestamp
- cancel_at_period_end (boolean, optional): Cancel at period end
- collection_method (string, optional): charge_automatically or send_invoice
- coupon (string, optional): Coupon ID
- days_until_due (integer, optional): Days until due
- default_payment_method (string, optional): Default PM
- default_source (string, optional): Default source
- default_tax_rates (array, optional): Tax rates
- description (string, optional): Description
- metadata (object, optional): Key-value metadata
- off_session (boolean, optional): Off-session indicator
- payment_behavior (string, optional): Payment behavior
- payment_settings (object, optional): Payment settings
- pending_invoice_item_interval (object, optional): Pending invoice interval
- promotion_code (string, optional): Promotion code
- proration_behavior (string, optional): Proration behavior
- transfer_data (object, optional): Transfer data
- trial_end (integer, optional): Trial end timestamp
- trial_from_plan (boolean, optional): Use plan trial
- trial_period_days (integer, optional): Trial period days

### GET /v1/charges/:id
Retrieves a charge by ID. Returns full charge object.

### POST /v1/refunds
Creates a refund. Parameters:
- charge (string, required): Charge to refund
- amount (integer, optional): Amount to refund
- metadata (object, optional): Metadata
- reason (string, optional): duplicate, fraudulent, or requested_by_customer
- refund_application_fee (boolean, optional): Refund application fee
- reverse_transfer (boolean, optional): Reverse transfer

## Commands
We have a lot of commands. Run npm install first. Then you can run npm run dev to start the dev server. npm run test runs the tests. npm run build builds the project. npm run lint runs the linter. npm run format runs prettier. npm run typecheck runs the typechecker. npm run migrate runs database migrations. npm run seed seeds the database. npm run reset resets the database. npm run docker:up starts docker. npm run docker:down stops docker. npm run deploy deploys to production.

## Git conventions
Use git. Commit often. Write good commit messages. Don't force push to main. Rebase before merging. Use feature branches. Keep PRs small. Get code review before merging. Update your branch regularly. Don't commit secrets. Don't commit large binaries. Don't commit generated files.

## Miscellaneous
The app was built in 2024. Current version is 1.2.3. Ticket for current sprint: PROJ-4521. Last release: 2024-06-15. Release manager this week: Alice. Oncall this week: Bob. Next retro: Friday.

## Testing
Run tests with jest. Write unit tests. Write integration tests. Write e2e tests. Use mocks when needed. Use fixtures. Test edge cases. Test error paths. Test success paths. Aim for 80% coverage. Don't skip tests. Don't commit failing tests.

## Deployment
Deploy with GitHub Actions. It's all automated. Check the deploy logs in GitHub. Look at the Datadog dashboard for metrics. Rollback by reverting the PR.

## Notes
- Remember to update version in package.json before release
- The /health endpoint returns 200 when healthy
- Rate limiting is 1000 req/min per IP
- We use structured logs (JSON format)
- Log level is set via LOG_LEVEL env var
- We use pino for logging
- We cache user data in Redis for 5 minutes
- Sessions are stored in Redis
- We use JWT for auth
- Passwords are bcrypt-hashed with 10 rounds
````

- [ ] **Step 4: Verify bloated fixture is >300 lines**

Run:
```bash
wc -l ./skills/claude-md-creator/fixtures/bloated-claude.md
```
Expected: count >300. If <300, extend the Stripe API Reference section until it is.

- [ ] **Step 5: Commit**

```bash
git add ./skills/claude-md-creator/SKILL.md ./skills/claude-md-creator/fixtures/
git commit -m "feat(skill): add edge cases, validation scenarios, and fixtures"
```

---

### Task 8: Dry-run the three validation scenarios

This task verifies the skill's logic against its own spec by walking each scenario mentally (the skill is markdown instructions, not code — validation is by reading the expected behavior against the SKILL.md content). Fix any discrepancies found.

**Files:**
- Modify: `./skills/claude-md-creator/SKILL.md` (only if discrepancies found)

- [ ] **Step 1: Dry-run Scenario 1 (happy path)**

Read `./skills/claude-md-creator/fixtures/thin-prd.md`. Walk through Create mode steps C1-C7 in your head as if you were following the skill.

Verify the Section Catalog covers every piece of info in the fixture (project name, purpose, tech, commands, git workflow, non-default rules, doc reference).

Verify the skill would ask ≤3 gap questions (it should need very few — fixture is rich).

Verify the draft would be ≤200 lines.

If anything breaks: edit `./skills/claude-md-creator/SKILL.md` to fix. Otherwise continue.

- [ ] **Step 2: Dry-run Scenario 2 (overwrite protection)**

Verify Step C1 (pre-flight) unambiguously refuses when `CLAUDE.md` exists and surfaces the analyze-mode alternative.

Verify no step after C1 writes to `CLAUDE.md` before C7.

If anything is ambiguous: fix.

- [ ] **Step 3: Dry-run Scenario 3 (analyze bloated file)**

Read `./skills/claude-md-creator/fixtures/bloated-claude.md`. Walk through Analyze mode steps A1-A5.

Verify A2 check (5) would flag:
- Stripe API Reference inlined → exclusion (detailed API surface) + format (should be `@`-import).
- Lint rules section → exclusion (linter-enforced rules).
- "Miscellaneous" dated section → exclusion (frequently-changing data).
- Length → hard-flag (file is >300 lines).
- Project Overview "we write clean code" etc. → signal (low signal, fails removal test).
- "Commands" written as prose → format (should be `bash` fence).

Verify the A3 report template has slots for each finding type.

If anything isn't covered: extend the Section Catalog or audit checks accordingly.

- [ ] **Step 4: Commit fixes if any**

If Steps 1-3 produced edits:
```bash
git add ./skills/claude-md-creator/SKILL.md
git commit -m "fix(skill): address gaps surfaced by validation dry-runs"
```

If no edits: skip.

---

### Task 9: Install skill to `~/.claude/skills/` and smoke test

**Files:**
- Create: `~/.claude/skills/claude-md-creator/SKILL.md` (copy of repo source)

- [ ] **Step 1: Copy skill to the Claude Code skills directory**

Run:
```bash
mkdir -p ~/.claude/skills/claude-md-creator
cp ./skills/claude-md-creator/SKILL.md ~/.claude/skills/claude-md-creator/SKILL.md
```

- [ ] **Step 2: Verify skill is readable and well-formed**

Run:
```bash
head -4 ~/.claude/skills/claude-md-creator/SKILL.md && echo "---" && wc -l ~/.claude/skills/claude-md-creator/SKILL.md
```
Expected: frontmatter with `name: claude-md-creator`, line count <600.

- [ ] **Step 3: Smoke test — invoke via natural language**

In a fresh Claude Code session, in an empty scratch directory, type:
> create a CLAUDE.md for me

Expected: Claude invokes the `claude-md-creator` skill and asks for a PRD / description / notes. If it doesn't, check the skill's `description:` frontmatter and re-copy if edited.

- [ ] **Step 4: Smoke test — pre-flight refuses on existing file**

In a scratch dir:
```bash
cd /tmp && mkdir smoke-test && cd smoke-test && echo "placeholder" > CLAUDE.md
```

Then in Claude Code, ask: *"create a CLAUDE.md for me"* while `cwd` is `/tmp/smoke-test`.

Expected: skill refuses with the pre-flight message and surfaces the analyze-mode alternative. No modification to `CLAUDE.md`.

- [ ] **Step 5: Final commit**

```bash
git add ./skills/claude-md-creator/
git commit --allow-empty -m "chore(skill): install claude-md-creator to ~/.claude/skills"
```

(The `--allow-empty` covers the case where the install step produced no repo changes — all repo work happened in prior tasks.)

---

## Self-review

**Spec coverage:**
- Goal / architecture (spec §Goal, §Architecture) → Task 1 scaffolds the single-file skill.
- Philosophy (spec §Core philosophy) → Task 1 embeds the philosophy block.
- Create mode (spec §Modes/Create) → Tasks 2-5 (flow, sections, output rules, contract).
- Analyze mode (spec §Modes/Analyze) → Task 6.
- Section catalog (spec §Section catalog) → Tasks 3 (always) and 4 (conditional).
- Output format rules + length ladder (spec §Output format rules) → Task 5.
- Edge cases (spec §Edge cases) → Task 7.
- Validation scenarios (spec §Validation scenarios) → Task 7 (fixtures + appendix) and Task 8 (dry-run).
- Output contracts (spec §Output contract) → Task 5.
- Install + smoke test (not explicit in spec but implied) → Task 9.

No spec requirement is without a task.

**Placeholder scan:** No TBD/TODO/"implement later". Fixtures are fully written out. Every template uses `<angle brackets>` for runtime values, not as placeholders for the plan itself.

**Type consistency:** Section names match between the spec and every task (Project Overview, Commands, Execution Style, Git Workflow, Conventions, Project Structure, Tech Stack table, Architecture Decisions, Reference Documents, API Integrations, Session Roles, Testing). Step labels (C1-C7, A1-A5) are consistent across Tasks 2, 5, 6, 8.

Ready to execute.
