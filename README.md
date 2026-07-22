# AI Agents for ERP Support (MS Pantanal)

Two AI agents built with [Claude Code](https://claude.ai/code) to support the technical support
team of an ERP system (MS Pantanal / Menthor Comercial): one focuses on **error diagnosis**, the
other on **fast lookup** of manuals, data, and system configuration. Both are internal tools for
the human support analyst — neither one talks directly to the end customer.

## Why this project exists

ERP technical support tends to lose time in two different ways: analysts who skip investigation
steps and jump to wrong conclusions, and time spent manually hunting for "where do I configure
this" or "what does this field do" in a system with hundreds of screens. The two agents in this
repository tackle each of those problems separately, instead of trying to make one generic agent
do both jobs poorly.

## Architecture

Neither agent has its own backend, database, or API. The stack is deliberately minimal:

- **Claude Code** as the agent runtime — the entire behavior is defined in a prompt
  (`CLAUDE.md`), not in code.
- **Google Drive** (via an MCP connector) as the single source of data/knowledge — manual PDFs,
  screenshots of system screens, and database query screenshots, all auto-classified by category
  as they come in.

That choice is deliberate: the value of this project is in the quality of the agent's reasoning
and response policy, not in infrastructure. See each agent's `implementation_plan.md` for the
full scoping rationale (what was done on purpose vs. what was deliberately left out of v1).

## The two agents

### [`support/`](support/) — Error diagnosis
Helps the analyst diagnose error tickets following a structured methodology:
- **Diagnostic Pyramid**: investigates bottom-up (User Operation → Registration/Master Data →
  ERP Configuration → Database → Development) instead of assuming it's a "system bug".
- **Mandatory checklist** before any hypothesis (company, user, module, exact error message,
  scope of the problem, recent changes, urgency).
- Never applies the fix itself — only guides the analyst, who decides and executes.
- Escalation to development requires evidence (error reproduced, screenshots, configuration and
  database already ruled out) — never escalates blind.

### [`lookup/`](lookup/) — Fast lookup
Answers usage, data, and system configuration questions, always citing the source (specific
document or screenshot), and never making up an answer when it can't find the information.
Explicitly does **not** diagnose errors — if the analyst brings a problem instead of a question,
it redirects to the support agent's workflow.

## How to run

Each agent is independent and runs from its own folder:

```
cd support && claude   # diagnostic agent
cd lookup  && claude   # lookup agent
```

Requires the Google Drive MCP connector configured, pointing at the data folder shared between
the two agents (see section 5/10 of each agent's `CLAUDE.md`).

## Maintained by
Sandro
