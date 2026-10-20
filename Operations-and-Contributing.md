# Operations and contributing

## Deployment topology

The reviewed v0.4.1 Compose topology has four services:

| Service | Responsibility |
| --- | --- |
| injecticide-web | Browser assets, FastAPI, endpoint tests, map validation/planning and read-only research-news client |
| injecticide-skill-sandbox | Static artifact inspection on an internal scanner network |
| injecticide-research-mcp | Approved-source collector, SQLite research catalog and operator-local MCP |
| injecticide-nginx | Reverse proxy |

The web app joins the scanner and research networks for their respective APIs. The research collector does not share the scanner's enforcement catalog. The canvas itself runs in the browser; it needs no separate container. See the checked-in [Compose topology](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docker-compose.yml).

## Release baseline and validation

The production version and commit were checked on October 20, 2026: **0.4.1 / 92494d0**. This is a dated observation, not a live status badge. Verify `/api/app/version`, the deployment marker and container health for current state.

The existing Azure **Injecticide-CI-CD** pipeline validates tests, Compose and container builds; accepted master changes pass through a production approval before the Pi deployment/health gate. The production process can temporarily stop the stack while rebuilding. A Git push alone is not evidence that production is updated.

Reference release: [PR #45](https://github.com/Mr-GraphnStaff/Injecticide/pull/45), [pipeline 808](https://dev.azure.com/DAF-TECH/2a547add-01ad-454b-8b55-35c98e76eb53/_build/results?buildId=808). The release's production-origin browser checks exercised downloads, map editing, planning, navigation and light/dark narrow layouts. They did not validate external vendor controls or execute a mapped test plan.

## Contribution protocol

Read the current [AGENTS.md](https://github.com/Mr-GraphnStaff/Injecticide/blob/master/AGENTS.md) before contributing. It governs verified research, deterministic detectors, modular code, commits and major-change acceptance. Proposed research must use reputable external evidence; uncertain claims must be labeled **STATUS: UNKNOWN — UNVERIFIED**.

Useful validation entry points:

```sh
python -m pip install -r requirements.txt
python -m pip install -r research_mcp/requirements.txt
python -m pytest -q
docker compose config --quiet
```

Browser checks and their prerequisites are documented in [the playground source guide](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docs/architecture-playground.md). Passing source tests alone does not verify deployment, UI behavior, host memory enforcement or vendor interoperability.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Plan generated, but no results on map | Expected at this baseline: suggestions are **Not run**; execution/evidence attachment is backlog #47 |
| Cannot find plan | Scroll below the canvas/editor to **Your map -> Your test plan** |
| Adding cards fails on a LAN HTTP address | Use the HTTPS application or localhost; component IDs currently use a secure-context browser API |
| Diagram AI prints long identifiers/hash | Known export issue [#46](https://github.com/Mr-GraphnStaff/Injecticide/issues/46); verify diagram readability and connections |
| Imported JSON rejected | Check schema version, IDs, connection endpoints, allowed fields and map budgets |
| Scan looks clean but coverage is partial | Review unsupported/limited files before making a go/no-go decision |
| Research source is configured but missing/stale | Inspect source errors, scope/budget limits and collector status |
| Endpoint report disappears after restart | Test sessions are in process memory; download required reports before losing the session |

## Report feedback

Use [GitHub Issues](https://github.com/Mr-GraphnStaff/Injecticide/issues). For bugs include version/commit, steps, expected vs actual behavior and redacted evidence. For features describe the user decision or task it would enable. Keep credentials and private artifacts out of public tickets.

The observation-period backlog currently includes [diagram IDs #46](https://github.com/Mr-GraphnStaff/Injecticide/issues/46) and [map execution #47](https://github.com/Mr-GraphnStaff/Injecticide/issues/47). A backlog ticket is not an implementation commitment.

## Keep the wiki current

The GitHub wiki is a separate Git repository (`Injecticide.wiki.git`). Updating application source does not update it automatically.

For each user-visible release:

1. Verify the actual release/commit and source behavior.
2. Update changed task guides, limits, UI labels and the dated baseline.
3. Keep implemented behavior separate from proposals and backlog.
4. Check page navigation, source links and preserved legacy URLs.
5. Publish the wiki and verify the rendered pages. Wiki-only edits do not require redeploying the application.

No automatic wiki synchronization has been installed by this refresh.
