# Deployment

**Version:** 1.0.0
**Author:** VibeFit Platform/DevOps Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define infrastructure, CI/CD pipelines, environment strategy, and release management practices for VibeFit.

---

## 1. Infrastructure Overview

VibeFit runs on a managed Kubernetes platform (e.g., EKS/GKE) with Infrastructure-as-Code (Terraform) defining all cloud resources, ensuring reproducibility across environments.

```mermaid
graph TB
    subgraph CloudProvider[Cloud Provider]
        subgraph K8s[Kubernetes Cluster]
            CoreNS[Core Services Namespace]
            AINS[AI Services Namespace<br/>GPU Node Pool]
            WorkerNS[Background Workers Namespace]
            IngressCtrl[Ingress Controller / Service Mesh]
        end
        RDS[(Managed PostgreSQL)]
        ElastiCache[(Managed Redis)]
        S3[(Object Storage)]
        OpenSearchSvc[(Managed OpenSearch)]
        MSK[(Managed Kafka)]
    end
    CDNProvider[CDN] --> IngressCtrl
    IngressCtrl --> CoreNS
    IngressCtrl --> AINS
    CoreNS --> RDS
    CoreNS --> ElastiCache
    CoreNS --> S3
    AINS --> S3
    WorkerNS --> MSK
    CoreNS --> MSK
    CoreNS --> OpenSearchSvc
```

- **Core Services Namespace:** CPU-optimized node pool, standard horizontal pod autoscaling (HPA) on CPU/memory + request queue depth.
- **AI Services Namespace:** GPU-backed node pool (e.g., NVIDIA L4/A10 class), scale-to-zero for low-traffic model endpoints, dedicated autoscaling policy based on inference queue depth and latency SLO.
- **Background Workers Namespace:** Scales based on queue depth (Kafka consumer lag).

---

## 2. Environment Strategy

| Environment | Infrastructure | Deployment Trigger | Data |
|---|---|---|---|
| Local | Docker Compose | Manual (`make dev`) | Synthetic seed data |
| Development | Shared K8s namespace | Auto-deploy on merge to `develop` | Synthetic |
| Staging | Full K8s cluster, mirrors prod topology | Auto-deploy on merge to `release/*` branch | Anonymized production sample |
| Production | Full K8s cluster, multi-AZ | Manual approval gate after staging validation | Real user data |

---

## 3. CI/CD Pipeline

```mermaid
flowchart LR
    PR[Pull Request Opened] --> Lint[Lint + Type Check]
    Lint --> UnitTest[Unit Tests]
    UnitTest --> SAST[SAST + SCA Scan]
    SAST --> Build[Build Container Images]
    Build --> IntegrationTest[Integration Tests<br/>against ephemeral env]
    IntegrationTest --> Review[Code Review Approval]
    Review --> MergeMain[Merge to develop]
    MergeMain --> DeployDev[Auto-deploy to Development]
    DeployDev --> E2EDev[E2E Smoke Tests]
    E2EDev --> ReleaseBranch[Cut release branch]
    ReleaseBranch --> DeployStaging[Auto-deploy to Staging]
    DeployStaging --> E2EStaging[Full E2E + Performance Tests]
    E2EStaging --> ManualApproval{Manual<br/>Approval}
    ManualApproval -->|Approved| DeployProd[Deploy to Production<br/>Canary Rollout]
    ManualApproval -->|Rejected| Fix[Return to Development]
    DeployProd --> Monitor[Monitor SLOs / Error Budget]
    Monitor --> FullRollout{Healthy?}
    FullRollout -->|Yes| Complete[100% Rollout]
    FullRollout -->|No| Rollback[Automatic Rollback]
```

**Pipeline tooling:** GitHub Actions for orchestration; container images pushed to a private registry; deployments executed via GitOps (Argo CD) reconciling cluster state against the `release/*` branch manifest.

---

## 4. Deployment Strategy

- **Canary releases** for core services: new version receives 5% → 25% → 50% → 100% of traffic, gated by automated SLO checks (error rate, latency) at each stage, with automatic rollback on breach.
- **Blue-Green** for the API Gateway and any component where instant rollback is critical.
- **Rolling updates** for background workers (no traffic-routing concerns, only in-flight job continuity — workers drain gracefully via `SIGTERM` handling before termination).
- **Feature flags** (per `07_Backend_Architecture.md` §8) decouple deployment from release — code ships dark, features are enabled progressively independent of the deploy pipeline.

---

## 5. Database Migrations in CI/CD

- Migrations run as a distinct pipeline step **before** new application code is rolled out, using the expand-contract pattern (`04_Database_Design.md` §7) to guarantee zero-downtime deploys: old and new code versions must both function correctly against the migrated schema during the rollout window.
- Migration step includes automatic backup snapshot immediately prior to execution and a dry-run validation against a staging-data-shaped clone.

---

## 6. Rollback Procedure

```mermaid
flowchart TD
    Alert[SLO Breach Detected] --> AutoRollback{Automated<br/>Canary Rollback<br/>Configured?}
    AutoRollback -->|Yes| Revert[Argo CD reverts to<br/>last known-good manifest]
    AutoRollback -->|No| ManualTrigger[On-call engineer<br/>triggers manual rollback]
    Revert --> Verify[Verify SLOs recover]
    ManualTrigger --> Verify
    Verify --> Postmortem[Blameless Postmortem<br/>within 48h]
```

Rollback target: **under 5 minutes** from detection to reverted traffic for canary-managed core services.

---

## 7. Secrets & Configuration in Deployment

- Secrets injected into pods via a Kubernetes-native secrets operator synced from the managed secrets store (never baked into container images or Helm values committed to source control).
- Environment-specific configuration managed via ConfigMaps generated from a validated schema per environment, checked in CI to prevent misconfiguration reaching production.

---

## 8. Observability Hooks in Deployment

- Every deployment emits a deployment-marker event to the observability stack (Grafana annotation) enabling correlation between releases and metric/error shifts.
- Canary stages are automatically evaluated against pre-registered SLO thresholds (error rate delta, p95 latency delta) via an automated analysis step (e.g., Argo Rollouts + Prometheus analysis) before promoting traffic weight.

---

## 9. Mobile App Release Process

- Mobile builds (iOS/Android) follow a separate, slower-cadence release train (bi-weekly) due to app store review latency, decoupled from backend deploy cadence via API versioning (`05_API_Specification.md` §1) and feature flags.
- Over-the-air updates (CodePush-equivalent) used for JS-level bug fixes and flag-gated feature enablement between store releases; native code changes always require a full store release.
- Staged rollout via app store phased release (e.g., 10% → 50% → 100% over several days) with crash-rate monitoring gates.

---

## 10. Disaster Recovery

- **RTO:** 1 hour for full platform restoration (`NFR-AVAIL-003`).
- **RPO:** 5 minutes for transactional data via continuous WAL streaming to a standby replica in a separate availability zone.
- Quarterly disaster recovery drills simulate full-region failure, validating failover to the standby region and restoration from backups within target RTO/RPO.
- Runbooks for each critical service's failure modes are maintained in the on-call knowledge base and reviewed each quarter.

---

*Previous: [`12_Security_Architecture.md`](12_Security_Architecture.md) · Next: [`14_Testing_Strategy.md`](14_Testing_Strategy.md)*
