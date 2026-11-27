# Testing and scanning

The testing console contains two separate workflows. An API key is needed for endpoint tests, not for static package inspection.

## Test a model endpoint

1. Open **Testing & scanning** from the navigation or **Open testing & scanning** on the overview.
2. Select a saved endpoint if your operator has configured one, or use manual configuration.
3. Choose the target service. The UI supports Anthropic, OpenAI and Azure OpenAI.
4. Supply the required credentials and target settings. Choose a model accepted by that service/deployment; the wiki does not pin a universal model name.
5. Choose test categories/presets and any custom payloads. Review request/rate limits.
6. Click **Launch Attack** to run the selected prompts against your authorized target.
7. Watch **Security Assessment Results** for progress, responses and detector results. Once complete, use **HTML Report**, **JSON Export** or **CSV Export**.

This workflow makes real endpoint requests and can incur provider charges. A detector finding is a measured signal in that run; it is not proof of every possible downstream exploit. Retain target/model configuration, prompts, responses and detector evidence when assessing a finding.

Saved endpoint options expose selected metadata to the UI; configured secret values are resolved server-side. Manual credentials are submitted from the browser to the backend. Do not publish credential configuration or include secrets in bug reports.

## Inspect a skill or plugin package

1. Open the same console and follow **Go to package scanning**, or scroll to **Skill and plugin scan**.
2. Select the artifact and target runtime/profile. Use automatic selection when appropriate, then check the detected format in the report.
3. Supply optional governance evidence only when you have that evidence; a declaration alone is not verification.
4. Click **Scan Skill File/Bundle**.
5. Read coverage before interpreting findings: what was analyzed, what was skipped or limited, and any format errors.
6. Review the evidence for each finding and the separate governance/approval decisions. Preserve the report alongside the original artifact and hash if you need a later comparison.

The upload limit is **32 MiB** at this baseline. Internal file, archive and document-part limits can still produce partial coverage below that total. The scan does not install, import or execute uploaded code.

## Reading the outcome

| Report item | Interpretation |
| --- | --- |
| Finding with evidence | A bounded static rule or detector matched that content; inspect its context |
| Review / declared test input | Content needs review; it does not prove the represented action happened |
| Partial coverage / unsupported content | The scanner could not evaluate everything; this is not a clean pass |
| Governance approval/sandbox requirement | A separate policy recommendation; it is not a runtime enforcement mechanism |
| No finding | No applicable implemented detector matched the analyzed content; safety is not certified |

For a disputed scan, provide the original artifact through an appropriate private channel, artifact hash, selected runtime, scanner version and exact finding evidence. A pasted report alone cannot establish a replacement artifact-level verdict. See [scanner context behavior](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docs/scanner-context.md).

[Skill sandbox and limits](Skill-Sandbox) · [Architecture plans are separate](Architecture-Playground)

Source: [API and session/report handling](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/webapp/api.py), [UI](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/webapp/static/app.js), [configuration loader](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/webapp/config_loader.py).

## Plugin anatomy update — v0.19.4

Plugin reports now include **Overview → Plugin anatomy**, with component roles, declared triggers, source paths and discovery states. The inventory also appears in detailed Markdown and JSON exports. Declared instructions and resolved custom hook/server configurations join the existing inspection. Read [Plugin anatomy](Plugin-Anatomy) for scope, limits and release verification. This update does not establish runtime execution.
