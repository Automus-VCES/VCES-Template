# Agent Instructions — VCES Template

## Purpose

Maintain this repository as the canonical, technology-agnostic Vibe Coding Engineering Standard and adoption toolkit.

## Read first

1. `VIBE-CODING-STANDARD.md`
2. `README.md`
3. Relevant documents under `docs/` and `templates/`
4. `CHANGELOG.md` before changing the published Standard

## Repository-specific constraints

- Universal engineering requirements belong in `VIBE-CODING-STANDARD.md`; this file provides repository navigation and maintenance context.
- Adoption guidance belongs in `docs/`; copy-ready, optional documents belong in `templates/`.
- Keep examples clearly marked and require adopters to customize them.
- Do not make one project's technology stack a universal requirement.
- Treat this repository as documentation-only and Markdown-first. Do not add mandatory CI/CD, scripts, validators, package manifests, build systems, or release automation.
- Keep automation guidance for adopting applications optional; add repository tooling only for a concrete recurring maintenance need that outweighs its complexity.
- Do not change the Standard's normative requirements or version without evidence and an appropriate changelog entry.

## Core skill selection map

Open only relevant files. If the platform does not auto-load Markdown skills, explicitly read the repository file; never claim a skill was loaded unless read.
- `skills/project-planning-skill.md`: new project, substantial feature, unclear scope, material risk.
- `skills/architecture-review-skill.md`: stack/data model, boundaries, major integration, structural decision.
- `skills/secure-development-skill.md`: baseline implementation; deepen for trust boundaries, auth, sensitive data, uploads, integrations, deployment.
- `skills/testing-debugging-skill.md`: defects, behavior changes, regression, verification.
- `skills/code-review-skill.md`: meaningful changes, security-sensitive work, pre-merge/release review.
- `skills/ux-design-skill.md`: user journeys, navigation, information architecture, forms, onboarding.
- `skills/frontend-design-skill.md`: user-facing pages, visual direction, responsive layouts, UI interactions.
- `skills/design-system-skill.md`: shared tokens, reusable components, themes, cross-page consistency.
- `skills/accessibility-skill.md`: user-facing UI, interactive components, accessibility audits.
- `skills/ui-quality-review-skill.md`: UI audits, meaningful frontend changes, pre-release UI verification.

## Specialized security skill selection map

Use only matching domain files; combine only when a task crosses domains:
- `security/application-security-skill.md`: input/output, injection, uploads, SSRF.
- `security/authentication-security-skill.md`: identity, sessions, passwords, MFA, recovery.
- `security/api-security-skill.md`: API authorization, tokens, rate limits, webhooks.
- `security/business-logic-security-skill.md`: payments, pricing, workflows, entitlements.
- `security/data-security-skill.md`: sensitive data, database access, exports, retention, backups.
- `security/infrastructure-security-skill.md`: cloud, network, DNS, runtime, hosting, containers.
- `security/supply-chain-security-skill.md`: dependencies, package scripts, CI/CD, build provenance.
- `security/ai-security-skill.md`: LLMs, agents, tools, RAG, prompt injection.
- `security/threat-modeling-security-skill.md`: new systems/features, trust boundaries, sensitive data flows, privileged operations, external integrations, material architecture changes.
- `security/security-testing-skill.md`: security test design, vulnerability lifecycle, scanning, remediation verification.
- `security/incident-response-skill.md`: suspected compromise, containment, recovery.

The canonical Standard governs severity, release, and exception decisions. Use `docs/SECURITY-STANDARDS-MAPPING.md` as an informative crosswalk, not as a requirement to implement every external control.

## Change workflow

Inspect the current branch and working tree; identify affected Standard, templates, and documentation; make the smallest coherent change; review Markdown links and cross-references; inspect the complete Git diff; update the changelog and version references where needed; report completed, verified, pending, and blocked items separately. Do not expect or invoke repository CI, scripts, or automated validators.

## Safety

Do not change repository visibility, branch protection, secrets, release settings, or external integrations without explicit approval. Do not merge or delete branches unless authorized.
