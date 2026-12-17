# Supply Chain Security Skill

## Purpose
Protect source code, dependencies, build systems, CI/CD, artifacts, and release provenance from tampering and dependency compromise.

## When to use
Use when adding/updating dependencies, configuring package registries, CI/CD, build/release automation, third-party actions, plugins, or generated artifacts.

## Workflow
1. Use maintained dependencies from trusted registries; check package identity, maintainer, provenance, license, and project health before adoption.
2. Pin and lock dependency versions; use reproducible lockfiles and review transitive dependency changes.
3. Enable automated vulnerability and secret scanning with severity-based triage and documented exceptions. For supported ecosystems, OSV-Scanner is one optional way to check lockfiles, manifests, and SBOMs for known vulnerabilities recorded by OSV.dev. Prefer resolved lockfiles because manifests may not identify the exact installed versions.
4. Pin CI actions and external build tools to immutable versions/SHAs where supported; review updates before adoption.
5. Apply least privilege to workflow permissions, tokens, deploy credentials, and runner identities; scope credentials to the minimum job and lifetime.
6. Separate untrusted pull-request execution from privileged deployment contexts; never expose production secrets to untrusted code.
7. Protect release branches/tags and require review or environment approval for production publishing.
8. Generate and retain build provenance, artifact digests, and an SBOM when justified by project risk or customer requirements.
9. Verify downloaded artifacts and signatures where supported; prevent untrusted scripts from controlling privileged build steps.
10. Define response steps for compromised dependencies, registries, CI credentials, and published artifacts.

## OSV-Scanner guidance
- Treat OSV-Scanner as an optional vulnerability-detection tool, not a VCES-mandated dependency or a substitute for other security checks.
- For a local OSV-Scanner v2 installation, a basic recursive source scan is `osv-scanner scan source -r .`. To focus on known lockfiles, pass explicit `--lockfile=PATH` arguments. Consult the official usage and supported-lockfile documentation for current syntax and ecosystem coverage.
- Prefer committed, resolved lockfiles or a suitable SBOM over broad version-range manifests when the project has them. Confirm that the files scanned represent the dependencies actually used by the target build/deployment.
- In GitHub Actions, consider the official reusable pull-request workflow to detect newly introduced vulnerabilities and a separate scheduled/full-scan workflow to discover newly disclosed vulnerabilities in existing dependencies. Use only the permissions needed; grant `security-events: write` only when uploading SARIF to GitHub Code Scanning.
- Pin reusable workflows and actions to reviewed immutable commit SHAs where supported. Review the upstream workflow, permissions, release notes, and SHA before adopting or updating the pin.
- Decide whether findings should fail a check based on the project's release policy and risk. Do not hide findings merely to obtain a passing workflow; distinguish scan execution failures from vulnerability findings.
- Review each result for affected package/version, advisory evidence, reachability or applicability where evidence is available, severity, exposure, available fix, and false-positive or non-applicable rationale. Record confirmed findings and authorized dispositions using the project's vulnerability process.
- Do not run automated dependency remediation blindly. Review proposed version changes, package-manager scripts, compatibility, and regression tests before accepting them.

## Verification
- Lockfiles are committed and dependency updates are reviewable.
- CI permissions and secrets are least-privilege and not exposed to untrusted PR code.
- Third-party actions/tools are pinned and maintained.
- Security findings have owners, remediation dates, and explicit risk acceptance where needed.
- Release artifacts can be traced to reviewed source and build workflow.
- If OSV-Scanner is adopted, verify the scan covered the intended lockfiles/SBOMs, completed successfully, and its findings were triaged; retain the scan evidence appropriate to project risk.

## Avoid
Do not treat a clean vulnerability scan as proof of trustworthy provenance or overall security, and do not auto-upgrade dependencies blindly in production.
