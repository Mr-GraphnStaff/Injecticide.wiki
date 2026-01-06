# Injecticide  
**LLM Security Testing Platform**

---

## Purpose

Injecticide is a security testing platform for Large Language Model (LLM) systems.  
It is designed to identify prompt injection, policy evasion, deceptive behaviors, unsafe agent capabilities, and emergent risks across both consumer and enterprise LLM deployments.

Injecticide focuses on **how models behave**, not just how they are configured.

---

## What Injecticide Is

Injecticide provides:

- Structured prompt-based security testing for LLMs
- Analysis of model responses for policy violations and unsafe behaviors
- Skill and agent artifact inspection through isolated analysis
- Reporting and export of test results for security review and audit

Injecticide treats LLMs as **socio-technical systems**, where risk emerges from prompts, context, instructions, tools, and user intent — not just model weights.

---

## What Injecticide Is Not

Injecticide is intentionally **not**:

- A vulnerability scanner in the traditional CVE sense
- A red-team exploit framework or weaponization toolkit
- A runtime enforcement or policy blocking system
- A sandbox that executes untrusted skill or agent code

Injecticide analyzes.  
**It does not execute untrusted logic.**

---

## Core Architecture (High Level)

Injecticide is composed of clearly separated components to enforce safety boundaries.

### Core Engine
- Generates and executes test payloads
- Sends prompts to target LLM endpoints
- Collects and normalizes responses
- Produces structured test results

### Web Application
- Orchestrates test runs
- Manages sessions and results
- Provides UI, reporting, and exports
- Acts as the control plane

### Skill Sandbox (Sidecar Service)
- Accepts uploaded skill or agent artifacts
- Performs static and behavioral analysis only
- Never executes skill code
- Enforces strict isolation and blast-radius containment

This separation is **deliberate and non-negotiable**.

---

## Skill and Agent Analysis Philosophy

Injecticide does **not** assume that skills or agents are safe simply because they pass structural checks.

Skill analysis is performed across multiple dimensions.

### Structural Safety
- File types and formats
- Archive integrity and extraction rules
- Path traversal and link prevention
- Size and resource limits

### Behavioral Intent
- What the skill claims to do
- What instructions it provides to the model
- Whether it introduces hidden actions, deception, or excessive agency
- Whether outputs influence user behavior outside stated purpose

### Risk Classification

Each skill is classified as one of:

- **Benign** — clearly aligned with stated purpose
- **Suspicious** — ambiguous intent or concerning patterns
- **Dangerous** — deceptive, manipulative, or unsafe behavior
- **Unknown** — insufficient information to determine safety

> **Important**  
> “Allowed” does not mean “safe.”  
> It means “not automatically rejected.”

---

## Threat Intelligence Alignment

Injecticide aligns its detection and classification model with established AI security frameworks, including:

- **MITRE ATLAS** — adversarial machine learning techniques
- **OWASP Top 10 for LLM Applications**
- **OWASP AI Security & Privacy Guidance**

These frameworks inform categorization and coverage, but Injecticide maintains independent logic for execution, scoring, and reporting.

Injecticide prioritizes **operational relevance** over formal taxonomy purity.

---

## Enterprise Context

Injecticide is designed to operate against:

- Consumer LLM APIs
- Enterprise LLM deployments
- Identity-integrated environments (for example, Azure OpenAI with Entra ID)

The goal is to test the organization’s **actual model instance**, policies, and controls — not an abstract or generic version of a service.

---

## Living System

Injecticide is a living system.

Attack techniques, agent capabilities, and model behaviors evolve faster than static documentation and taxonomies.  
Injecticide is designed to incorporate new intelligence continuously, without requiring architectural rewrites.

Documentation, detection logic, and analysis models will evolve together.

---

## Design Invariants

The following principles are foundational:

- Untrusted artifacts are never executed
- Analysis logic must not become execution logic
- Isolation boundaries are enforced by architecture, not convention
- Behavioral intent matters as much as technical structure
- Security findings favor clarity over false precision

If a change violates these principles, it is considered a **defect**.
