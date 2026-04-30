# Standard Agent Template

The canonical template for creating task-based agents in this workspace.

## What's Inside

```
agents/standard-agent/
├── AGENT.md          ← Mission, goals, KPIs, input/output contracts, boundaries
├── HEARTBEAT.md      ← Operating loops: daily cycle, weekly review, monthly review
├── MEMORY.md         ← Agent-local learnings (updated during reviews)
├── RULES.md          ← Boundaries, handoffs, sync safety, shared knowledge rules
├── skills/
│   └── _SKILL_TEMPLATE.md  ← Template for adding new skills
├── data/
│   └── imports/      ← Human drops data here (CSV, URLs, etc.)
├── outputs/          ← Agent writes results here
└── scripts/          ← Shell scripts for automation
```

## Why 5 Files, Not 15

The YouTube agent proved that agents with fewer files get maintained. More files = more places to update = more drift.

| File | Covers |
|------|--------|
| AGENT.md | Identity, mission, goals, KPIs, inputs, outputs, success criteria, non-goals |
| HEARTBEAT.md | Daily loop, weekly review, monthly review, escalation rules |
| MEMORY.md | What works, what doesn't, patterns, audience signals, process improvements |
| RULES.md | Boundaries, handoffs, shared knowledge rules, sync safety |
| skills/*.md | One file per skill — purpose, process, inputs, outputs, quality bar |

## Design Principles

1. **One agent = one mission.** If it needs two missions, it's two agents.
2. **Markdown-first.** Human-readable, sync-safe, version-controllable.
3. **Skills serve goals.** If a skill doesn't map to a goal in AGENT.md, delete it.
4. **Agents learn.** MEMORY.md is updated during weekly reviews with confirmed patterns.
5. **Clear handoffs.** RULES.md defines when the agent stops and the human/orchestrator starts.
6. **Platform-agnostic.** The template works with Claude Code, Gemini CLI, Codex, or any LLM runtime.
7. **Sync-safe.** Date-prefixed outputs, no in-place overwrites, runtime state in `.local/`.
8. **English system files.** AGENT.md, RULES.md, HEARTBEAT.md, skills/*.md are written in English so the template stays portable. Outputs follow the target audience's language.

## Built-In Rules

The template ships with five non-negotiable rules in `RULES.md`. Read them before activating an agent:

| Rule | What it does |
|------|--------------|
| **Language** | Keeps system files in English; outputs in the audience language. |
| **Feedback Handling** | Recurring task feedback goes into the relevant `skills/*.md` file (with Why + How to apply), never into scattered memory notes. |
| **Mass Send Approval** | Any outbound message reaching >1 person needs final-content + recipient-count + explicit approval. No exceptions. |
| **Sensitive Data** | Public-facing outputs (slides, posts, demos) never use real names + internal decisions; use a fictional analog. |
| **Deployment Security** | Every Vercel/Netlify/server deploy follows a deny-by-default + secrets + post-deploy-curl checklist. |

## Sync Convention

| Folder | Synced? | Why |
|--------|---------|-----|
| agents/ | Yes | Agent specs, skills, memory, outputs |
| knowledge/ | Yes | Shared reference material |
| journal/ | Yes | Shared memory across agents |
| orchestrator/ | Yes | Human priorities |
| .local/ | No | Runtime state, cache, temp files |

## How to Create a New Agent

See `NEW_AGENT_BOOTSTRAP.md` for the step-by-step guide.
See `AGENT_CREATION_CHECKLIST.md` for the verification checklist.
