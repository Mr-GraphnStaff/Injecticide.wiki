# Research MCP and overview news

The research service collects approved public sources on a bounded recurring schedule and exposes queryable evidence through MCP. It is separate from the static scanner and cannot activate scanner rules.

## What it collects

The reviewed source registry includes standards and vendor documentation related to skills, plugins, project configuration and AI security. Shipped public GitHub-release connectors cover Codex, Claude Code, Gemini CLI, NVIDIA SkillSpector and Snyk Agent Scan. Approved web/feed collection handles other sources; a dedicated vendor API is not assumed.

A worker runs at startup and hourly by default. It tracks content hashes, retained snapshots, source attribution and fetch/coverage errors. A content change may be a baseline or cosmetic update, not a new security issue. Preprint inclusion is not peer review or exploit verification.

## Query tools

| MCP tool | Purpose |
| --- | --- |
| research_list_sources | Scopes, freshness, failures and frontier limits |
| research_search | Literal search of latest collected text |
| research_get_changes | Retained change records after a cursor; includes baselines |
| research_get_snapshot | Bounded source text, timestamp and hash |
| research_refresh_source | Queue an existing approved source ID |
| research_get_status | Worker health, last cycle and budgets |
| research_get_releases | Cached structured releases from approved APIs |

Tools do not accept arbitrary new crawl roots or modify the source registry. Source changes require operator review and service restart.

## Operator-local connection

On the deployment host, health is at `http://127.0.0.1:8200/health` and MCP is at `http://127.0.0.1:8200/mcp`. Loopback binding and Host/Origin validation are not a public identity system.

For an authorized operator on another computer, use an SSH tunnel to your deployment host:

```sh
ssh -N -L 8200:127.0.0.1:8200 operator@your-host
```

Then point a compatible HTTP MCP client at `http://127.0.0.1:8200/mcp` on that computer. Public exposure requires a separate reviewed access design.

## News on the overview

**Research updates** uses a bounded read-only news projection of recent releases and observed source changes. It shows collector/coverage state. It is not an unrestricted news feed, and it does not mean every configured source was fetched successfully or that an observed claim was verified.

## Limits and trust

Collection has request, response-size, time, scope, frontier and database budgets. Authentication walls, robots restrictions, oversized pages, unsupported content and network errors leave coverage gaps. Only a limited number of snapshots are retained; export evidence you need permanently.

Fetched text remains untrusted and is marked **STATUS: UNKNOWN — UNVERIFIED**. Attribution and hashes establish provenance/integrity records, not truth. There is no automatic package update, install, ruleset activation, vulnerability confirmation or paid LLM call in the collector.

See [service setup, exact budgets and current source behavior](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/research_mcp/README.md), [source registry](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/research_mcp/sources.json) and [API availability review](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/research_mcp/api_sources.json).
