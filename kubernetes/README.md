# Kubernetes

A concise guide to deploying and operating containerized workloads.

## Quick reference
- Learn Deployments, Services, probes, ConfigMaps, and resource requests/limits.
- Use namespaces and RBAC for isolation.
- Base64-encoded Kubernetes Secrets are not encryption.

## Notes

Use declarative manifests and review rollout status/events. Set CPU/memory requests and limits; configure readiness/liveness probes. Restrict Secret access and enable encryption at rest through the cluster's supported configuration. Never commit real credentials.

## Documentation
- [https://kubernetes.io/docs/home/](https://kubernetes.io/docs/home/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
