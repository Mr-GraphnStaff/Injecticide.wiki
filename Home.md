# Injecticide

<img src="https://raw.githubusercontent.com/Mr-GraphnStaff/Injecticide/92494d086e26feb4a9d94feca17a3cf7a9b20542/webapp/static/images/daf-tech-sphere.png" alt="DAF-TECH" width="64" height="64">

**Another DAF-TECH Product**

Bring evidence to AI security reviews: test model responses, inspect skill and plugin packages, map system architecture and follow attributed research updates.

**Current published application: v0.19.4 (November 27, 2026).** [Plugin anatomy](Plugin-Anatomy) documents the new component inventory, discovery states, source links and report exports. [Implementation](https://github.com/Mr-GraphnStaff/Injecticide/pull/115) · [Verified production deployment](https://dev.azure.com/DAF-TECH/Injecticide/_build/results?buildId=1219).

**Historical documentation baseline for the older guides: v0.4.1, reviewed October 20, 2026.** [Source commit](https://github.com/Mr-GraphnStaff/Injecticide/commit/92494d086e26feb4a9d94feca17a3cf7a9b20542). These pages describe implemented behavior at that baseline; they do not promise complete risk coverage.

[Open Injecticide](https://injecticide.daf-tech.com) · [Getting started](Getting-Started) · [Report a bug or feature idea](https://github.com/Mr-GraphnStaff/Injecticide/issues)

## Choose the task

| Task | Where to go | What you get |
| --- | --- | --- |
| Send test prompts to a configured LLM endpoint | [Testing and scanning](Testing-and-Scanning) | Actual requests, model responses and detector-based results |
| Inspect a skill/plugin package | [Testing and scanning](Testing-and-Scanning) | Static findings, inventory, coverage and governance evidence |
| Draw an AI system and identify what to test | [Architecture playground](Architecture-Playground) | A declared map and suggested tests, all initially **Not run** |
| Give a diagram AI your map | [Architecture playground](Architecture-Playground#export-to-an-ai-diagram-assistant) | A self-contained Markdown prompt |
| Query collected source updates | [Research MCP](Research-MCP) | Attributed snapshots, release records and collector status |

The architecture playground does **not** run its test plan or attach execution results to the map in v0.4.1. The testing console and static scanner are separate workflows.

## Guides

- [Plugin anatomy](Plugin-Anatomy): plugin parts, loading declarations, coverage limits and component-aware inspection in v0.19.4.

- [Getting started](Getting-Started): first visit and local setup.
- [Testing and scanning](Testing-and-Scanning): run an endpoint test or inspect a package; understand results.
- [Architecture playground](Architecture-Playground): build maps, generate plans and export diagram prompts.
- [Skill sandbox](Skill-Sandbox): boundaries, coverage and interpreting findings.
- [Research MCP](Research-MCP): collection, tools, news and source limitations.
- [Reference frameworks](Reference-Frameworks): keep the OWASP families and NIST governance distinct.
- [Operations and contributing](Operations-and-Contributing): topology, release checks and keeping documentation current.

## Historical feedback period (October 2026)

v0.4.1 is the observation baseline for the week starting October 20, 2026. Capture feedback in [GitHub Issues](https://github.com/Mr-GraphnStaff/Injecticide/issues), with a review planned around October 27.

- [Bug #46: long IDs and map hashes clutter AI-generated diagrams](https://github.com/Mr-GraphnStaff/Injecticide/issues/46).
- [Feature #47: execute architecture test plans and attach evidence to the map](https://github.com/Mr-GraphnStaff/Injecticide/issues/47).

These tickets are backlog items, not shipped fixes or delivery commitments.
