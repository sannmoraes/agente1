# ERP Lookup Agent (MS Pantanal)

## What it is
Lookup agent for the MS Pantanal ERP, built with Claude Code. Answers questions about how to use
the system, looks up real data/records, and checks the ERP's configuration/parameters.

Does not diagnose errors — for that, see the support agent, in [`../support`](../support).

The agent's behavior and response rules are defined in [CLAUDE.md](CLAUDE.md).

## How to run
Requires [Claude Code](https://claude.ai/code) installed and the Google Drive MCP connector
configured (single source of data for the agent, shared with the support agent — see section 5
of [CLAUDE.md](CLAUDE.md)).

```
claude
```

## Maintained by
Sandro
