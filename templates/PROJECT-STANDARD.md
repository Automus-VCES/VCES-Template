# Project Engineering Standard

> Optional project document. Copy to the repository root as `PROJECT-STANDARD.md` only when project-specific requirements need a durable home. Keep information not already clear from code, README, agent instructions, configuration, or existing architecture docs. Do not duplicate VCES requirements or weaken them.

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

Record actual commands and environment assumptions agents cannot reliably infer.

## 3. Project architecture and constraints
Record project-specific module responsibilities, data ownership, trust boundaries, external services, integration constraints, and consequential decisions. Link to architecture docs/ADRs instead of repeating them.

## 4. Project-specific security and privacy
Record only risks and controls specific to the project's domain, data, integrations, deployment, or threat model.
- Sensitive data and classification:
- Critical assets and trust boundaries:
- Project-specific abuse cases:
- Authorization model, roles, tenant boundaries, or exceptional access:
- External integrations, webhooks, imports, or AI/tool permissions:
- Upload, URL-fetch, or egress constraints:
- Secret-management locations and rotation owner:
- Hosting/network restrictions and privileged services:
- Retention, deletion, audit, and recovery obligations:
- Required negative security tests:
- Incident owner and escalation path:

## 5. Testing and critical user journeys

| Test / journey | Tool or command | Expected outcome / required coverage |
|---|---|---|
| Critical user journey | | |
| Unit | | |
| Integration | | |
| Regression | | |
| Acceptance / E2E | | |
| Security | | |
| Performance | | |
| Build / package | | |

Record project-specific test data, fixtures, environment, and known gaps.

## 6. Coding and quality conventions
- Formatting / lint / type checks:
- Error handling and logging:
- Performance / reliability expectations:
- Dependency policy:
- Generated files and runtime data:

## 7. Deployment and operations
- Deploy / release commands and environment assumptions:
- Health checks / monitoring:
- Migration and rollback procedure:
- Backup / restore and recovery requirements:
- Operational limitations or owners:

## 8. Agent operating boundaries
- Protected paths, data, or environments:
- Actions requiring human approval:
- Permitted development/test actions:
- Project-specific conventions not discoverable from code:
- Required verification commands or unavailable environments:

## 9. Definition of Done
Project-specific acceptance criteria, required evidence, critical journeys verified, docs updated, deployment/rollback readiness where applicable, and remaining risks reported.

## 10. Exceptions and accepted risks

| Requirement / risk | Scope and rationale | Compensating control | Approver / owner | Review / expiry |
|---|---|---|---|---|
| | | | | |
