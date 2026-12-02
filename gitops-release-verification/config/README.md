# Kubernetes configuration

- [Scoped read-only RBAC](rbac/access.example.yaml)
- [Verification Job and immutable input ConfigMaps](jobs/verification-job.example.yaml)
- [Target settings](samples/target.example.json)
- [Release approval](samples/approval.example.json)

These YAML manifests use example hosts, names, and timestamps. Do not apply them as-is. Follow the [quickstart](../docs/quickstart.md) to render manifests using your own staging values and a fresh release approval. The verifier uses a Job, not a persistent Kubernetes Deployment. Its service account cannot modify your app or read Secrets.
