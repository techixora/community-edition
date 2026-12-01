<img src="assets/tech-ixora-mark.png" alt="Tech Ixora T logo" width="64" height="64">

# GitOps Release Verification

**Tech Ixora / Community Edition**

Check whether the container image you approved is the one your application is actually serving.

## What Community Edition will include

Community Edition is the free, self-managed edition for one Argo CD application in one non-production Kubernetes environment. An engineer will be able to install it, run an on-demand check, and download the results without help from Tech Ixora.

The verifier will compare the expected release image with the registry, the image declared for deployment, the image running in the pod, and a fresh response from the application. The run will produce a readable PDF report and a separate JSON evidence file.

Verification is read-only. Community Edition will not modify your application, reconcile your cluster, or provide continuous monitoring or automated remediation.

## Availability

**Installable package: coming soon.** The [Community Edition guide](https://techixora.com/products/self-managed/community-edition/gitops-release-verification/documentation) is available for review. There is no package to download or install yet.

This public repository is for documentation, examples, and release notes. The verifier source code remains private.

[GitOps Release Verification | Tech Ixora](https://techixora.com/products/gitops-release-verification)
