# Kubernetes configuration

- [Target settings](samples/target.example.json): copy and use your own staging application, namespace, Deployment, registry, and HTTPS endpoint.
- [Release approval](samples/approval.example.json): replace example digests, Git revision, build marker, and timestamps with evidence for the current release.
- [Rendered access example](rbac/access.example.json): seven resources granting scoped read-only access for the example.
- [Rendered verification Job example](samples/verification-job.example.json): two immutable input ConfigMaps and one on-demand Job.

These Kubernetes JSON manifests are readable examples with placeholder hosts and names. Do not apply them as-is. Follow the [quickstart](../docs/quickstart.md) and render fresh manifests from your own inputs. No Secret permissions or workload writes are granted to the verifier service account.
