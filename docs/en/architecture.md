# Fixer Worker Architecture

The Fixer is a **prototype Go library**, not a deployed autonomous remediation engine. The executable only prints startup messages, and no Temporal worker is wired.

## What the library does

Given a repository and a vulnerability, it can clone the repository, apply one of **two** supported SQL string-replacement patches, validate the result with an injected scanner interface, commit, push and open a pull request or merge request. GitHub and GitLab providers exist, but nothing wires them at runtime. Results are `pr_opened` or `failed_validation`, with the branch, the pull request URL and logs.

## Not implemented

- Terraform, CloudFormation or Kubernetes hotfix engines and drift reconciliation;
- a bundled scanner (it is an interface);
- a cryptographic audit trail or an idempotence guarantee;
- KEDA, RBAC or secret-manager integration (any such claim is unverified).

The implementation clones into temporary directories, so do not assume secrets never touch disk.
