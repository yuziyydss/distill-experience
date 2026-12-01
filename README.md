# distill-experience

An Agent Skill that distills hard-won practical experience from debugging detours, trial-and-error sessions, or newly working workflows into reusable skills, auto-categorized learning playbooks (with a maintained `INDEX.md`), or project rules—so future AI sessions follow the shortest **Golden Path** and avoid repeating **Dead Ends**.

## Why

AI coding sessions start with a clean slate. When you spend an hour debugging a non-obvious build failure or finally getting a multi-step workflow to work, that knowledge disappears once the chat ends—and the next session often retries the exact same failed hypotheses.

`distill-experience` closes that loop by:
- **Extracting Golden Path + Dead Ends**: Strips out backtracking while explicitly recording tempting approaches that fail (with exact error messages and root causes).
- **Quality Gate**: Filters out generic coding knowledge, one-off typos, and unverified guesses.
- **Smart Tier Routing**:
  - Multi-step repeatable SOPs → standalone **Skill** (`SKILL.md` + optional `scripts/`).
  - Gotchas & troubleshooting → auto-categorized **Learning Playbook** under `learnings/<category>/<topic>.md` with `Pattern-Key` deduplication.
  - Short high-frequency invariants → 1–2 line rule in `AGENTS.md` / `GEMINI.md`.
- **Auto-Categorization & Master Index (`INDEX.md`)**: Groups learnings into standard domains (`env-setup`, `build-deploy`, `debugging`, `database`, `integration`, `workflows`) and keeps `INDEX.md` synced so future sessions can locate relevant experience in one read.
- **Memory Safety**: Always previews changes for user confirmation and checks for leaked secrets before persisting.

## Repository Structure

```text
distill-experience/
├── SKILL.md                 # Main skill instructions (6-step workflow)
├── references/
│   └── templates.md         # Templates for Skills, Learning entries, Rules, and INDEX.md
└── README.md
```

## Installation

### Antigravity (Global)
```bash
git clone https://github.com/yuziyydss/distill-experience.git ~/.gemini/config/skills/distill-experience
```

### Project-Local (Antigravity / Claude Code / Codex / Agent Skills Standard)
```bash
git clone https://github.com/yuziyydss/distill-experience.git .agents/skills/distill-experience
```

## Usage

After finishing a tricky debugging session or getting a complex workflow to pass, tell your agent:

- `"Use distill-experience to summarize the workflow and pitfalls from this session."`
- `"沉淀一下刚才的踩坑经验 / 固化刚才跑通的流程"`
