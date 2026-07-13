---
name: handoff
description: Close out a session cleanly — sync CHANGELOG.md with milestone work in the current session, update AGENTS.md if architecture/conventions changed, and produce a structured handoff block (3 sections, ≤15 total lines) the user can paste into a fresh conversation to resume work without re-explaining. The handoff includes a critical "Dead ends" section listing approaches already tried and failed, so the next agent doesn't repeat them. Use when the context window is filling up (user sees the indicator getting full), before invoking /compact, when the user asks for a "handoff" or "wrap up session", or proactively if the agent senses the context is heavy and a clean break would help.
---

# handoff — Close-Out Session for Clean Resume

## Purpose

Produce the smallest useful message a user can paste into a fresh conversation to resume work — including what NOT to retry. The full state lives in AGENTS.md + CHANGELOG.md (which the next session auto-loads). The HANDOFF is the **pointer + guardrails**.

Trigger scenarios:
- Context window filling up (manual or proactive)
- Before `/compact` (use together — see § 6)
- End of a long session even if context isn't full
- User explicitly asks

## Procedure

### 0. Idempotency check (avoid double-handoff)
If the last CHANGELOG entry is less than 5 minutes old AND no new file changes occurred since (`git diff --quiet` returns clean except for CHANGELOG.md), then SKIP writing new entries — just regenerate and emit the HANDOFF block from the existing state. This prevents duplicate entries when handoff is invoked twice.

### 1. Verify CHANGELOG is current — but only milestones

The CHANGELOG.md is for **milestones**, not every edit.

A milestone-worthy entry is:
- A completed logical task (not "edited 3 lines" — "fixed the auth race condition")
- An architectural decision
- A breaking change to a public API/interface
- A user-facing behavior change
- A successful debugging conclusion (root cause identified, even if fix is pending)

If milestones from this session aren't logged → append now using the format from AGENTS.md § 5.B (or § 6.B depending on numbering).

### 2. Check AGENTS.md for needed updates

Did this session establish a new convention, change architecture, or invalidate something in AGENTS.md?
- If YES → update AGENTS.md (and log the update as a CHANGELOG entry).
- If NO → leave AGENTS.md alone.

If unsure, ask the user before editing AGENTS.md.

### 3. Stage + commit

```
git add CHANGELOG.md AGENTS.md
git commit -m "chore: session checkpoint (handoff)"
```

### 4. Generate the HANDOFF block — 3 sections

Output to chat (so user can copy-paste):

```markdown
# HANDOFF — <project-name> @ <YYYY-MM-DD HH:MM>

## State (≤3 lines)
<Where the work stands right now. What's done, what's in progress.>

## Last attempted (≤5 lines)
<What was just tried — the approach, what worked, what partially worked.>

## Dead ends — DO NOT retry (≤7 lines)
<Approaches tried that FAILED, each with a 1-line "why it failed".
Critical for debugging sessions. Empty list is fine if nothing failed.>

## Next step
<ONE concrete action — file:line, specific tool, or "user must decide X".>

## Read first
AGENTS.md, CHANGELOG.md last <N> entries[, specific files]

## Last commit: <short SHA>
```

### Rules for the HANDOFF

- **Total ≤15 lines.** State 3 + attempted 5 + dead ends 7 = 15. Plus 4 lines of headers/metadata.
- **Dead ends is the killer feature.** In debugging sessions, half the next agent's time is wasted re-trying failed approaches. List them.
- **No code snippets.** Reference file:line instead.
- **No re-explaining the project.** AGENTS.md does that.
- **"Next step" must be concrete.** Not "continue X" — "edit `path:line` to do Y" or "user must decide X before proceeding".
- **Match the project's language.** Keep section headers English for grep.

### 5. Tell the user

One line: *"HANDOFF ready. Copy the block above. Then /compact (or open fresh session and paste)."*

## Example — debugging session (the value case)

### Good handoff

```markdown
# HANDOFF — myapp @ 2026-05-08 16:45

## State
PATH bug fixed. Vendor DLLs partially unblocked. Join-Path bug remains in startup.bat:42.

## Last attempted
1. Unblocked vendor DLLs via Unblock-File — 18/20 worked, 2 still blocked (locked by AV).
2. Tried PowerShell elevation — same 2 DLLs locked.
3. startup.bat now passes through line 30, fails at Join-Path on line 42.

## Dead ends — DO NOT retry
1. Manual right-click Unblock per file — Windows Defender re-blocks on next run.
2. Adding -Force to Unblock-File — silently no-ops on AV-locked files.
3. Editing PATH inline in bat — quoting breaks on spaces in user dir.
4. Set-ItemProperty Zone.Identifier — requires admin, also AV-blocked.

## Next step
Edit startup.bat:42 — replace Join-Path with manual concatenation, escape spaces.

## Read first
AGENTS.md, CHANGELOG.md last 3 entries, startup.bat lines 30-50

## Last commit: a3f9c21
```

The next agent reads "Dead ends" and immediately doesn't waste 30 minutes re-trying Unblock-File variants.

### Bad handoff (no Dead ends section)

```markdown
## State
PATH fixed, vendor DLLs partial, Join-Path broken.

## Next step
Fix Join-Path.
```

Result: next agent retries Unblock-File. Wastes session and credits.

## 6. Pairing with /compact

`/compact` summarizes conversation history but loses chat-only nuance. Run handoff THEN `/compact`:
- handoff writes the durable state to disk (CHANGELOG + AGENTS.md + commit) and emits the block.
- The block in the chat survives compaction (recent + structured).
- If user opens fresh session, paste the block + agent reads AGENTS.md/CHANGELOG → full continuity.

## What this skill does NOT do

- Does NOT run `/compact` itself.
- Does NOT delete old CHANGELOG entries.
- Does NOT consolidate old entries — that's the `consolidate-changelog` skill.
- Does NOT modify auto-memory.
- Does NOT assume project has AGENTS.md — if missing, suggest `/init-agents` first.
