---
name: init-agents
description: Bootstrap or retrofit a self-perpetuating, vendor-neutral knowledge protocol (AGENTS.md + CHANGELOG.md + _System/) in any project. Handles two modes — GREENFIELD (empty/new project, clean bootstrap) and BROWNFIELD (existing project, sweeps up all existing knowledge from prior CHANGELOGs, agent auto-memory, project-level memory/notes files, README, and any tool-specific rules into the new structure retroactively so nothing is lost). Use when starting a new project, or when retrofitting an existing project so any AI agent (Claude, Codex, Cursor, Aider, future tools) can pick up where the last left off without onboarding cost.
---

# init-agents — Bootstrap the Self-Perpetuating Knowledge Protocol

## What this skill does

Creates a vendor-neutral knowledge structure so that ANY AI coding agent reading the files can understand the project AND knows the protocol for keeping the knowledge alive. Two modes:

- **GREENFIELD** — empty/new project. Clean bootstrap with templates.
- **BROWNFIELD** — existing project with prior history. Sweeps up everything that exists (auto-memory, prior CHANGELOG, README, CLAUDE.md, tool-specific rule files, ad-hoc notes) and folds it into the new structure retroactively. Nothing is lost; nothing is duplicated.

## Trigger

Invoke when:
- Starting a new project (greenfield)
- Retrofitting an existing project that has knowledge scattered across auto-memory, README, ad-hoc notes (brownfield)
- A project has tribal knowledge that needs to become persistent
- Switching between agents and continuity is breaking

## Output structure (both modes)

```
<project-root>/
├── AGENTS.md          # Source of truth — what the project IS + agent protocol
├── CLAUDE.md          # Single line: @AGENTS.md (Claude Code reads this)
├── CHANGELOG.md       # Append-only journal (every meaningful change)
└── _System/
    ├── INDEX.md       # Map of reference docs
    └── HISTORY.md     # (brownfield only) condensed history reconstructed from sources
    └── (other reference docs as needed)
```

## Step 1 — Detect mode

Run these checks:

| Check | What to look for |
|---|---|
| `AGENTS.md` exists at project root | If yes — abort, ask user if they want to refresh sections instead |
| `CHANGELOG.md` exists | brownfield signal |
| `CLAUDE.md` / `CLAUDE.local.md` exists | brownfield signal |
| `README.md` exists with content | partial brownfield signal |
| Agent auto-memory folder has content (e.g. `~/.claude/projects/<slug>/memory/`) | brownfield signal |
| `_System/` or `docs/` directory has `.md` files | brownfield signal |
| `.cursor/rules/`, `.cursorrules`, `.github/copilot-instructions.md`, existing `AGENTS.md` in subdir | brownfield signal |
| Tool-specific notes: `NOTES.md`, `TODO.md`, `ARCHITECTURE.md`, `DECISIONS.md` | brownfield signal |

**Decision:**
- ZERO brownfield signals → GREENFIELD mode
- ANY brownfield signal → BROWNFIELD mode

State your detection result to the user before proceeding.

## Step 2 (GREENFIELD) — Clean bootstrap

1. Examine the project (package.json / pyproject.toml / Cargo.toml / etc. for build/test commands).
2. Generate `AGENTS.md` from the template below (sections 1-4 customized, section 5 verbatim).
3. Generate `CLAUDE.md` with single line: `@AGENTS.md`.
4. Generate `CHANGELOG.md` from the template — header + first bootstrap entry.
5. Generate `_System/INDEX.md` if `_System/` doesn't exist.
6. Stage and commit: `git add AGENTS.md CLAUDE.md CHANGELOG.md _System/INDEX.md && git commit -m "chore: bootstrap AGENTS.md knowledge protocol"`.

## Step 3 (BROWNFIELD) — Retroactive ingestion

The goal: no existing knowledge is lost. Distribute it across the new structure based on what kind of knowledge it is.

### 3.1 — Inventory existing sources

Read all of these (those that exist):

**In the project:**
- `README.md`, `README.txt`
- `CLAUDE.md`, `CLAUDE.local.md`
- existing `AGENTS.md` (if in a subdir or different name like `AGENT.md`)
- existing `CHANGELOG.md`
- `_System/*.md`, `docs/*.md`
- `NOTES.md`, `TODO.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `PLAN.md`
- `.cursor/rules/*`, `.cursorrules`
- `.github/copilot-instructions.md`
- `.aider.conf.yml` instructions sections

**In the agent's user dir** (if applicable — e.g. Claude Code auto-memory):
- Read auto-memory files for this project.
- Note: only project-relevant content goes into AGENTS.md/_System. Agent-personal entries (user profile, communication style) STAY in auto-memory — those are about how to work with the user, not about the project.

### 3.2 — Classify and route each piece of knowledge

| Knowledge type | Destination |
|---|---|
| What the project IS, build/test commands, conventions, "always/never" rules | AGENTS.md sections 1-5 |
| Historical events with dates (decisions, migrations, refactors, incidents) | CHANGELOG.md as **retroactive entries** with dates from source |
| Detailed reference docs (architecture diagrams, code maps, sequence flows, design specs) | `_System/<topic>.md`, indexed in `_System/INDEX.md` |
| Condensed history reconstructed from sources without clear dates | `_System/HISTORY.md` (brownfield only) |
| Tool-specific personality/style rules (Cursor rules, Copilot instructions) | AGENTS.md § 5 (Conventions), generalized |
| Existing CHANGELOG entries | Preserved verbatim at the top of new CHANGELOG.md (BEFORE the new bootstrap entry) |
| Auto-memory project knowledge | Promote to AGENTS.md or `_System/` |
| Auto-memory agent-personal (user profile, communication style) | LEAVE in auto-memory — that's agent-personal, not project knowledge |

### 3.3 — Write the new files

Use the AGENTS.md template below. Customize sections 1-5 from the inventory. Section 6 (Agent Protocol) is verbatim.

For CHANGELOG.md — a special brownfield format that preserves the old CHANGELOG verbatim BELOW the new bootstrap entry:

```markdown
# CHANGELOG — <project>

> Append-only journal. ...

---

## <YYYY-MM-DD HH:MM> — init-agents (BROWNFIELD retrofit)
- Changed: bootstrapped AGENTS.md protocol on existing project
- Why: vendor-neutral persistence; sweeping prior knowledge into the new structure
- Files: AGENTS.md (new), CLAUDE.md (new/updated), CHANGELOG.md (this), _System/HISTORY.md (new — reconstructed history)
- Sources ingested: <list each file/path>
- Status: done
- Notes: prior CHANGELOG entries preserved below this entry verbatim.

---

# Prior history (preserved from existing CHANGELOG.md)

<verbatim copy of existing CHANGELOG content, if any>
```

**`_System/HISTORY.md`** (brownfield only):
- Condensed narrative reconstruction of the project's history from sources that lacked dates.
- Format: 1-paragraph project origin, then bullet timeline of major decisions/migrations/incidents.
- Cite source for each bullet.

### 3.4 — DO NOT delete sources

The original `README.md`, `NOTES.md`, etc. STAY where they are. AGENTS.md references them, but they remain canonical for their original purpose.

The ONE exception: if `CLAUDE.md` already exists, REPLACE its content with `@AGENTS.md` (one line). Its old content has been ingested into AGENTS.md. If the user wants to preserve the old CLAUDE.md verbatim, they can rename to `CLAUDE.local.md` first — agent should ask.

### 3.5 — Commit
```
git add AGENTS.md CLAUDE.md CHANGELOG.md _System/INDEX.md _System/HISTORY.md
git commit -m "chore: retrofit AGENTS.md knowledge protocol (brownfield)"
```

## Templates

### AGENTS.md template

```markdown
# AGENTS.md — <Project Name>

> Source of truth for any AI agent working on this project.
> Bootstrapped: <YYYY-MM-DD>
> Mode: <greenfield | brownfield-retrofit>

## 1. What this project is
<2-3 sentences. What it does, who it's for, why it exists.>

## 2. How to build / run / test
- **Install:** `<command>`
- **Run:** `<command>`
- **Test:** `<command>`
- **Lint:** `<command>`

## 3. Architecture at a glance
<5-10 bullets. Where the entry point is, key dirs, important modules.>

For deeper detail, see:
- `_System/INDEX.md` for the catalog of reference docs

## 4. Conventions & rules
- <Project-specific "always do X">
- <Project-specific "never do Y">
- <Style choices, naming patterns>

## 5. 🔄 Agent Protocol — READ THIS FIRST EVERY SESSION

### A. Session Start
1. Read `CHANGELOG.md` — last 50 lines for recent context.
2. Scan `_System/INDEX.md` — know what reference docs are available.
3. State what you understood in 1-2 sentences before acting.

### B. During Work — log MILESTONES, not every edit
Append to `CHANGELOG.md` ONLY for:
- Completed logical task ("fixed auth race condition", not "edited 3 lines")
- Architectural decision (with alternatives rejected)
- Breaking change to public API/interface
- User-facing behavior change
- Successful debugging conclusion (root cause found)

Format:
```
## YYYY-MM-DD HH:MM — <agent-name>
- Changed: <one line>
- Why: <one line>
- Files: <path:line>[, <path:line>...]
- Status: done | in-progress | blocked | rejected
```

If you decided NOT to do something — log with `Status: rejected` and the reason.

**When CHANGELOG passes ~500 lines** → invoke the `consolidate-changelog` skill. Semantic compression preserves meaning while shedding transient detail.

### C. Reference Docs
If you uncover architecture or non-obvious behavior worth keeping:
- Create/update a doc under `_System/`
- Add a one-liner to `_System/INDEX.md`

### D. Session End
- `git add CHANGELOG.md`
- `git commit -m "chore: session checkpoint"`

### E. Universal Rules
- Never edit AGENTS.md silently — architecture changes need the user's explicit approval.
- Never delete CHANGELOG entries — append-only.
- Match the project's language.
- One source of truth — don't duplicate info from AGENTS.md elsewhere.

## 6. References
- Recent changes: `CHANGELOG.md`
- Reference docs: `_System/INDEX.md`
```

### CHANGELOG.md template (greenfield)

```markdown
# CHANGELOG — <Project Name>

> Append-only journal. Every meaningful change gets an entry.
> Format: see AGENTS.md § 5.B
> Never delete entries. Correct mistakes with a NEW entry.

---

## <YYYY-MM-DD HH:MM> — init-agents (greenfield bootstrap)
- Changed: bootstrapped AGENTS.md knowledge protocol
- Why: vendor-neutral, self-perpetuating context across AI agents
- Files: AGENTS.md, CLAUDE.md, CHANGELOG.md
- Status: done
```

### _System/INDEX.md template

```markdown
# _System/ — Reference Docs Index

> Detailed reference docs for this project. Agents read on demand, not at session start.
> Add a one-liner here whenever you create a new doc in _System/.

## Existing docs
<!-- agents append entries below -->
```

## What this skill does NOT do

- Does NOT install hooks (separate setup in `~/.claude/settings.json`).
- Does NOT delete original source files (README, NOTES, etc.).
- Does NOT touch project source code.
- Does NOT modify `.gitignore`.
- Does NOT delete or modify auto-memory's agent-personal entries — those serve a different purpose.
