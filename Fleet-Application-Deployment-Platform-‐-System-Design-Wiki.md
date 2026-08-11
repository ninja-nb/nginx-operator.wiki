# Fleet Application Deployment Platform - System Design Wiki

## 1) Problem Statement

Design a Kubernetes fleet platform with:

- one management cluster (control plane + UI/API),
- hundreds to thousands of workload clusters (AWS, GCP, on-prem),
- one-click application deployment to selected fleet clusters,
- safe, observable, and scalable rollout behavior.

Primary use case: deploy one application to many clusters with predictable rollout and drift correction.

---

## 2) Goals and Non-Goals

### Goals

- Deploy an application to 100s-1000s of clusters.
- Support heterogeneous cluster environments (cloud + on-prem).
- Minimize operational bottlenecks in management plane.
- Ensure eventual consistency (desired state converges to actual state).
- Enable staged rollout, pause, rollback, and health-based promotion.

### Non-Goals

- Deep cluster provisioning internals (IAM/VPC/bootstrap details).
- App-level business logic; focus is fleet deployment orchestration.

---

## 3) High-Level Architecture

### Core idea

Use **GitOps pull model**:

- Management plane writes desired app state to Git.
- Each workload cluster runs a GitOps agent (for example Flux) that pulls desired state and reconciles locally.
- Clusters self-heal drift by continuously reconciling desired vs actual state.

### Why pull model over push model

- Better scale for very large fleet sizes (for example 4,000 clusters).
- Removes centralized fan-out pressure from management control plane.
- Cluster-local reconciliation improves resilience during partial network outages.
- Natural per-cluster rollout cadence and policy control.

---

## 4) Logical Components

1. **UI / API Gateway (Management Cluster)**
   - User creates deployment intent (app version, target clusters, rollout policy).

2. **Fleet Orchestrator Service**
   - Converts intent into release objects.
   - Resolves target clusters by labels/segments (region, tenant, environment).
   - Writes or updates GitOps manifests.

3. **Cluster Inventory & Capability Service**
   - Source of truth for cluster metadata:
     - provider (AWS/GCP/on-prem),
     - region,
     - connectivity status,
     - capabilities (GPU, storage class, policy profile),
     - maintenance windows.

4. **Git Repository (Desired State)**
   - Stores Helm/Kustomize configs per environment/segment/cluster class.
   - Versioned, auditable change history.

5. **GitOps Agent per Workload Cluster (FluxCD-style)**
   - Pulls from Git.
   - Reconciles and enforces desired state.
   - Reports sync and health status.

6. **Observability + Event Pipeline**
   - Aggregates per-cluster deployment status.
   - Powers dashboards, alerts, and automated rollout decisions.

---

## 5) Deployment Flow (One-Click to Fleet)

1. User chooses app + version + target policy in UI.
2. Fleet Orchestrator resolves target clusters via inventory labels.
3. Orchestrator updates Git desired state (release manifest overlays).
4. Git commit acts as deployment trigger and audit event.
5. Each cluster agent polls or watches Git and pulls updates.
6. Cluster-local reconciliation applies Helm/Kustomize changes.
7. Agents publish status (progressing/healthy/degraded).
8. Management plane aggregates status and drives rollout progression.

---

## 6) Rollout Strategy and Safety

Use progressive rollout for reliability:

- **Wave-based rollout**: canary -> small batch -> larger batches -> full fleet.
- **Blast-radius control**: segment by region/provider/customer tier.
- **Health gates**: continue only when SLO/error thresholds are healthy.
- **Automatic pause/rollback**: trigger on failure budget breach.
- **Manual approval gates**: for production-critical waves.

Suggested policy examples:

- Canary: 1-5 clusters
- Wave 1: 5%
- Wave 2: 20%
- Wave 3: 50%
- Wave 4: 100%

---

## 7) Data and State Model (Conceptual)

### Key entities

- `Cluster`: id, provider, region, labels, capabilities, status.
- `Application`: name, chart/artifact source, config schema.
- `Release`: app version + target selector + rollout strategy.
- `ClusterReleaseStatus`: per-cluster sync state, health, timestamps, error reason.

### State machine (per cluster release)

`Pending -> Syncing -> Healthy`  
`Syncing -> Degraded -> RolledBack` (if policy requires rollback)

---

## 8) Multi-Cloud and On-Prem Considerations

- Standardize app packaging (Helm/Kustomize) with provider-specific overlays.
- Use policy guardrails (OPA/Gatekeeper/Kyverno) per environment class.
- Handle secret distribution with external secret managers and short-lived credentials.
- Keep network model zero-trust: cluster agents initiate outbound connections to Git/control services when possible.

---

## 9) Scalability and Reliability Decisions

### Scalability

- Pull model avoids N-way push storms from management cluster.
- Event-driven status ingestion with async queues.
- Partition cluster status processing by region or tenant.

### Reliability

- Git as durable desired-state source and audit log.
- Idempotent reconciliation in each cluster.
- Retries with backoff in agents and status pipelines.

---

## 10) Security Model

- Per-cluster least-privilege service accounts for deployment scopes.
- Signed artifacts and provenance checks (image/chart signature verification).
- Branch protection + PR approvals for production manifests.
- Secrets never stored in plaintext Git; use sealed/external secrets.
- End-to-end audit trail: user intent -> Git commit -> cluster reconcile event.

---

## 11) Observability and SRE View

Track at least:

- deployment success rate per wave,
- mean/percentile reconcile latency,
- drift count and correction time,
- rollback frequency and top failure reasons,
- cluster connectivity and agent health.

Useful dashboards:

- Global fleet rollout status map,
- per-provider and per-region health,
- app-version adoption heatmap.

---

## 12) Team Design and Decision-Making Approach

How to work with the team during design:

1. **Clarify requirements**: scale target, RTO/RPO, compliance, tenancy.
2. **Align on principles**: GitOps, pull model, progressive delivery, least privilege.
3. **Define interfaces**: APIs between UI, orchestrator, inventory, and status pipeline.
4. **Threat and failure analysis**: control plane outage, Git outage, partial network partitions.
5. **Prototype and load-test**: simulate 1000+ clusters and measure reconcile/rollout latency.
6. **Operational readiness**: runbooks, SLOs, alerts, rollback drills.

---

## 13) Interview-Ready Rationale (Concise)

If asked “why this design?”:

- For very large fleets, **pull-based GitOps** scales better than centralized push fan-out.
- It is more resilient because each cluster reconciles independently.
- Git provides versioned desired state and strong auditability.
- Progressive delivery limits blast radius and improves production safety.

---

## 14) Known Trade-offs

- Pull model adds eventual-consistency delay (poll interval/webhook latency).
- Requires robust per-cluster observability to understand rollout progress.
- Git structure and templating strategy must be disciplined to avoid config sprawl.

---

## 15) Related Design Artifacts

- Diagram 1: [Fleet Design - Version 1](https://mermaid.ai/app/projects/0acdaa6a-b219-48ae-a368-945f37358e51/diagrams/0bf4713a-8041-432f-aff7-490bf1eb78c1/version/v0.1/edit)
- Diagram 2: [Fleet Design - Version 2](https://mermaid.ai/app/projects/0acdaa6a-b219-48ae-a368-945f37358e51/diagrams/c2dc3150-f341-4519-9d9e-62918aa6d64c/version/v0.1/edit)

---

## 16) Embedded Mermaid Diagrams

### 16.1 Architecture (Management + Fleet Pull Model)

```mermaid
flowchart LR
    U[Platform User] --> UI[UI / API Gateway]
    UI --> ORCH[Fleet Orchestrator]
    ORCH --> INV[Cluster Inventory Service]
    ORCH --> GIT[(GitOps Repository)]

    subgraph MGMT[Management Cluster]
      UI
      ORCH
      INV
      OBS[Observability & Status Aggregator]
    end

    subgraph FLEET[Workload Clusters - AWS/GCP/On-Prem]
      C1[Cluster A\nFlux Agent] --> APP1[Application Workloads]
      C2[Cluster B\nFlux Agent] --> APP2[Application Workloads]
      C3[Cluster N\nFlux Agent] --> APP3[Application Workloads]
    end

    GIT --> C1
    GIT --> C2
    GIT --> C3

    C1 --> OBS
    C2 --> OBS
    C3 --> OBS
```

### 16.2 One-Click Deployment Sequence

```mermaid
sequenceDiagram
    participant User as User
    participant UI as UI/API
    participant Orchestrator as Fleet Orchestrator
    participant Inventory as Cluster Inventory
    participant Git as Git Repository
    participant Flux as Cluster Flux Agent
    participant K8s as Cluster Kubernetes API
    participant Obs as Observability

    User->>UI: Select app version + target policy
    UI->>Orchestrator: Create release intent
    Orchestrator->>Inventory: Resolve target clusters by labels
    Inventory-->>Orchestrator: Target cluster list
    Orchestrator->>Git: Commit desired state update
    Git-->>Flux: New revision available (poll/webhook)
    Flux->>K8s: Reconcile Helm/Kustomize manifests
    K8s-->>Flux: Apply success/failure + health
    Flux->>Obs: Report sync and health status
    Obs-->>UI: Aggregate rollout progress
```

### 16.3 Progressive Rollout and Health Gates

```mermaid
flowchart TD
    A[Start Release] --> B[Canary Wave 1-5 clusters]
    B --> C{Health Gate Pass?}
    C -- No --> R[Pause and Rollback]
    C -- Yes --> D[Wave 1 - 5% clusters]
    D --> E{Health Gate Pass?}
    E -- No --> R
    E -- Yes --> F[Wave 2 - 20% clusters]
    F --> G{Health Gate Pass?}
    G -- No --> R
    G -- Yes --> H[Wave 3 - 50% clusters]
    H --> I{Health Gate Pass?}
    I -- No --> R
    I -- Yes --> J[Wave 4 - 100% clusters]
    J --> K[Release Complete]
```

---

## 17) 60-Second Verbal Summary

"I would design a central management cluster for user intent and policy, but use a pull-based GitOps model for execution. Desired state is committed to Git, and each workload cluster runs a local reconciler to pull and apply changes. This scales better for large fleets, isolates failure domains, and gives us strong auditability. I would add progressive rollouts, health gates, and automatic rollback to safely deploy one app across hundreds or thousands of clusters in AWS, GCP, and on-prem environments."

