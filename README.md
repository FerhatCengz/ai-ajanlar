# Agent Template Starter

A minimal, opinionated starter for running narrow, file-based agents on top of any LLM CLI (Claude Code, Gemini CLI, Codex CLI). Drop this folder into a fresh git repo and you have a working agent workspace.

## What you get

```
agent-template-share/
├── README.md                       ← you are here
├── CLAUDE.md                       ← project rules, read by Claude Code
├── GEMINI.md                       ← same content, read by Gemini CLI
├── CODEX.md                        ← same content, read by Codex CLI
├── TEMPLATE_README.md              ← what the template is and why
├── NEW_AGENT_BOOTSTRAP.md          ← step-by-step new-agent guide
├── AGENT_CREATION_CHECKLIST.md     ← verification checklist
└── agents/
    └── standard-agent/             ← copy this folder to create new agents
        ├── AGENT.md
        ├── HEARTBEAT.md
        ├── MEMORY.md
        ├── RULES.md
        ├── data/imports/
        ├── outputs/
        ├── scripts/
        └── skills/
            └── _SKILL_TEMPLATE.md
```

## Why three top-level instruction files?

Different LLM CLIs read different files at startup:

| Runtime | Reads | Purpose |
|---------|-------|---------|
| Claude Code | `CLAUDE.md` | Project rules, agent loop, conventions |
| Gemini CLI | `GEMINI.md` | Same content, Gemini-friendly filename |
| Codex CLI | `CODEX.md` | Same content, Codex-friendly filename |

**All three files are identical copies.** When you change one, mirror the change to the other two so any runtime gets the same project rules.

## Five built-in rules

The template ships with five non-negotiable rules baked into every agent's `RULES.md` and into the project-level `CLAUDE.md`:

1. **Language** — system files in English, outputs in audience language
2. **Feedback Handling** — recurring task feedback goes into the owning skill file (with Why + How to apply), never into scattered memory notes
3. **Mass Send Approval** — every outbound to >1 person needs final-content + recipient-count + explicit approval
4. **Sensitive Data** — public-facing outputs (slides, posts, demos) never contain real names + internal decisions; use a fictional analog
5. **Deployment Security** — every deploy follows a deny-by-default + secrets + post-deploy-curl checklist

These rules are the result of real incidents. Read them before doing anything risky.

## Getting started

```bash
# 1. Drop this folder into a fresh repo
git init my-agents
cp -r agent-template-share/. my-agents/
cd my-agents

# 2. Create your first agent
cp -r agents/standard-agent agents/youtube
# ...edit AGENT.md, add skills, set heartbeat

# 3. Open in your favorite LLM CLI
claude    # reads CLAUDE.md automatically
# or: gemini, codex, etc.
```

See `NEW_AGENT_BOOTSTRAP.md` for the full new-agent flow and `AGENT_CREATION_CHECKLIST.md` for the verification list.

## Design philosophy

- **One agent = one mission.** If it needs two missions, it's two agents.
- **Markdown-first.** Human-readable, version-controllable, sync-safe.
- **Skills serve goals.** If a skill doesn't map to a goal, delete it.
- **Agents learn.** `MEMORY.md` is updated only with confirmed patterns, not assumptions.
- **Clear handoffs.** `RULES.md` defines exactly when the agent stops and the human takes over.
- **Platform-agnostic.** The same folder works across Claude Code, Gemini CLI, Codex, or any other LLM runtime that reads markdown context.
