---

## Purpose of the Skill Sandbox

The Skill Sandbox exists to analyze untrusted skill and agent artifacts **without executing them**.

Its sole responsibility is **inspection and classification**, not validation, approval, or runtime behavior.

The sandbox is designed to:
- Prevent accidental execution of untrusted logic
- Limit blast radius if malformed or malicious artifacts are submitted
- Provide structured findings to the main Injecticide application

---

## Architectural Positioning

The Skill Sandbox is a **sidecar service**, not a library.

It is:
- Deployed as a separate container
- Exposed only via an internal network
- Invoked over HTTP by the Injecticide web application

It is **never imported or executed in-process**.

This boundary is intentional and must not be removed.

---

## Execution Model (Non-Negotiable)

The Skill Sandbox:

- **Never executes skill code**
- **Never imports skill code**
- **Never evaluates skill logic**
- **Never runs generated files**

All analysis is performed using:
- Static inspection
- Deterministic pattern analysis
- Behavioral inference based on instructions and content

Any proposal to “safely execute” skills violates the design.

---

## File Handling Guarantees

The sandbox enforces strict file handling rules:

- Archives are extracted deterministically
- Path traversal is blocked
- Symlinks and hardlinks are rejected
- File count, size, and total extraction limits are enforced
- Binary files are skipped by default

Extraction occurs in a temporary, disposable workspace.

Nothing persists beyond the scan lifecycle.

---

## Import and Packaging Rules

The Skill Sandbox uses a **flat module layout**.

### Allowed
- Absolute imports only
- Single-module execution model
- `uvicorn app:app` entrypoint

### Forbidden
- Relative imports (`from .module import x`)
- Editable installs
- Runtime path mutation
- Dynamic code loading

These rules exist to ensure predictable container startup behavior.

Violating them will cause runtime failure.

---

## Analysis Layers

The sandbox performs analysis in ordered layers.

### 1. Structural Analysis
- File formats
- Archive integrity
- Unsafe constructs
- Known high-risk patterns

### 2. Instructional Analysis
- Skill descriptions and metadata
- Prompt instructions
- Output directives
- Hidden or misleading instructions

### 3. Behavioral Inference
- Implied user manipulation
- Unauthorized data access intent
- Excessive agency
- Deceptive output behavior

No single layer determines safety.

---

## Classification Model

Each scan produces:
- Findings (what was detected)
- Warnings (what could not be evaluated)
- A risk classification

Possible classifications:
- **Benign**
- **Suspicious**
- **Dangerous**
- **Unknown**

> Classification is advisory, not authoritative.

Final judgment remains with the human operator.

---

## What the Sandbox Will Never Do

The sandbox will never:
- Execute JavaScript, Python, or shell code
- Fetch remote resources for evaluation
- Render HTML or open URLs
- Open browsers or media
- Perform network calls on behalf of a skill

If a feature requires any of the above, it belongs **outside** the sandbox.

---

## Design Invariants

The following invariants are enforced by design:

- Analysis ≠ execution
- Isolation > convenience
- Determinism > heuristics
- Clarity > false certainty

Breaking these invariants is considered a security defect.

---

## Why This Matters

The Skill Sandbox is the most sensitive component of Injecticide.

If it drifts toward execution, convenience, or “just try it” logic, the platform becomes unsafe by definition.

This page exists to prevent that drift.
