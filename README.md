<img src="techixora-gitops-release-verification/assets/tech-ixora-mark.png" alt="Tech Ixora" width="64" height="64">

# Tech Ixora GitOps Release Verification

**Community Edition · Free and self-managed**

Check whether the release you approved is the one your staging application is actually serving. Community Edition runs as an on-demand, read-only Kubernetes Job for one non-production Argo CD application. It compares the registry, declared deployment, running Pods, and a fresh HTTPS response, then produces a readable PDF and separate JSON evidence.

## Getting started

1. [Check prerequisites](docs/quickstart.md#prerequisites).
2. [Download the compiled Linux x86-64 image and verify its checksum](releases/). Import it into a registry your staging cluster can pull from.
3. [Configure one app and run a verification](docs/quickstart.md#run-one-fresh-verification).

## Repository layout

| Path | Contents |
| --- | --- |
| [config/](config/) | Kubernetes permission and Job examples, target configuration, and example release approval |
| [docs/](docs/) | Setup, operation, and validation |
| [scripts/](scripts/) | Render app-scoped permissions and Jobs, then extract the PDF and JSON |
| [releases/](releases/) | Binary download, image digest, checksums, and distribution notices |

The public repository contains Kubernetes setup files and helper source. The verifier itself is distributed in compiled form. This edition has no standalone web UI and does not modify workloads or reconcile the cluster.

[Product overview](https://techixora.com/products/gitops-release-verification)
