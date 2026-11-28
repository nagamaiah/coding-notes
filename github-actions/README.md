# GitHub Actions

Automate tests, builds, and deployments with workflow files.

## Quick reference
- Store workflows in `.github/workflows/`.
- Grant only required `GITHUB_TOKEN` permissions; protect environments and secrets.
- Pin third-party actions to reviewed full commit SHAs for production workflows.

## Contents

- [Workflow example](#workflow-example)
- [Useful workflow features](#useful-workflow-features)
- [Security and supply chain](#security-and-supply-chain)

## Workflow example

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm test
```

## Useful workflow features

- **Matrix jobs:** test supported runtime/OS combinations without duplicating job definitions.
- **Reusable workflows:** define a called workflow with `on: workflow_call`; pass typed inputs and explicitly declared secrets. Use composite actions to share steps within a job.
- **Concurrency:** cancel superseded pull-request checks or serialize deployments with a concurrency group.
- **Artifacts vs caches:** artifacts pass build/test output between jobs or retain it; caches speed up dependency downloads and must not be used as an authoritative build output.
- **Environments:** add required reviewers, branch restrictions, and environment-scoped secrets for production deployment.
- **OIDC:** exchange a workflow identity token for short-lived cloud credentials instead of storing long-lived cloud keys in repository secrets.
- **Provenance:** use artifact attestations/SBOM workflows when the project needs verifiable build origin and supply-chain records.

## Security and supply chain

- Set `permissions` to read-only by default and grant writes only to the job that needs them.
- Treat pull-request code, artifacts, and cache contents as untrusted. Do not expose secrets to untrusted fork PRs; scrutinize `pull_request_target`.
- Do not interpolate attacker-controlled GitHub expressions directly into shell scripts. Pass values through environment variables and quote/validate them.
- Pin third-party actions to reviewed full commit SHAs; review updates and transitive action dependencies.
- Prefer OIDC short-lived credentials, environment approvals, and least-privilege cloud roles. Masking helps logs but is not a substitute for not printing secrets.
- Current `actions/checkout` v7 refuses fork pull-request checkout by default for sensitive `pull_request_target` and `workflow_run` triggers; do not opt into unsafe checkout without a reviewed threat model.
- AI-assisted/agentic workflow features are separate from conventional CI; check current availability and require human review for privileged actions.

## Documentation
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use)
- [Reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)
- [Workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts)
- [actions/checkout releases](https://github.com/actions/checkout)
- [actions/setup-node releases](https://github.com/actions/setup-node)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
