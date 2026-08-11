# ADR-001: Fleet-Wide Application Deployment Model

## Status
Accepted

## Context
We need one-click deployment of an application to hundreds/thousands of Kubernetes clusters across AWS, GCP, and on-prem.  
We have one management cluster and many workload clusters, and we need scale, safety, and auditability.

## Functional Requirements
- Deploy a selected app version to target clusters using labels/segments (region, provider, env, tenant).
- Support staged rollout (canary/waves), pause/resume, and rollback.
- Continuously reconcile desired vs actual state per cluster (drift correction).
- Provide per-cluster and fleet-level deployment status and error reasons.

## Non-Functional Requirements
- Scale to 1000s of clusters with predictable control-plane performance.
- High availability for management APIs and deployment orchestration.
- Strong security posture (least privilege, signed artifacts, secret hygiene).
- Full auditability from user action to cluster reconciliation outcome.

## Service Objectives (SLI/SLO/SLA)

### Key SLIs
- **Deployment success rate**: percentage of targeted clusters reaching healthy state.
- **Deployment propagation latency**: time from Git commit to healthy state per cluster.
- **Orchestrator API availability**: successful request rate for release operations.
- **Rollback effectiveness**: percentage of failed waves recovered within target time.

### Target SLOs (example)
- Deployment success rate: **>=99%** of targeted clusters per release.
- P95 propagation latency: **<=15 minutes** per cluster for standard releases.
- Orchestrator API availability: **99.9% monthly**.
- Rollback initiation on failed health gate: **<=5 minutes**.

### External SLA (example)
- Fleet deployment control service availability: **99.9% monthly**.
- Incident response acknowledgement for Sev-1: **<=15 minutes**.

## Disaster Recovery Targets (RTO/RPO)
- **RTO (Recovery Time Objective):** restore management-plane deployment capability within **60 minutes**.
- **RPO (Recovery Point Objective):** lose no more than **5 minutes** of control-plane state changes.
- Desired state in Git remains the source of truth; management services can be reconstructed from Git + backup metadata.

## Decision (Selected High-Level Design)
Use a **GitOps pull model**:

- Management plane (UI/API + orchestrator) writes desired state to Git.
- Each workload cluster runs a GitOps agent (for example Flux) to pull and reconcile locally.
- Rollout uses canary/waves with health gates, pause, and rollback.
- Status is aggregated back to management for fleet visibility.

## Alternatives Considered

1. **Push model (management pushes to all clusters)**
   - Central fan-out bottleneck at large scale
   - Larger blast radius on control-plane issues
   - Higher operational complexity for cluster connectivity/session management

2. **Hybrid push+pull**
   - More moving parts
   - Harder failure ownership and troubleshooting
   - Trigger path can still become a hotspot

3. **Direct CI/CD per environment (no fleet orchestrator)**
   - Inconsistent policy/governance
   - Fragmented visibility and audit trail
   - Duplicated release logic across teams

## Consequences

### Positive
- Better horizontal scalability for large fleets
- Strong audit trail (Git history/PRs)
- Cluster-local resilience and drift self-healing

### Trade-offs
- Eventual consistency delay (poll/webhook timing)
- Requires good observability and status aggregation
- Needs disciplined Git repo structure

## High-Level Architecture

```mermaid
flowchart LR
    U[User] --> UI[UI/API]
    UI --> ORCH[Fleet Orchestrator]
    ORCH --> INV[Cluster Inventory]
    ORCH --> GIT[(GitOps Repo)]

    subgraph FLEET[Workload Clusters]
      C1[Cluster A\nFlux Agent]
      C2[Cluster B\nFlux Agent]
      CN[Cluster N\nFlux Agent]
    end

    GIT --> C1
    GIT --> C2
    GIT --> CN
```

## Fleet Diagrams (Inlined)

### Fleet Diagram 1 - Topology View

```mermaid
flowchart TB
    subgraph MGMT[Management Cluster]
      UI[UI/API]
      ORCH[Fleet Orchestrator]
      INV[Cluster Inventory]
      OBS[Observability]
    end

    GIT[(GitOps Repository)]
    UI --> ORCH
    ORCH --> INV
    ORCH --> GIT

    subgraph AWS[AWS Clusters]
      A1[aws-us-east-1\nFlux Agent]
      A2[aws-eu-west-1\nFlux Agent]
    end

    subgraph GCP[GCP Clusters]
      G1[gcp-us-central1\nFlux Agent]
    end

    subgraph ONPREM[On-Prem Clusters]
      P1[onprem-dc1\nFlux Agent]
    end

    GIT --> A1
    GIT --> A2
    GIT --> G1
    GIT --> P1

    A1 --> OBS
    A2 --> OBS
    G1 --> OBS
    P1 --> OBS
```

### Fleet Diagram 2 - Progressive Rollout View

```mermaid
flowchart LR
    R[Release Intent] --> C[Canary 1-5 clusters]
    C --> H1{Health Gate}
    H1 -- Pass --> W1[Wave 1 - 5%]
    H1 -- Fail --> RB[Pause / Rollback]
    W1 --> H2{Health Gate}
    H2 -- Pass --> W2[Wave 2 - 20%]
    H2 -- Fail --> RB
    W2 --> H3{Health Gate}
    H3 -- Pass --> W3[Wave 3 - 50%]
    H3 -- Fail --> RB
    W3 --> H4{Health Gate}
    H4 -- Pass --> W4[Wave 4 - 100%]
    H4 -- Fail --> RB
    W4 --> DONE[Release Complete]
```

## Deployment Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as UI/API
    participant O as Orchestrator
    participant I as Inventory
    participant G as Git
    participant F as Flux Agent
    participant K as K8s API

    User->>UI: Select version + targets
    UI->>O: Create release intent
    O->>I: Resolve target clusters
    O->>G: Commit desired state
    G-->>F: New revision detected
    F->>K: Reconcile manifests
```

## Rollout Policy (Example)
- Canary: 1-5 clusters
- Wave 1: 5%
- Wave 2: 20%
- Wave 3: 50%
- Wave 4: 100%
- Stop/rollback on health gate failure

## Interview Summary (30-60 seconds)
"I would choose a pull-based GitOps fleet model. The management cluster records intent and writes desired state to Git, while each workload cluster reconciles locally via Flux. This scales better than centralized push, reduces control-plane bottlenecks, improves resilience, and gives auditability. I’d add progressive rollout waves with health gates and rollback for safe deployment across multi-cloud and on-prem fleets."

## Reference
- ADR format inspiration: [ADR Templates](https://adr.github.io/adr-templates/)
- Design diagram links:
  - [Fleet Design - Version 1](https://mermaid.ai/app/projects/0acdaa6a-b219-48ae-a368-945f37358e51/diagrams/0bf4713a-8041-432f-aff7-490bf1eb78c1/version/v0.1/edit)
  - [Fleet Design - Version 2](https://mermaid.ai/app/projects/0acdaa6a-b219-48ae-a368-945f37358e51/diagrams/c2dc3150-f341-4519-9d9e-62918aa6d64c/version/v0.1/edit)
