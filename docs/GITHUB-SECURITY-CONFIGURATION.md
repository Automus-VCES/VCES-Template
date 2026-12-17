# Optional GitHub Security Guidance

This document is an optional reference for software projects that use GitHub. It does not describe required infrastructure for the VCES repository and does not make any scanner, GitHub feature, CI workflow, or branch-protection rule a VCES adoption requirement.

## 1. Decide whether automation is useful

Use GitHub automation only when it provides repeatable assurance that matters to the project and someone can maintain it. A small, single-maintainer, low-risk project may reasonably rely on focused manual review and testing.

The VCES repository itself is Markdown-first and does not require GitHub Actions, CI/CD, scripts, or automated release tooling.

## 2. Application security checks

Choose checks based on the application's actual stack, deployment model, and threat model:

- Secret scanning where credentials could be committed.
- Dependency scanning where third-party packages are used.
- Container or infrastructure scanning where those assets exist.
- Static analysis and dynamic testing where they provide relevant coverage.

A scanner is optional as a tool, but applicable security requirements are not optional. Use suitable manual or automated verification and record checks that were not run. A clean scan is not proof of security.

## 3. OSV-Scanner (optional dependency vulnerability scanning)

[OSV-Scanner](https://github.com/google/osv-scanner) checks supported dependency sources, lockfiles, and SBOMs against known vulnerability data from [OSV.dev](https://osv.dev/). It is one possible implementation of a project's dependency-vulnerability checks; VCES does not require this specific tool.

For OSV-Scanner v2, a basic local scan from the project root is:

```sh
osv-scanner scan source -r .
```

To scan specific lockfiles, pass one or more explicit paths, for example:

```sh
osv-scanner scan source --lockfile=./package-lock.json
```

Use the lockfile formats supported by the current scanner release. Prefer resolved lockfiles because a manifest with version ranges may not identify the exact versions installed. Confirm the selected files represent the dependencies used by the relevant build or deployment. See the [official usage guide](https://google.github.io/osv-scanner/usage/) and [supported lockfiles](https://google.github.io/osv-scanner/supported-languages-and-lockfiles/) for current coverage and syntax.

### Optional GitHub Actions integration

The OSV-Scanner project publishes reusable workflows for pull-request comparison and scheduled/full scans. The examples below pin the reusable workflow to the commit SHA resolved for upstream release `v2.7.1` when this guidance was written. Review the upstream workflow and release before adopting it; update the pin only after reviewing the new immutable SHA and its changes.

**Pull-request scan:** compares the target branch with the pull request and reports newly introduced vulnerabilities.

```yaml
name: OSV-Scanner PR Scan

on:
  pull_request:

permissions:
  actions: read
  contents: read
  security-events: write

jobs:
  osv-scan:
    uses: google/osv-scanner-action/.github/workflows/osv-scanner-reusable-pr.yml@32d3cd482bdadfb38b186c0ad1b031902d55d932
    with:
      fail-on-vuln: true
```

**Scheduled/full scan:** detects known vulnerabilities across the current dependency tree, including vulnerabilities disclosed after a dependency was introduced.

```yaml
name: OSV-Scanner Scheduled Scan

on:
  schedule:
    - cron: "30 12 * * 1"
  push:
    branches: [main]

permissions:
  actions: read
  contents: read
  security-events: write

jobs:
  osv-scan:
    uses: google/osv-scanner-action/.github/workflows/osv-scanner-reusable.yml@32d3cd482bdadfb38b186c0ad1b031902d55d932
```

The schedule above runs every Monday at 12:30 UTC; adjust it to the project's maintenance needs. Change `main` if the repository uses another default branch.

Both examples request `security-events: write` because the reusable workflows upload SARIF to GitHub Code Scanning by default. Confirm that Code Scanning/SARIF upload is available for the repository and that the permissions are acceptable. If SARIF upload is not needed, review the reusable workflow's `upload-sarif` input and reduce permissions accordingly. Keep workflow permissions least-privilege.

The pull-request workflow is intended to identify new vulnerabilities introduced by a change; it does not replace periodic full scans. The scheduled workflow reports existing known vulnerabilities as well. A workflow failure can indicate a vulnerability finding or a scan/configuration failure; inspect the job output and preserve that distinction. Configure failure behavior to match the project's risk-based release policy, not to suppress unresolved findings.

For untrusted pull requests, review the reusable workflow's checkout behavior and permissions. Do not expose secrets or privileged deployment credentials to pull-request code. Review upstream changes before changing the pinned SHA.

### Triage and evidence

For each confirmed finding, assess the affected package and version, advisory evidence, severity, exposure, applicability, available fix, and any relevant reachability information. Record the owner, remediation target, status, and authorized risk disposition using the project's vulnerability-management process. Retest after remediation and verify that the fixed dependency is actually used by the target build/deployment.

A clean OSV-Scanner result means no matching known vulnerability was reported for the scanned inputs at that time. It does not prove that all dependencies, source code, configuration, runtime components, or the application are secure.

## 4. Repository access controls

For collaborative repositories, owners may configure rulesets or branch protection to require review and selected validation checks, restrict force pushes, and prevent accidental deletion. Choose controls based on maintainer count, collaboration model, and risk.

These settings are not prerequisites for using VCES. Avoid imposing enterprise-grade controls on a personal repository without a concrete need.

## 5. Dependency Review

GitHub Dependency Review may help identify vulnerable or disallowed dependency changes in supported repositories. Availability and capabilities depend on repository configuration and GitHub plan.

Enable it only when available and useful. It is not required by VCES.

## 6. Least-privilege practices

When a project chooses to use GitHub Actions:

- Default workflow permissions to the minimum needed.
- Grant permissions per job rather than broadly.
- Use `persist-credentials: false` for checkout when later authenticated Git operations are not needed.
- Pin third-party actions to reviewed immutable commit SHAs for production-grade workflows.
- Do not grant `security-events: write` unless a workflow intentionally uploads SARIF and the repository supports it.
- Keep validation, release, and deployment permissions separate.
- Do not expose secrets to untrusted pull-request code.
