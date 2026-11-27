# Skill sandbox: architecture and coverage

The production scanner is an isolated static-inspection service. It examines uploaded artifacts and returns structured evidence; it does not execute the uploaded skill, install its dependencies or validate its runtime behavior.

## Service boundary

Production Compose sends scans from the web app to the `skill_sandbox` service over a private internal network. The scanner has a read-only container filesystem with temporary scratch storage, dropped capabilities, no privilege escalation, a PID limit and a configured 256 MiB memory cap. Resource limits must also be supported and enforced by the host; configuration alone is not proof.

The web API has an in-process fallback when `SKILL_SANDBOX_URL` is absent. That local fallback does not have the same container boundary. Avoid the old blanket claim that the scanner can never be imported in-process.

## What the report can establish

- Inventory and recognized package/runtime structure.
- Supported text/document extraction and deterministic rule matches.
- Evidence excerpts, risk/handling recommendations and coverage gaps.
- Artifact fingerprints and reported scanner/catalog metadata.

Scanner metadata at this documentation baseline reports version **0.2.1**. This is independent of application version **0.4.1**.

Binary/complex documents are not uniformly skipped or certified safe. Supported formats may have structured extraction; unsupported content or exhausted extraction budgets must remain visible as gaps. Read the actual coverage statement for each artifact.

## Contextual behavior

The scanner keeps JSON evidence within individual values. Recognized assertion/test inputs under `evals/` are retained for review rather than automatically treated as executed enterprise actions. This is bounded syntax recognition, not general understanding or an exemption for a package's author.

Targeted rules distinguish automatically offering a workflow step from executing it, bind secret-disclosure verbs to credential targets, and require skill-write evidence for self-modification rather than the phrase "post-execution" alone. Contact patterns remain Sensitive Data regardless of file path or corporate-looking domain.

See the maintained [context and evaluation-input guide](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docs/scanner-context.md). These rules can still produce false positives and false negatives.

## Separate the decisions

Static findings, coverage, runtime-readiness evidence and governance recommendations answer different questions. Removing a false match does not prove a guardrail runs or clear unrelated approval/sandbox requirements. A fingerprint does not authenticate an author or establish safety.

Use the report's current fields rather than the old wiki's blanket **Benign / Suspicious / Dangerous / Unknown** classification promise. A scan is evidence for review, not certification or permission to execute a package.

Source: [scanner app and limits](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/skill_sandbox/app.py), [context rules](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/skill_sandbox/contextual_rules.py), [scanner evidence](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/skill_sandbox/package_evidence.py), [Compose boundary](https://github.com/Mr-GraphnStaff/Injecticide/blob/92494d086e26feb4a9d94feca17a3cf7a9b20542/docker-compose.yml).

## Plugin anatomy update — v0.19.4

Plugin reports now include **Overview → Plugin anatomy**, with component roles, declared triggers, source paths and discovery states. The inventory also appears in detailed Markdown and JSON exports. Declared instructions and resolved custom hook/server configurations join the existing inspection. Read [Plugin anatomy](Plugin-Anatomy) for scope, limits and release verification. This update does not establish runtime execution.
