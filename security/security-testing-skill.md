# Security Testing Skill

## Purpose
Verify security controls through authorized, repeatable, risk-based tests and preserve evidence for release decisions.

## When to use
Use during security-sensitive implementation, pre-release review, vulnerability remediation, CI design, and incident regression testing.

## Workflow
1. Confirm scope, environment, authorization, test accounts, data handling, and prohibited actions before testing.
2. Trace relevant untrusted inputs through validation, identity, authorization, transformations, state changes, and final effects. Identify the trust boundary, attacker capability, expected control, and concrete impact; then convert applicable threats/controls into positive and negative tests with explicit expected outcomes.
3. Prioritize authorization boundaries, injection, authentication/session, upload, SSRF, secrets, API limits, and business invariants according to exposure and impact.
4. Prefer isolated test environments and synthetic data; avoid destructive or intrusive tests against production unless explicitly authorized.
5. Use static analysis, dependency scanning, secret scanning, configuration checks, and dynamic tests as complementary evidence.
6. For confirmed findings, reproduce the original failure safely where practical, fix the smallest effective root cause, and verify the original failure is prevented plus relevant regression paths. Where practical, have a fresh reviewer challenge the finding and evidence independently.
7. Record tool/version, scope, test case, expected/actual result, evidence, limitations, and timestamp. Distinguish confirmed findings, unresolved hypotheses/assumptions, and disproven claims; severity must reflect demonstrated impact and realistic exploitability.
8. Triage findings by exploitability, impact, exposure, and compensating controls; define owner and due date.
9. Track each confirmed vulnerability from triage through owner assignment, remediation, retest, and documented closure; prioritize using exploitability, impact, exposure, and available mitigations.
10. Apply the canonical release disposition in `VIBE-CODING-STANDARD.md` Section 6.6: unresolved Critical findings block routine release and require the formal approved risk/incident process for any permitted exception; active compromise is not eligible for an ordinary release exception. High findings require documented assessment and authorized disposition. Do not create a weaker skill-level exception.
11. Re-test after relevant code, dependency, configuration, or infrastructure changes and after remediation; verify the regression test fails before the fix and passes after it.

## Verification
- Tests are authorized, scoped, repeatable, and non-destructive by default.
- Negative tests demonstrate denied access and rejected abuse cases.
- Confirmed findings have regression coverage or documented reason why not.
- Reports distinguish confirmed vulnerabilities, unresolved hypotheses/assumptions, and disproven claims; findings demonstrate the trust boundary, attacker capability, control failure, and concrete impact.
- Security controls are verified against implementation/configuration/behavior where possible; unverifiable controls and material audit gaps are clearly identified.
- Where practical, significant findings receive independent verification.
- Every confirmed finding has an owner, severity, remediation status, retest result, and closure or accepted-risk record.
- Release disposition and residual risk follow the canonical Standard and are recorded with evidence.
- A vulnerability is not closed solely because a scanner no longer reports it; verify the affected behavior/control and relevant regression paths directly where feasible.
- Agents do not silently weaken security controls or tests to make changes pass; any necessary security-impacting change is justified and verified.

## Avoid
Do not claim a system is secure because tests pass or scanners report no findings. Do not perform exploitation, persistence, data extraction, or disruptive testing without explicit authorization and an approved scope.
