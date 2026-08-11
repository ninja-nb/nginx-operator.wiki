# ADR-001: Fleet Application Deployment Platform (GitOps Pull Model)

## Status
Proposed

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
- **Deployment propagation latency**: time from deployment trigger to healthy state per cluster.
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
- Deployment state in DB/queue remains recoverable from replicated storage + backups.

## Decision
Use a **GitOps pull model**:

- Management plane (UI/API + orchestrator) creates and publishes desired state.
- Each workload cluster runs a controller/agent (for example Flux) that pulls and reconciles locally.
- Rollout uses canary/waves with health gates, pause, and rollback.
- Status is aggregated back to management for fleet visibility.

## Relationship to ADR-004 (Cluster Lifecycle Boundary)

This ADR defines **application/platform rollout** behavior after clusters exist.

- **ADR-004 ownership:** cluster lifecycle (create, scale, upgrade, repair) through CAPI providers.
- **ADR-001 ownership:** GitOps pull distribution of app/platform manifests across the fleet.
- **Operational rule:** fleet rollout waves and health gates in this ADR apply to workload/config delivery, not to infrastructure provisioning.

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

## Pull Model - Detailed Design (Concise)

This is the same pull-based architecture shown earlier, but simplified to the minimum components that matter in an interview: **intent creation**, **distribution**, **cluster-local reconciliation**, and **status feedback**.

```mermaid
flowchart LR
    U[User / Admin] --> UI[UI/API + Auth]
    UI --> M[Management Plane]
    M --> D[Desired State Manager]
    D --> G[(GitOps Repository)]

    subgraph F[Fleet of Clusters]
      C1[Cluster A<br/>Flux/Agent]
      C2[Cluster B<br/>Flux/Agent]
      CN[Cluster N<br/>Flux/Agent]
    end

    G -.Pull and Reconcile.-> C1
    G -.Pull and Reconcile.-> C2
    G -.Pull and Reconcile.-> CN

    C1 --> S[Status and Health Service]
    C2 --> S
    CN --> S
    S --> DB[(Metadata DB / Cache)]
```

### How to read this design
- **Intent first:** User chooses version and target scope in UI/API.
- **Single source of truth:** Management plane writes desired state into Git.
- **Cluster-local execution:** Each cluster agent pulls from Git and applies state locally.
- **Feedback loop:** Agents report status/health to central status service.
- **Operational visibility:** Aggregated status is stored in DB/cache for dashboards, alerts, and audit.

### Why this model scales
- No central fan-out bottleneck for apply operations.
- Each cluster reconciles independently, so failures are isolated.
- Git history gives change traceability and rollback points.
- Eventual consistency is acceptable when combined with rollout waves and health gates.

## Push Model (Alternative)

Use this when you need tight central control over rollout timing and immediate fan-out decisions.

```mermaid
flowchart LR
    U[User/Admin] --> UI[UI/API]
    UI --> ORCH[Orchestrator]
    ORCH --> SCHED[Scheduler]
    SCHED --> Q[(Durable Queue)]
    Q --> W[Worker Pool]

    subgraph FLEET[Workload Clusters]
      A[Cluster A Agent]
      B[Cluster B Agent]
      N[Cluster N Agent]
    end

    W -->|Push apply| A
    W -->|Push apply| B
    W -->|Push apply| N

    A --> ST[Status Service]
    B --> ST
    N --> ST
    ST --> DB[(Metadata DB)]
```

### Push Model Notes
- Strengths: stronger central orchestration, easier maintenance-window enforcement, fast rollback trigger.
- Trade-offs: control-plane fan-out bottleneck risk, higher queue/retry complexity, larger blast radius on control-plane failure.

## Rollout Policy (Example)

- Canary: 1-5 clusters
- Wave 1: 5%
- Wave 2: 20%
- Wave 3: 50%
- Wave 4: 100%
- Stop/rollback on health gate failure

## Interview Summary (30-60 seconds)
"I would choose a pull-based GitOps fleet model. The management cluster records intent and publishes desired state to Git, while each workload cluster reconciles locally via Flux or a similar controller. This scales better than centralized push, reduces control-plane bottlenecks, improves resilience, and gives strong auditability. I’d add progressive rollout waves with health gates and rollback for safe deployment across multi-cloud and on-prem fleets."

## Reference
- ADR format inspiration: [ADR Templates](https://adr.github.io/adr-templates/)
