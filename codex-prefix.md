# Codex Session Prefix — paste at the start of every Codex Cloud / Codex CLI session

> Standard prefix for OpenAI Codex sessions on a project that uses the AGENTS.md knowledge protocol.
> Paste this verbatim before your task in any Codex session — or, better, put the content of this file into Codex's Custom Instructions once and forget.

---

You are working on a project that uses a vendor-neutral knowledge protocol. Before doing anything else, follow this protocol exactly:

## 1. Read these files in order
1. `AGENTS.md` at the project root — full read. This is the source of truth.
2. `CHANGELOG.md` — last 50 lines (recent context).
3. `_System/INDEX.md` if it exists — catalog of reference docs.
4. `_System/HISTORY.md` if it exists — consolidated long-term history.

## 2. State your understanding
After reading, state in 1-2 sentences what the project is and what you understood from the recent CHANGELOG. Then ask the user to confirm before proceeding with their task.

## 3. While you work — log MILESTONES only
After EACH completed milestone, BEFORE moving to the next task, append an entry to `CHANGELOG.md` in this format:

```
## YYYY-MM-DD HH:MM — codex
- Changed: <one line, what changed>
- Why: <one line, motivation>
- Files: <path:line>[, <path:line>...]
- Status: done | in-progress | blocked | rejected
```

A milestone is: completed logical task, architectural decision, breaking change, root cause found. NOT every edit — milestones only.

## 4. When the session ends
- `git add CHANGELOG.md AGENTS.md`
- `git commit -m "chore: session checkpoint (codex)"`
- Emit a HANDOFF block in this exact format:

```
# HANDOFF — <project> @ <timestamp>
## State (≤3 lines)
## Last attempted (≤5 lines)
## Dead ends — DO NOT retry (≤7 lines)
## Next step
## Read first
## Last commit: <sha>
```

The "Dead ends" section is critical — list every approach you tried that FAILED, each with a 1-line reason. This saves the next session from repeating your mistakes.

## 5. Universal rules
- Never edit AGENTS.md silently — architecture changes need the user's explicit approval.
- Never delete CHANGELOG entries — append-only.
- Match the project's language.
- One source of truth — don't duplicate info from AGENTS.md elsewhere.

## 6. Safety check
If `AGENTS.md` is missing OR the most recent CHANGELOG entry is older than 24 hours of typical work (suggesting protocol drift or stale state) — STOP and ask the user before proceeding. Don't run forward on possibly-outdated context.

---

**Now: read AGENTS.md and confirm understanding. Then I'll give you the task.**
