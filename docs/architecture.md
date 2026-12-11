# Architecture and engineering decisions

**Status:** Proposed; subject to validation during implementation.

![Architecture](architecture.svg)

## Component interactions

Primary region serves traffic and writes to PostgreSQL. Scheduled database and Kubernetes backups are stored with controlled cross-region accessibility. An approved recovery workflow reconstructs or activates the recovery cluster, restores database state to a validated point, deploys GitOps configuration, verifies integrity, fences the old writer and switches traffic.

## Components

- **DNS / HTTPS ingress
Controlled traffic switch**
- **Primary GKE
Active application**
- **Primary Cloud SQL
Active writer**
- **Isolated GCS backup store
Retention + encryption**
- **Approved recovery workflow
Terraform + GitOps**
- **Recovery GKE
Standby / restored app**
- **Recovery Cloud SQL
Validated restore**
- **Integrity checks
RTO / RPO measurements**

## Trust boundaries and controls

| Boundary | Intended control |
|---|---|
| Backup isolation | Use a dedicated backup project/bucket, restrictive IAM, retention, encryption and deletion protection. Avoid granting application writers backup deletion permissions. |
| Recovery identity | Separate backup and recovery identities; use OIDC and reviewed production recovery workflows. |
| Data | Protect backup secrets, verify integrity and test database restore and PITR in isolated instances. |
| Failover | Fence primary writes before promotion; require explicit approval and record audit events. |
| Network | Private clusters and databases; restrict backup access and use TLS. |

## Design decisions and constraints

Cross-region Cloud SQL recovery depends on edition, replication and backup location. PITR restores to a new instance; verify connectivity. DNS caching affects failover time. Prevent split-brain; do not claim region failure was real if simulated.

Use immutable artifact references, environment-scoped credentials and declarative infrastructure. Prefer managed services where practical. Document any lab-only substitutions and their impact on production readiness.

## Verification plan

| Scenario | Expected outcome |
|---|---|
| Namespace deleted | Restore supported resources; verify app readiness. |
| Records deleted | Restore to a new instance at selected PITR timestamp and validate records. |
| Primary cluster destroyed | Recreate or activate recovery cluster and restore app. |
| Simulated region loss | Promote validated secondary, fence primary, switch traffic. |
| Backup access abuse | App identity cannot delete or modify protected backups. |

Proposed RTO 30 minutes and RPO 5 minutes for defined scenarios. Measure from outage onset to verified service recovery and from last durable write to recovered data point. Backup-only strategies may not achieve these targets.

## Evidence to collect

Record commit SHA, environment, deployment timestamp, relevant pipeline runs, sanitised screenshots, failure timeline and measured outcomes. Do not commit secrets, private keys, customer data, Terraform state or unredacted logs.

## Diagram maintenance

With Graphviz installed, run from the repository root:

```bash
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
```
