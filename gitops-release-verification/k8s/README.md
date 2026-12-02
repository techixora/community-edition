# Kubernetes deployment manifests

- [Scoped read-only RBAC](rbac/access.example.yaml)
- [Verification Job and immutable input ConfigMaps](jobs/verification-job.example.yaml)
- [Target settings](samples/target.example.json)
- [Release approval](samples/approval.example.json)

Apply the [access YAML pattern](rbac/access.example.yaml) once after rendering it for your staging application. Then run the [verification Job pattern](jobs/verification-job.example.yaml) on demand. The YAML files checked into Git use example hosts, names, and timestamps. Do not apply them as-is. Follow the [quickstart](../docs/quickstart.md) to render manifests using your own staging values and a fresh release approval. The verifier uses a Job, not a persistent Kubernetes Deployment. Its service account cannot modify your app or read Secrets.
