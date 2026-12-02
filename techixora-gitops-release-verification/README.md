<img src="assets/tech-ixora-mark.png" alt="Tech Ixora T logo" width="64" height="64">

# GitOps Release Verification

**Tech Ixora / Community Edition**

Check whether the container image you approved is the one your application is actually serving.

## Get started

1. [Browse the Kubernetes setup guide, scripts, and examples](setup/).
2. [Download the Linux x86-64 verifier image and checksums](https://github.com/techixora/community-edition/releases/tag/v0.1.0).
3. Import the image into a registry your staging cluster can pull from. Follow the setup guide to verify one non-production Argo CD app and collect the PDF report and JSON evidence.

Community Edition is free and self-managed. The verifier compares the expected release image with the registry, the declared deployment, the running pod, and a fresh application response. The job is read-only. It does not modify workloads, reconcile the cluster, or provide continuous monitoring or automated remediation.

The verifier is distributed in compiled form; its source stays private. [Distribution and third-party notices](setup/RELEASE-NOTICE.md) are available alongside the setup files.

[GitOps Release Verification | Tech Ixora](https://techixora.com/products/gitops-release-verification)
