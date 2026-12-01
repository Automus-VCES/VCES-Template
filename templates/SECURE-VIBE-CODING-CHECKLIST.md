# Secure Vibe Coding Checklist

> Optional, risk-based review aid for security-sensitive work. Complements the VCES Standard; it is not a certification or replacement for domain security skills. Skip irrelevant items with a reason, and record evidence.

## 1. Scope and trust boundaries
- [ ] Identify sensitive assets/data, users, trust boundaries, externally reachable components, and applicable abuse cases.
- [ ] Confirm project constraints, deployment context, and approval boundaries.

## 2. Implementation controls
- [ ] Verify server-side authentication and object/action/tenant authorization; test permitted and denied access.
- [ ] Validate untrusted input; check injection, unsafe output, database queries, and process invocation.
- [ ] Review uploads for authorization, size/type/content, storage isolation, and non-executable handling.
- [ ] Review URL fetching/SSRF restrictions, redirects, DNS resolution, and egress controls where applicable.
- [ ] Keep secrets out of source, prompts, logs, browser bundles, and artifacts; review dependency provenance and vulnerabilities.
- [ ] Verify public exposure, least privilege, TLS/session/debug settings, and isolation of databases, caches, queues, and admin interfaces.
- [ ] Review privacy, data minimization, retention, deletion, and audit requirements.

## 3. Verification and recovery
- [ ] Run relevant negative security tests, regression checks, scans, and build; clearly record checks not run.
- [ ] Verify data migrations, backup/restore, rollback, and recovery readiness where applicable.
- [ ] Review the complete diff and resolve release-blocking findings; document authorized disposition for remaining risks.

## 4. Evidence record

| Control / finding | Result (Pass / Fail / N/A / Not run / Blocked) | Evidence or reason | Owner / follow-up |
|---|---|---|---|
| | | | |

Do not claim security from a checklist or scan alone. Record actual scope, evidence, limitations, and residual risks.
