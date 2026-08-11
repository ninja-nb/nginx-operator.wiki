# ADR-001: Fleet-Wide Application Deployment Model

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

## Decision (Selected High-Level Design)
Use a **GitOps pull model**:

- Management plane (UI/API + orchestrator) creates and publishes desired state.
- Each workload cluster runs a controller/agent (for example Flux) that pulls and reconciles locally.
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

## Pull Model - Detailed Diagram

```mermaid
flowchart TB
    U["User / Admin"]

    subgraph EDGE["Access Layer"]
        UI["Web UI"]
        API["API Gateway"]
        AUTH["Authentication / RBAC"]
    end

    U["👤 User / Admin"]

    subgraph EDGE["Access Layer"]
        UI["Web UI"]
        API["API Gateway"]
        AUTH["Authentication / RBAC"]
    end

    subgraph MGMT["Central Management Plane"]
        APP["Application Service"]
        FLEET["Fleet Manager"]
        REG["Cluster Registry"]
        POLICY["Policy Engine"]
        DESIRED["Desired State Manager"]
        STATUS["Status / Health Service"]
        AUDIT["Audit Service"]
    end

    subgraph DATA["Management Data"]
        DB[("Metadata DB")]
        CACHE[("Cluster Status Cache")]
        EVENTS[("Status / Event Stream")]
    end

    GIT["Git / Desired State Repository"]

    subgraph TARGET["Workload Cluster Fleet"]
        subgraph AWS["AWS"]
            A1["EKS Cluster A"]
            AC1["Flux / Cluster Controller"]
            A2["EKS Cluster B"]
            AC2["Flux / Cluster Controller"]
            A3["EKS Cluster C"]
            AC3["Flux / Cluster Controller"]
        end

        subgraph GCP["GCP"]
            G1["GKE Cluster D"]
            GC1["Flux / Cluster Controller"]
            G2["GKE Cluster E"]
            GC2["Flux / Cluster Controller"]
        end

        subgraph ONPREM["On-Prem"]
            O1["K8s Cluster F"]
            OC1["Flux / Cluster Controller"]
            O2["K8s Cluster G"]
            OC2["Flux / Cluster Controller"]
        end
    end

    U --> UI
    UI --> API
    API --> AUTH

    AUTH --> APP
    AUTH --> FLEET

    APP --> FLEET
    FLEET --> REG
    FLEET --> POLICY

    REG --> DB
    POLICY --> DB

    APP --> DESIRED
    FLEET --> DESIRED

    DESIRED -->|"Publish Desired State"| GIT

    GIT -. "Pull / Reconcile" .-> AC1
    GIT -. "Pull / Reconcile" .-> AC2
    GIT -. "Pull / Reconcile" .-> AC3
    GIT -. "Pull / Reconcile" .-> GC1
    GIT -. "Pull / Reconcile" .-> GC2
    GIT -. "Pull / Reconcile" .-> OC1
    GIT -. "Pull / Reconcile" .-> OC2

    AC1 -->|"Apply / Reconcile"| A1
    AC2 -->|"Apply / Reconcile"| A2
    AC3 -->|"Apply / Reconcile"| A3
    GC1 -->|"Apply / Reconcile"| G1
    GC2 -->|"Apply / Reconcile"| G2
    OC1 -->|"Apply / Reconcile"| O1
    OC2 -->|"Apply / Reconcile"| O2

    A1 --> EVENTS
    A2 --> EVENTS
    A3 --> EVENTS
    G1 --> EVENTS
    G2 --> EVENTS
    O1 --> EVENTS
    O2 --> EVENTS

    EVENTS --> STATUS
    STATUS --> CACHE
    STATUS --> DB

    AUDIT --> DB
```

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
