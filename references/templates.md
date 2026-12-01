# Templates for Experience Distillation

Use the template matching the chosen storage tier in Step 3 of `SKILL.md`.

---

## Template A: Golden-Path Workflow Skill (`SKILL.md`)

Use when a multi-step procedure or integration flow was debugged and is worth
reusing as an on-demand runbook.

```markdown
---
name: <kebab-case-workflow-name>
description: >-
  <What this workflow accomplishes and exact trigger conditions—include tool
  names, symptoms, or phrases (Chinese/English) that should make future agents
  load this skill.>
---

# <Workflow Title>

> Last verified: <YYYY-MM-DD>

## Prerequisites
- <Required tool / version / env var / directory state>

## Golden Path (Shortest Verified Steps)

1. **<Step 1 title>**
   ```bash
   <exact verified command>
   ```
2. **<Step 2 title>**
   <concise action or command>

## Verification
Run the following to confirm success:
```bash
<exact verification command>
```
Expected result: <concrete observable output or status>.

## Pitfalls & Dead Ends (Do Not Repeat)

| Tempting Approach / Symptom | Root Cause | Correct Approach |
| :--- | :--- | :--- |
| <What looked right or error seen> | <Why it failed> | <What actually worked> |
```

---

## Template B: Categorized Learning Entry (`learnings/<category>/<topic>.md`)

Use for non-obvious debugging lessons, environment quirks, or workarounds.
Keep related entries under the same `<topic>.md` and use a stable `Pattern-Key`
so future sessions update the existing entry instead of appending duplicates.

```markdown
# <Topic Title>

### [<YYYY-MM-DD>] <Short Descriptive Title>
- **Pattern-Key:** `<category>.<short-stable-slug>` (e.g., `build-deploy.macos-arm64-openssl`)
- **Context / Trigger:** <When this issue occurs>
- **Dead End / Error:** `<exact error message or failed approach>`
- **Root Cause:** <1–2 sentences explaining why>
- **Verified Fix:** <Exact command, config, or code change that solved it>
- **Verification:** <How to confirm the fix worked>
```

---

## Template C: Always-On Rule Snippet (`AGENTS.md` / `GEMINI.md`)

Use **only** for short, high-frequency invariants (1–2 bullets max), or as a
1-line pointer to `learnings/INDEX.md`.

```markdown
- **<Topic>:** Always <do X> instead of <Y>; otherwise <exact failure>.
- **Project Learnings:** Before troubleshooting recurring issues or running complex local workflows, check `.agents/learnings/INDEX.md` for verified golden paths and known pitfalls.
```

---

## Template D: Master Index (`learnings/INDEX.md`)

Maintain one `INDEX.md` at the root of `.agents/learnings/` (project) and/or
`~/.gemini/config/learnings/` (global). Future agents read this lightweight
index first to jump directly to the relevant file.

```markdown
# Learnings Index

> Auto-maintained by `distill-experience`. Read this index first to locate
> verified golden paths and known pitfalls before troubleshooting.

## env-setup
| Topic | Trigger / Error Symptoms | Last Verified |
| :--- | :--- | :--- |
| [proxy-ssl-fix](./env-setup/proxy-ssl-fix.md) | `UNABLE_TO_VERIFY_LEAF_SIGNATURE`, corporate proxy SSL | 2026-12-01 |

## build-deploy
| Topic | Trigger / Error Symptoms | Last Verified |
| :--- | :--- | :--- |
| [macos-arm64-build](./build-deploy/macos-arm64-build.md) | `ld: symbol(s) not found for arm64`, OpenSSL path | 2026-12-01 |
```
