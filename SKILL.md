---
name: distill-experience
description: >-
  Distills hard-won practical experience from a completed session—especially
  after debugging detours, trial-and-error, or getting a complex workflow to
  finally work—into reusable skills, auto-categorized learning playbooks with a
  maintained INDEX.md, or project rules so future AI sessions follow the
  shortest golden path and avoid repeating dead ends. Use whenever the user asks
  to summarize lessons learned, capture a working workflow, record
  pitfalls/detours, or "沉淀经验 / 总结踩坑 / 固化流程".
---

# Distill Experience (实践经验沉淀与流程固化)

Turn messy trial-and-error sessions into high-signal, auto-categorized,
reusable agent knowledge so the next session skips every detour and executes
the verified golden path directly.

## Core Principles

1. **Golden Path + Dead Ends**: Extract the *shortest verified path* to success,
   AND explicitly record the *dead ends* (what looks tempting, why it fails, and
   what exact error it produces) so future agents do not retry failed hypotheses.
2. **Verified Only**: Only record steps, commands, and workarounds that were
   actually verified in this session. Never save unverified guesses.
3. **No Fluff / No General Knowledge**: Omit standard coding knowledge the model
   already knows. Focus strictly on non-obvious quirks, exact commands/flags,
   ordering dependencies, and environment constraints.
4. **Memory Safety & Secret Hygiene**:
   - Never write tokens, passwords, private keys, or internal credentials.
   - Always present the proposed target path, category, and a concise
     summary/draft for user confirmation before modifying permanent rules
     (`AGENTS.md`/`GEMINI.md`), creating skills, or updating learning logs.

---

## Workflow

### Step 1: Audit the Session for High-Signal Experience

Review the conversation history (and `git diff` / `git status` if in a repo) to
extract:
- **Goal & Trigger**: What task was accomplished and what keywords/symptoms
  should trigger this knowledge next time.
- **Prerequisites & Environment**: Required tools, versions, env vars, or
  directory/state assumptions.
- **Golden Path**: The minimal ordered steps that actually succeeded (strip out
  all dead ends and backtracking).
- **Detours & Pitfalls (避坑点)**: Each significant wrong turn taken, its exact
  symptom/error message, root cause, and the fix.
- **Verification**: Exact command or observable check that proves the workflow
  succeeded.

### Step 2: Quality Gate (Filter Out Noise)

Drop anything that is:
- A one-off typo or trivial mistake unlikely to recur.
- Generic programming knowledge.
- Unverified or still speculative.

If nothing meets the bar, tell the user honestly instead of creating bloated
notes.

### Step 3: Route to the Right Storage Tier & Category

Choose the scope (**project** vs. **global**) and storage tier (ask if
ambiguous):

| Type of Experience | Project Scope | Global (Cross-Project) Scope |
| :--- | :--- | :--- |
| **Multi-step workflow / SOP** (reusable runbook) | `.agents/skills/<flow-name>/SKILL.md` | `~/.gemini/config/skills/<flow-name>/SKILL.md` |
| **Gotchas / troubleshooting / lightweight playbook** | `.agents/learnings/<category>/<topic>.md` | `~/.gemini/config/learnings/<category>/<topic>.md` |
| **Short, universal hard constraint** (1–2 lines) | `AGENTS.md` or `GEMINI.md` | `~/.gemini/config/AGENTS.md` (only if truly machine-wide) |

#### Auto-Categorization Rules (for `learnings/`)

When storing under `.agents/learnings/` or `~/.gemini/config/learnings/`:
1. **Inspect existing structure first**: Read `INDEX.md` (if present) and list
   existing category folders before choosing a path.
2. **Prefer standard categories** (create directories lazily only when needed):
   - `env-setup/` — Environment setup, dependencies, permissions, network/proxy
   - `build-deploy/` — Compilation, packaging, CI/CD, Docker, releases
   - `debugging/` — Non-obvious errors, crashes, performance diagnostics
   - `database/` — Databases, SQL, migrations, connections, tuning
   - `integration/` — Third-party APIs, SDKs, external service integration
   - `workflows/` — Lightweight procedures not yet large enough for a standalone Skill
3. **Avoid fragmentation**: Reuse an existing category and merge into an
   existing `<topic>.md` whenever the subject overlaps. Only create a new
   `kebab-case` category folder if none of the standard/existing ones fit.

### Step 4: Deduplicate & Check for Consolidation

Before writing:
1. Search existing `.agents/skills/`, `~/.gemini/config/skills/`,
   `learnings/INDEX.md`, and `AGENTS.md` / `GEMINI.md` for overlapping topics or
   matching `Pattern-Key` values.
2. **Update in place** rather than duplicating: merge new pitfalls, tighten the
   golden path, or bump `last_verified` date.
3. **Consolidation check**: If a category accumulates >8 files or several
   related entries now form a complete repeatable workflow, suggest promoting
   them into a dedicated Skill or archiving stale entries.

### Step 5: Draft Using Templates & Confirm

Read [templates.md](./references/templates.md) for the exact format of:
- **Template A**: Golden-Path Workflow Skill (`SKILL.md`)
- **Template B**: Categorized Learning Entry (`<category>/<topic>.md`)
- **Template C**: Always-On Rule Snippet (`AGENTS.md` / `GEMINI.md`)
- **Template D**: Master Index (`learnings/INDEX.md`)

Present to the user:
1. Target path, chosen category, and action (create vs. update).
2. A concise preview of the Golden Path and Pitfalls to be written.
3. Ask for confirmation (unless the user explicitly asked to write directly).

### Step 6: Persist, Update `INDEX.md` & Validate

After confirmation:
1. Write or edit the target file(s). If a workflow relies on a complex
   multi-line shell command perfected in this session, optionally extract it into
   `scripts/` alongside the skill and link it cleanly.
2. **Sync `INDEX.md`**: Whenever a file under `learnings/` is created or
   updated, create/update the corresponding `learnings/INDEX.md` entry (grouped
   by category, listing title + relative link, trigger keywords/error symptoms,
   and `last_verified` date).
3. **First-time discovery hook**: If this is the first time creating
   `.agents/learnings/` in a project, offer to add a 1-line pointer to the
   project's `AGENTS.md` / `GEMINI.md` instructing future agents to check
   `.agents/learnings/INDEX.md` before troubleshooting or running complex
   project workflows.
4. **Validate**:
   - Valid YAML frontmatter (`name`, `description`) if creating a skill, with
     concrete Chinese/English trigger phrases and symptoms.
   - `INDEX.md` links resolve to the exact relative file paths.
   - No secrets, tokens, or credentials leaked.
5. Report back with clickable links to all created/updated files and a brief
   summary of what future sessions will now do automatically.
