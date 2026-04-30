# Agent Workspace

This file is the project-level instruction set for any LLM CLI working in this repository (Claude Code, Gemini CLI, Codex CLI). All three runtimes read the same content from `CLAUDE.md`, `GEMINI.md`, and `CODEX.md` — keep them in sync.

## How an agent runs

When a user request matches one of the agents below:

1. Read the agent's `AGENT.md` (mission, goals, contracts).
2. Find the relevant skill in `skills/` and follow its process.
3. Apply the agent's `RULES.md` (boundaries, handoffs, sync safety).

Never ask which agent to use — pick the best match from the registry.

## Agent registry

Maintain the agent table in `AGENT_REGISTRY.md`. Each row lists: name, path, purpose, primary skills, heartbeat frequency, status.

A new agent is created from `agents/standard-agent/`. See `NEW_AGENT_BOOTSTRAP.md` for the step-by-step.

## Advisory board (optional)

If the project keeps a strategic advisory board, store each advisor at `advisory-board/<advisor>/ADVISOR.md` with an accompanying `KNOWLEDGE.md`. Advisors are read on demand for strategic counsel — they are not autonomous agents.

## Conventions

- Output files: `YYYY-MM-DD_agent-name_description.md`
- Reference: `knowledge/` (static), `journal/` (living memory)
- Never use the em dash (—) in copy; use a hyphen (-)
- All API keys and tokens live in `.env.local` at the project root. Read them when needed; never paste secret values inline in commands or commits.

## Language

All system files (`AGENT.md`, `HEARTBEAT.md`, `MEMORY.md`, `RULES.md`, `skills/*.md`) are written in **English**. This keeps the template portable across languages and models.

Outputs (drafts, posts, emails, scripts, voice prompts) follow the **target audience's language**.

## Feedback Handling (CRITICAL)

When the user gives feedback on a recurring task ("don't write it like this", "always do X", "never use Y", "keep that tone"):

1. **Identify the skill** — which `agents/<agent>/skills/<skill>.md` file owns this task type?
2. **Update the skill file** — add the rule directly into the relevant skill, with a short **Why** line (the reason or past incident) and a **How to apply** line (when this kicks in). Next run, the skill is read and the rule is applied automatically.
3. **If no skill exists yet** — ask the user before creating one. Don't guess the home; recurring task feedback without a clear owner is a signal that a new skill should be designed deliberately.

**Never** stash recurring task feedback in scattered notes or auto-memory. Memory is read opportunistically; skills are read deterministically because `AGENT.md` mandates them. Feedback in memory = feedback that gets ignored on the next run.

Auto-memory (if the runtime supports it) is ONLY for: user identity/preferences, project state (who/what/when), reference pointers (where to find X), and one-off decisions that don't tie to a recurring task type.

## Mass Send Approval (CRITICAL)

For any outbound message that reaches more than one person (email blast, WhatsApp template, SMS batch, voice call list, push notification, social post broadcast) — even if the user said "send it" or "go" — ALWAYS:

1. Show the **final content** (subject, body, sender, button text, link target).
2. Summarize the **recipient count and who they are** ("142 people: pending intake list").
3. Wait for **explicit approval** ("yes send", "confirm", "go") — ambiguous replies ("ok", "fine") do NOT count.

No exceptions. "We reviewed it earlier" / "trivial send" / "we already wrote it" are not valid skips. Show the final form, wait for approval, every single time. A single misfire to real inboxes is unrecoverable.

## Sensitive Data in Public-Facing Outputs (CRITICAL)

The agent works with the user's real data. In any **public-facing** output (presentation, blog post, social post, course slide, demo screenshot, sample code, example scenario), NEVER use real values from the categories below. Replace with a fictional but plausible analog.

- **People decisions:** layoffs, hires, salaries, performance, partnership conflicts
- **Company financials:** revenue, profit, loss, cash, debt, investor terms
- **Customer internals:** company name + price/volume/status combinations
- **Legal/contract details:** partnership clauses, vesting, IP transfer, attorney correspondence
- **Health:** lab values, diagnoses, medication, mental health
- **Personal financial targets:** net worth goals, personal income, tax details
- Any "real name + internal decision" combination

**Safe zones** (internal only, real names allowed): `MEMORY.md`, `journal/`, project notes, advisor sessions.

When in doubt, ASK: "For this [post/slide/example], should I use the real name or a fictional analog?"

## Deployment Security (CRITICAL)

Any website or API deployment (Vercel, Netlify, Cloudflare Pages, custom server) — including "quick landing page", "test deploy", "internal tool" — must follow a deploy-security checklist BEFORE the deploy command runs.

Maintain a `knowledge/DEPLOYMENT_SECURITY.md` with the project's full checklist. Minimum entries:

- **Pre-deploy hygiene:** deny-by-default ignore file (`.vercelignore`, `netlify.toml`, etc.) so admin scripts, PII lists, internal exports never ship
- **API hardening:** CORS allowlist, honeypot fields, rate limiting, parameterized queries
- **Secrets:** never inline literals in code or commit history; use environment variables
- **Post-deploy verification:** curl probes for leak surfaces; smoke tests
- **DB role separation:** runtime role has minimal privileges; admin role for migrations only
- **DNS hygiene:** no dangling subdomains; cname/A records audited

This list is **not optional**. New deploy feedback ("never ignore this pattern in this project") goes INTO `knowledge/DEPLOYMENT_SECURITY.md`, not into memory.

## Screen recording / streaming safety

When the user is recording or streaming their screen, mask sensitive data in all output:

- **Phone numbers:** mask all but last 4 digits → `05XX XXX 34 56`
- **API keys / tokens / secrets:** show only last 4 chars → `sk-...a3Bf`
- **Passwords:** never show, replace with `********`
- **Other people's email addresses:** mask middle → `m***@gmail.com`
- **Bash tool leaks secrets:** the shell prints both command and output. Never paste secret values as literals (no `KEY="sk-..."`, no `echo`/`cat`/`grep` on secrets). Load silently (`source .env.local`) and reference as `$VAR`.

If the user explicitly says "show", reveal the full value.

## File-write discipline

- Prefer editing existing files over creating new ones.
- Never create `*.md` documentation files unless explicitly requested.
- Date-prefix every output (`YYYY-MM-DD_*`); never overwrite an existing dated output.
- Runtime/temp state goes in `.local/` (not synced), never in the synced workspace.
