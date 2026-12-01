# Project Engineering Standard

> Optional project document. Copy to the repository root as `PROJECT-STANDARD.md` only when project-specific requirements need a durable home. Keep only information that is not already clear from the code, README, agent instructions, configuration, or existing architecture documents. Do not duplicate VCES requirements or weaken them.

## 1. Identity and scope
- Project / repository:
- Purpose and supported users:
- Accountable owner:
- Adopted VCES version and assurance level:
- Risk level and rationale:
- Supported platforms and compatibility commitments:
- Explicit non-goals:

## 2. Technology and operational baseline

| Area | Choice | Version / constraint / command |
|---|---|---|
| Language / runtime | | |
| Framework | | |
| Database / storage | | |
| Package manager | | |
| Build / test | | |
| Hosting / deployment | | |

Record actual commands and environment assumptions that an agent cannot reliably infer from the repository.

## 3. Project architecture and constraints

Describe only project-specific module responsibilities, data ownership, trust boundaries, external services, integration constraints, and consequential design decisions. Link to existing architecture documents or ADRs; do not restate general architecture guidance.

## 4. Project-specific security and privacy

Record risks and controls that are specific to this application's domain, data, integrations, deployment, or threat model. The VCES Standard defines the baseline; consult only relevant security skills for implementation detail.

- Sensitive data and classification:
- Critical assets and trust boundaries:
- Project-specific abuse cases and threat scenarios:
- Authorization model, roles, tenant boundaries, or exceptional access rules:
- External integrations, webhooks, imports, or AI/tool permissions:
- Upload, URL-fetch, or network-egress constraints, if applicable:
- Secret-management locations and rotation ownership:
- Hosting/network restrictions and privileged services:
- Retention, deletion, audit, and recovery obligations:
- Required negative security tests:
- Incident owner and escalation path:

Do not copy generic security checklists here. Record the project's actual decisions, constraints, owners, and unresolved risks.

## 5. Data integrity and recovery

For important stored data, record project-specific migration constraints, backup/restore ownership, recovery objectives, destructive-operation approvals, and rollback dependencies. Link to operational procedures where they already exist.

## 6. Agent operating boundaries

- Protected paths, data, or environments:
- Actions requiring human approval:
- Permitted development/test actions:
- Project-specific conventions not discoverable from code:
- Required verification commands or unavailable environments:

VCES defines general agent behavior and approval principles. Add only constraints that differ for this project.

## 7. Exceptions and accepted risks

Record only approved project-specific exceptions or risks requiring follow-up.

| Requirement / risk | Scope and rationale | Compensating control | Approver / owner | Review / expiry |
|---|---|---|---|---|
| | | | | |
