# CI/CD

A practical checklist for continuously integrating and delivering software.

## Quick reference
- Run lint, tests, and security checks on every pull request.
- Build once and promote the same immutable artifact.
- Protect deployment secrets and production environments.

## Contents

- [Delivery models](#delivery-models)
- [Pipeline stages and gates](#pipeline-stages-and-gates)
- [Deployment and operations](#deployment-and-operations)
- [Security and supply chain](#security-and-supply-chain)
- [Metrics](#metrics)

## Delivery models

- **Continuous Integration:** merge small changes frequently; each change gets fast automated feedback.
- **Continuous Delivery:** every change can be released, with production release controlled by a decision/approval.
- **Continuous Deployment:** every change that passes required checks is automatically released.

Choose a model that fits the risk and operational capacity. A pipeline should make release state visible and reproducible, not merely automate commands.

## Pipeline stages and gates

1. **Validate:** formatting, lint, type-check, unit tests, secret/dependency checks.
2. **Integrate:** integration/contract tests and migrations against a disposable or managed test environment.
3. **Build once:** create a versioned immutable artifact from a commit; attach test reports and provenance/SBOM when useful.
4. **Promote:** deploy the same artifact through staging and production; inject environment configuration at runtime.
5. **Verify:** health checks, smoke tests, error/latency monitoring, and an actionable rollback path.

Use dependency lockfiles and reproducible build inputs. Keep fast checks early, expensive end-to-end checks targeted, and deployment secrets out of build logs/artifacts.

## Deployment and operations

- Use rolling, blue/green, or canary deployments based on availability and rollback requirements.
- Use feature flags to separate deployment from feature release; remove stale flags.
- Apply database expand/contract migrations so old and new application versions can overlap safely.
- Define ownership, approval rules, deployment windows if needed, incident response, and rollback criteria.
- Observe the service after release; a green pipeline alone does not prove a healthy production system.

## Security and supply chain

Use least privilege for CI identities; prefer OIDC-issued short-lived cloud credentials over static secrets. Pin dependencies/actions where practical, scan dependencies and artifacts, protect the build environment, and verify artifact provenance before production deployment. Treat pull requests and their build outputs as untrusted until reviewed.

## Metrics

Use a small set of outcome metrics rather than maximizing deployment count alone: deployment frequency, lead time for changes, change failure rate, and time to restore service. Pair these with user-facing reliability, performance, and quality indicators.

## Documentation
- [GitHub Actions](https://docs.github.com/en/actions)
- [DORA metrics](https://dora.dev/guides/dora-metrics/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
