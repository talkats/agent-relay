# AGENTS.md Protocol — Starter Pack

Vendor-neutral knowledge protocol for AI coding agents (Claude Code, OpenAI Codex, Cursor, Aider, and any future tool that supports the `AGENTS.md` convention).

## The idea in one paragraph

Every project gets an `AGENTS.md` at its root — a single source of truth that any AI agent can read to understand the project AND that contains the protocol the agent should follow (read `CHANGELOG.md` at session start, log milestones during work, emit a handoff block at session end). Because the protocol lives IN the file, any agent from any vendor gets the same instructions automatically. Switching tools = zero onboarding cost.

## What's in this pack

```
starter-pack/
├── README.md                      # this file
├── skills/
│   ├── init-agents/SKILL.md       # bootstrap protocol in any project (greenfield + brownfield)
│   ├── handoff/SKILL.md           # clean session close-out with Dead-Ends section
│   └── consolidate-changelog/     # DREAM-style semantic compression when CHANGELOG grows
│       └── SKILL.md
├── settings-hooks-snippet.json    # 3 hooks: SessionStart / Stop / PreCompact
├── codex-prefix.md                # paste-ready prefix for OpenAI Codex sessions
└── user-CLAUDE.md.template        # optional user-level Session Hygiene rules
```

## How to install (Claude Code)

1. **Skills** — copy the three folders into `~/.claude/skills/` (Mac/Linux) or `C:\Users\<you>\.claude\skills\` (Windows).
2. **Hooks** — merge `settings-hooks-snippet.json` into your `~/.claude/settings.json` under the `hooks` key.
3. **User CLAUDE.md** — optional. Copy `user-CLAUDE.md.template` to `~/.claude/CLAUDE.md` and customize.
4. Restart Claude Code. Test in any project by typing `/init-agents`.

## How to use (day-to-day)

- **New project:** `/init-agents` — bootstraps `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `_System/INDEX.md` in ~30 seconds.
- **Existing project:** same command. The skill detects brownfield and sweeps existing knowledge (README, CLAUDE.md, `.cursorrules`, auto-memory, ad-hoc notes) into the new structure without deleting the originals.
- **End of session:** type `handoff` (or "סיים סשן" if you work in Hebrew). Get a ≤15-line block including `Dead ends — DO NOT retry`. Paste into the next session to resume without wasted re-tries.
- **CHANGELOG grows past ~500 lines:** `/consolidate-changelog` compresses old entries semantically into `_System/HISTORY.md`. Raw archive preserved.
- **Switching to Codex:** paste `codex-prefix.md` at the start of the Codex session (or add to Codex Custom Instructions once and forget).

## Guides

Full walkthrough of the AGENTS.md pattern, with pros/cons and a starter prompt:

- [English guide](docs/guide-en.md)
- [Hebrew guide / מדריך בעברית](docs/guide-he.md)

## Why this exists

I switched between Claude Code and Codex for months, and every switch cost me context. Auto-memory is vendor-locked; switching = starting from scratch. This protocol puts the knowledge in plain Markdown in git, so any agent — present or future — reads the same source of truth.

## License

Do whatever you want with it. Attribution appreciated but not required. If you improve it, share the improvement back.
