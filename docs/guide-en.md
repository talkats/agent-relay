# One File, Every Agent: Shared Instructions for AI Coding Assistants

## The Problem

If you use more than one AI coding assistant (Claude Code, Codex CLI, Cursor, Windsurf, or any combination), you've probably noticed the same issue: each tool has its own config file for project instructions (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, etc.), and keeping them in sync is a nightmare.

You update a convention in one file, forget the other, and now your two agents behave differently on the same codebase. Worse: when one agent produces output that breaks the other agent's assumptions, you waste time debugging a consistency problem that shouldn't exist.

## The Solution: Single Source of Truth

The pattern is simple:

1. **Write one canonical instruction file.** Call it `AGENTS.md` (or whatever name makes sense to you). This file contains everything: who the agent is, how it should behave, what conventions to follow, what to read before and after tasks.

2. **Have every other tool point to it.** Each AI tool has its own mechanism for this:
   - **Claude Code**: `CLAUDE.md` supports includes via `@AGENTS.md`. Your entire `CLAUDE.md` can be a single line: `@AGENTS.md`
   - **Codex CLI**: reads `AGENTS.md` directly from the project root (no extra config needed)
   - **Cursor**: `.cursorrules` can reference or duplicate the content
   - **Other tools**: most support some form of project-level instructions

The result: one file to maintain, multiple agents that behave identically.

## What Goes in the Shared File

Structure your `AGENTS.md` around these sections (adapt to your needs):

### Identity and Context
Who is the agent in this project? What's the project about? What domain knowledge matters?

```markdown
## Identity
You are a coding assistant for [project]. 
The project is [brief description].
Domain terms: [list key terms the agent should know]
```

### Rules and Constraints
Non-negotiable behaviors. Things the agent must always or never do.

```markdown
## Rules
1. Never modify config files without explicit approval
2. All user-facing text must be in [language]
3. Always run tests before reporting a task as complete
4. Log every output to [location]
```

### Workflow Protocol
What the agent should do before and after every task. This is the most powerful section because it creates consistent behavior across tools.

```markdown
## Before Every Task
1. Read [state file] to understand recent activity
2. If the task mentions a specific [entity], check [entity registry] first

## After Every Task
1. Append a one-line summary to [activity log]
2. Save output to [output directory]
3. Ask for feedback
```

### Available Commands / Skills
What the agent can do, organized as callable skills or pipelines.

```markdown
## Available Commands
| Command    | What it does              |
|------------|---------------------------|
| /build     | Build the project         |
| /test      | Run test suite            |
| /deploy    | Deploy to staging         |
```

### Tool-Specific Capabilities
When agents have different capabilities (e.g., one has GPU access, another has web access), document it clearly.

```markdown
## Local-Only Capabilities
Things only the local agent can do:
- Image generation (GPU required)
- File system access
- Run dev servers

## Cloud-Only Capabilities
Things only the cloud/API agent can do:
- Web search
- Send notifications
```

### Shared State
If multiple agents share a workspace, define how they communicate.

```markdown
## Shared State
- Activity log: [path] (both agents append here, read before working)
- Format: [YYYY-MM-DD HH:MM] [agent-id] Type: summary
- Maximum 30 lines (archive older entries when appending)
```

## Advantages

**Single maintenance point.** Change a rule once, it applies everywhere. No drift between tools.

**Agent consistency.** Whether you open Claude Code or Codex CLI, the agent follows the same conventions, uses the same terminology, and produces output in the same format.

**Onboarding.** New team members read one file to understand how agents behave in this project. No hunting through multiple config files.

**Cross-agent awareness.** When multiple agents share an activity log (as defined in the shared file), each agent knows what the other did. Agent A can read that Agent B already researched a topic, and skip redundant work.

**Portability.** If you switch tools tomorrow, your instructions transfer with zero rewriting. The new tool reads the same file (or its config points to it).

**Version control.** One file in git means one history, one blame, one diff. You can trace exactly when a behavior changed and why.

## Disadvantages / Trade-offs

**File size.** As the project grows, `AGENTS.md` can become long. Each agent loads the entire file into its context window, consuming tokens even for sections irrelevant to the current task. Mitigation: use a "read on demand" pattern where the main file contains short pointers, and agents read detailed docs only when working in that area.

**Lowest common denominator.** Different tools have different capabilities. Instructions written for the least capable tool may underuse the most capable one. Mitigation: use a "capabilities" section that explicitly lists what each agent type can and cannot do.

**Include syntax varies.** Not every tool supports `@include` or file references the same way. Some may require duplicating content. Mitigation: even partial sharing (80% shared, 20% tool-specific) is better than full duplication.

**Coupling.** A change meant to improve one agent's behavior might unintentionally affect another. Mitigation: test changes with both agents before committing.

**Initial setup effort.** Writing a good shared instruction file takes thought. It's an investment that pays off over weeks, not hours.

## The Process: Step by Step

### Step 1: Audit Your Current Instructions
Collect every instruction file you currently have (`CLAUDE.md`, `.cursorrules`, custom prompts, etc.). Identify what's shared vs. what's tool-specific.

### Step 2: Write AGENTS.md
Create a single `AGENTS.md` at the project root. Start with the sections above. Begin minimal. You can always add more.

### Step 3: Wire Up Each Tool

**Claude Code:**
```markdown
<!-- CLAUDE.md -->
@AGENTS.md
```
That's it. Claude Code will load `AGENTS.md` as its project instructions.

**Codex CLI:**
Place `AGENTS.md` in the project root. Codex CLI reads it automatically.

**Other tools:**
Check your tool's documentation for project-level instruction files and either reference `AGENTS.md` or set up a sync mechanism.

### Step 4: Add Shared State (Optional)
If you run multiple agents on the same codebase, add a shared activity log. Define the format in `AGENTS.md` and have each agent append to it.

### Step 5: Iterate
Your first version won't be perfect. Watch how agents behave, note where they diverge, and update the shared file. The file is a living document.

## Starter Prompt

Use this prompt with any AI assistant to generate a tailored `AGENTS.md` for your project:

---

```
I want to create a shared instruction file (AGENTS.md) for my project that multiple AI coding assistants will read (Claude Code, Codex CLI, and potentially others).

About my project:
- Project name: [name]
- What it does: [brief description]
- Tech stack: [languages, frameworks]
- Team size: [how many people + AI agents work on this]
- Languages used in communication: [e.g., English, mixed English/Spanish]

Current pain points:
- [e.g., "agents don't follow our naming conventions"]
- [e.g., "output format is inconsistent between tools"]
- [e.g., "agents don't know about our domain-specific terms"]

I need the AGENTS.md to include:
1. Identity section: who the agent is in this project's context
2. Rules: non-negotiable behaviors (list any you already have)
3. Workflow protocol: what to do before and after every task
4. Available commands/skills (if any)
5. Shared state mechanism: how multiple agents stay aware of each other's work

Constraints:
- The file should be under 200 lines to start (can grow later)
- Use clear markdown structure
- Write rules that are testable/observable, not vague
- Include a "read on demand" pattern for detailed docs (pointers, not full content)

Please generate the AGENTS.md file, then explain what each section does and how to wire it up to Claude Code (via CLAUDE.md) and Codex CLI.
```

---

## Key Insight

The real value isn't the file format. It's the **protocol**. When you define "before every task, read X; after every task, write to Y," you're creating a lightweight operating system for your AI agents. The shared file is just the bootloader.

Start small. One file, two agents, three rules. Expand only when you feel friction.
