# AI architecture playground

**Build a map -> generate a test plan -> collect evidence separately.** In v0.4.1, the map does not execute tests or display live run results.

## Build your system

1. Open **Explore architecture** or the **Architecture analysis** navigation item.
2. Use **Starter map**, or choose **New map**.
3. Add components from the palette. Available kinds include people, LLM clients/apps, edge/WAF, AI gateways, models, agents/orchestrators, MCP servers, tools/APIs, skills/plugins, retrieval/RAG, memory/vector stores, code runners, data stores, human approvals, security controls and output destinations.
4. Select a card to edit its name, trust, data sensitivity and declared controls. LLM clients are distinct from people, models and agents.
5. Use **From**, **To** and **Add directed connection**. Select an affected component to edit/remove its connections and mark **Untrusted content** or **Allows writes** where applicable.
6. Move cards with the pointer, or focus a card and use arrow keys. Scroll to pan, use zoom or **Fit map**, and use **Undo/Redo** when needed.

A connection describes your declared topology. A model gateway does not automatically cover a separate MCP/tool branch. Control notes describe intent; they do not establish enforcement.

## Generate a plan and find it

Click **Generate test plan**. Scroll below the canvas/editor to **Your map -> Your test plan**. Suggestions explain why they apply, affected paths, evidence to collect and a suggested method. Use **Highlight on map** to locate the relevant nodes and connections.

Every suggestion starts **Not run**. There is no **Run plan** action in this version. Use the separate [testing/scanning console](Testing-and-Scanning) for supported tests; attaching those results to the map is [feature #47](https://github.com/Mr-GraphnStaff/Injecticide/issues/47).

Editing the map clears its plan. Generate a new plan after changes. The planner evaluates one shortest directed path per external/retrieval source and action/memory destination; it is not exhaustive threat or path analysis.

## Save and export

| Action | Output/use |
| --- | --- |
| Save locally / Load saved | Explicit browser-local storage on that origin/browser; not a server-side project |
| Export map / Import map | Versioned JSON of components and connections |
| Export test plan | JSON containing the map and suggested tests; not an executable test suite or results report |
| Export AI diagram prompt (.md) | A pasteable brief for an AI diagram assistant, including the complete current map |

## Export to an AI diagram assistant

1. Configure the map; generating a test plan is optional.
2. Click **Export AI diagram prompt (.md)**.
3. Open `injecticide-diagram-prompt.md` and paste the full contents into your chosen diagram assistant if it accepts text prompts.
4. Review its output against the source map: node count, arrow directions, branches, data labels and unverified controls.

The file contains instructions, map JSON, DAF-TECH text branding and, when a plan exists, up to 50 suggested-test annotations with omission counts. The download contacts no AI service. Pasting it into another service is a separate sharing action.

This is a prompt, not a native Lucidchart/draw.io import file. The downstream AI may miss labels or expose full IDs/hash in visible output. [Bug #46](https://github.com/Mr-GraphnStaff/Injecticide/issues/46) tracks the latter. IDs connect evidence to stable objects; the map hash identifies the exported map version. Neither is a security test result.

## Limits and alternatives

- 100 components; 200 connections; 256 KiB map request.
- Up to 500 suggestions; 20 displayed per page; additional suggestions are counted.
- Undo retains up to 30 edits.
- Data sensitivity is descriptive metadata, not an implemented severity score.
- **Open built-in scenario explorer** opens the original predefined profiles/scenarios. Those findings are also modeled, not live endpoint results.

Source: [canvas and Markdown export](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/webapp/static/pages/ArchitectureCanvas.jsx), [planner/schema](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/architecture_map.py), [source guide](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docs/architecture-playground.md).
