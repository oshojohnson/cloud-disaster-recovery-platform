# Automated Disaster Recovery & Business Continuity Platform

> Cross-region recovery of Kubernetes and PostgreSQL with verified data integrity

**Status: Design blueprint — implementation, deployment and test evidence pending.** This repository documents intended architecture and engineering acceptance criteria. No running infrastructure or validated results are claimed.

## Problem and objectives

Recover a stateful service after accidental data deletion, cluster loss or simulated regional failure; measure recovery time and data loss rather than assuming targets.

## Architecture

![Proposed architecture](docs/architecture.svg)

Primary region serves traffic and writes to PostgreSQL. Scheduled database and Kubernetes backups are stored with controlled cross-region accessibility. An approved recovery workflow reconstructs or activates the recovery cluster, restores database state to a validated point, deploys GitOps configuration, verifies integrity, fences the old writer and switches traffic.

See [architecture notes](docs/architecture.md) and [editable Graphviz source](docs/architecture.dot).

## Technology stack

GCP, Terraform, GKE, Cloud SQL PostgreSQL, GCS, supported Velero backup workflows, Argo CD, Cloud DNS or load balancer, GitHub Actions, Python, Prometheus and Grafana.

## Security controls

| Control | Planned implementation |
|---|---|
| Backup isolation | Use a dedicated backup project/bucket, restrictive IAM, retention, encryption and deletion protection. Avoid granting application writers backup deletion permissions. |
| Recovery identity | Separate backup and recovery identities; use OIDC and reviewed production recovery workflows. |
| Data | Protect backup secrets, verify integrity and test database restore and PITR in isolated instances. |
| Failover | Fence primary writes before promotion; require explicit approval and record audit events. |
| Network | Private clusters and databases; restrict backup access and use TLS. |

## Delivery roadmap

1. [ ] Provision primary and recovery region infrastructure with separate Terraform state and reusable modules.
2. [ ] Deploy stateful API; configure Cloud SQL backup/PITR and tested cross-region backup export or replication supported by selected edition.
3. [ ] Configure Velero for supported Kubernetes resources and volumes; use GitOps for declarative configuration.
4. [ ] Write recovery workflow: provision, restore, validate data, fence writes, switch traffic and verify smoke tests.
5. [ ] Run deletion, cluster loss and simulated regional outage drills; document RTO/RPO, failback and teardown.

## Validation and acceptance criteria

All scenarios below are planned tests, not completed results.

| Scenario | Expected outcome |
|---|---|
| Namespace deleted | Restore supported resources; verify app readiness. |
| Records deleted | Restore to a new instance at selected PITR timestamp and validate records. |
| Primary cluster destroyed | Recreate or activate recovery cluster and restore app. |
| Simulated region loss | Promote validated secondary, fence primary, switch traffic. |
| Backup access abuse | App identity cannot delete or modify protected backups. |

### Operational targets

Proposed RTO 30 minutes and RPO 5 minutes for defined scenarios. Measure from outage onset to verified service recovery and from last durable write to recovered data point. Backup-only strategies may not achieve these targets.

## Planned repository layout

```text
.github/workflows/      CI, security checks, releases
applications/           Application or demo service
infrastructure/         Terraform modules and environment configuration
kubernetes/              Helm charts and manifests
gitops/                  Desired-state delivery configuration
security/                Threat model and policies
observability/           Dashboards, SLOs and alerts
tests/                   Integration, security and failure tests
scripts/                 Bootstrap, validation and teardown
docs/                    Architecture, ADRs and runbooks
evidence/                Redacted deployment and test results
```

Only documentation and diagrams are included at this stage. Add implementation directories as work progresses.

## Deployment plan

Use a dedicated sandbox cloud project and billing budget; configure a remote Terraform state backend, short-lived deployment identity and separate staging/production configuration. Validate Terraform plans, apply only to approved environments, then bootstrap GitOps and verify application health. Record actual deployment commands and outputs after implementation. Run destructive tests only on isolated resources; tear down billable resources when the demo ends.

## Trade-offs and limitations

Cross-region Cloud SQL recovery depends on edition, replication and backup location. PITR restores to a new instance; verify connectivity. DNS caching affects failover time. Prevent split-brain; do not claim region failure was real if simulated.

## Definition of done

- [ ] Repeatable provisioning and working cloud endpoint
- [ ] Automated CI/CD and security controls with negative tests
- [ ] Observability, actionable alerts and operational runbooks
- [ ] Measured failure recovery and redacted evidence
- [ ] Cost estimate, teardown procedure and documented trade-offs
- [ ] Recorded demo with reproducible setup instructions

## References for implementation

- https://cloud.google.com/sql/docs/postgres/backup-recovery/pitr
- https://velero.io/docs/
