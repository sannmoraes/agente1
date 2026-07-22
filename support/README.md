# ERP Support Agent (MS Pantanal)

## What it is
Technical support agent for the MS Pantanal ERP, built with Claude Code. Answers user questions
and diagnoses/responds to system errors, guiding the support call through to the actual operation
(issuing invoices, selling, purchasing, stock control, generating tax filings).

The agent's behavior, diagnostic mindset, and response rules are defined in
[CLAUDE.md](CLAUDE.md).

For usage/lookup questions (not errors), see the lookup agent, in
[`../lookup`](../lookup).

## How to run
Requires [Claude Code](https://claude.ai/code) installed and the Google Drive MCP connector
configured (single source of data for the agent — see section 9 of [CLAUDE.md](CLAUDE.md)).

```
claude
```

## Maintained by
Sandro
