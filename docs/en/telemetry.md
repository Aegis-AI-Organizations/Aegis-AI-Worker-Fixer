# 📊 Fixer Worker Telemetry

The Fixer reports the lifecycle of each remediation task. Its operational value
is a fully traceable path from a confirmed finding to a generated change.

---

## Recommended signals

| Signal                     | Purpose                                                   |
| -------------------------- | ----------------------------------------------------- |
| Remediation job id         | Correlate with the Temporal workflow                     |
| Vulnerability id           | Link the proposal to its finding                        |
| Remediation rule name      | Which rule produced the patch                           |
| Target layer               | `app` / `iac` / `kubernetes`                            |
| Generated patch count      | Volume of proposals per job                             |
| Validation result          | Did the generated change pass local validation          |
| PR outcome                 | Created / skipped / failed, plus provider error class    |
| Duration                   | Time from task receipt to proposal ready                 |

---

## Scaling visibility (KEDA)

The Fixer pool scales on the depth of the remediation task queue and scales to
**0 replicas** when idle. Track queue lag and cold-start time, not just replica
count.

---

## Audit requirements

Every accepted remediation must be traceable from the triggering user action to
the generated change and its final status. Each action (PR creation, manifest
update) is recorded with actor, tenant, and finding context.

## Redaction

Never log Git provider tokens, deployment identities, customer credentials, or
raw sensitive data. Secrets are injected at runtime and never written to disk.

---

*Aegis AI Remediation & Automation — 2026*
