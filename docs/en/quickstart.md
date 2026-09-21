# 🚑 Quickstart: Fixer Worker

The Fixer Worker is a backend Go worker driven by the `Aegis-AI-Brain` through
Temporal. It is not called directly by users; this guide covers local
development and deployment.

---

## Prerequisites

- Go 1.22+.
- Access to a Temporal frontend (for worker mode).
- A Git provider token (GitHub/GitLab) for PR-based remediation, injected via
  Kubernetes secrets / Infisical — never on disk.

---

## Local development

```bash
go test ./...
go run ./cmd/fixer
```

The worker connects to Temporal and registers its remediation activities. With
no Temporal endpoint configured it exits with a clear error.

## Container build

```bash
docker build -t aegis-worker-fixer .
```

## Configuration

| Variable              | Purpose                                                     |
| --------------------- | -------------------------------------------------------- |
| `TEMPORAL_HOST`       | Temporal frontend address                                  |
| `TEMPORAL_NAMESPACE`  | Temporal namespace                                         |
| `FIXER_TASK_QUEUE`    | Task queue the worker polls                                |
| `GIT_PROVIDER_TOKEN`  | Token used to open remediation pull requests (from a secret) |

---

## What it does

Given a confirmed finding and its context, the Fixer produces a **remediation
proposal** across three layers:

- **Application logic** — patches for common web vulnerabilities (SQLi, XSS).
- **Infrastructure-as-Code** — Terraform / CloudFormation misconfiguration fixes.
- **Kubernetes resources** — `NetworkPolicy`, `SecurityContext`,
  `PodDisruptionBudget` updates.

Output is PR-style by default. Nothing is applied unless the workflow explicitly
allows it (`allow_patch_apply`, `allow_pr_create`).

---

## Implementation checklist

- Add unit tests for every remediation rule.
- Keep output structured; return actionable errors to the Brain instead of
  panicking.
- Ensure generated patches are tenant-scoped.
- Keep Git tokens and deployment identities out of patches and logs.

---

*Aegis AI Remediation & Automation — 2026*
