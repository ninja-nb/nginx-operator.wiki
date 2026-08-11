# ADR-004: Nutanix NKP Platform Architecture

## Status
Proposed

## Context
Reference architecture for running Kubernetes clusters with a management-plane-first design and Cluster API lifecycle operations.

## Key Terms (CAPI / CAPX / CAPA / CAPG / CAPZ)

- **CAPI (Cluster API)**: Kubernetes-native project that manages Kubernetes cluster lifecycle declaratively using CRDs and controllers. You define desired state in CRs, and controllers reconcile that state.
- **CAPI Core**: Common controllers and APIs that are cloud-agnostic (for example `Cluster`, `MachineDeployment`, and health/lifecycle orchestration).
- **Infrastructure Provider**: A CAPI extension that knows how to create infra resources on a specific platform.
- **CAPX**: Cluster API Provider Nutanix. Reconciles Nutanix-specific CRDs and calls Prism APIs to create/update/delete cluster infrastructure.
- **CAPA**: Cluster API Provider AWS. Reconciles AWS-specific CRDs and calls AWS APIs (for example VPC/EC2/LB-related resources).
- **CAPG**: Cluster API Provider GCP. Reconciles GCP-specific CRDs and calls GCP APIs for networking/compute/load-balancing resources.
- **CAPZ**: Cluster API Provider Azure. Reconciles Azure-specific CRDs and calls Azure APIs (ARM/VNet/VM-related resources).
- **Control Plane Provider**: Provider controller/resources responsible for API server/etcd/control-plane node lifecycle for a target cluster.
- **Bootstrap Provider**: Provider/resources that generate node bootstrap data (for example kubeadm cloud-init user data) so instances join the target cluster.
- **CRD (CustomResourceDefinition)**: API extension that adds new Kubernetes resource types (for example `Cluster`, `NutanixCluster`, `AWSCluster`).
- **Reconcile Loop**: Controller pattern where desired state from CRs is continuously compared to actual state and corrected until they match.

### How These Terms Map to This ADR

- Diagram 1 (`High-Level Platform Context`) shows **where** CAPI and providers sit in the overall platform.
- Diagram 2 (`CRD-to-Provider Provisioning Flow (Authoritative)`) shows **how** CAPI core + CAPX/CAPA/CAPG/CAPZ process CRDs to provision infrastructure per provider.

## High-Level Platform Context

```mermaid
flowchart TB
  PE["Platform Engineer"]

  subgraph MGMT["Management Cluster (NKP)"]
    direction TB
    UI["UI / API"]
    Auth["Auth (OIDC/LDAP/RBAC/SSO)"]
    Fleet["Fleet / Workspaces"]
    CAPI["CAPI Management Plane"]
    GitOps["GitOps Controller"]
    Policy["Policy & Security"]
    Obs["Observability Stack"]
  end

  subgraph INFRA["Infrastructure Providers"]
    direction TB
    P1["Nutanix Provider APIs"]
    P2["AWS Provider APIs"]
    P3["GCP Provider APIs"]
    P4["Azure Provider APIs"]
  end

  subgraph WK["Workload Clusters"]
    direction TB
    W1["Nutanix Cluster"]
    W2["AWS Cluster"]
    W3["GCP Cluster"]
    W4["Azure Cluster"]
  end

  PE --> UI
  UI --> Auth
  UI --> Fleet
  Fleet --> CAPI
  CAPI --> P1
  CAPI --> P2
  CAPI --> P3
  CAPI --> P4

  P1 --> W1
  P2 --> W2
  P3 --> W3
  P4 --> W4

  GitOps --> W1
  GitOps --> W2
  GitOps --> W3
  GitOps --> W4

  Policy --> W1
  Policy --> W2
  Policy --> W3
  Policy --> W4

  W1 -. telemetry/status .-> Obs
  W2 -. telemetry/status .-> Obs
  W3 -. telemetry/status .-> Obs
  W4 -. telemetry/status .-> Obs

  classDef actor fill:#f3e5f5,stroke:#8e24aa,color:#4a148c,stroke-width:1px;
  classDef mgmt fill:#e8f0fe,stroke:#1a73e8,color:#0b3d91,stroke-width:1px;
  classDef infra fill:#fff4e5,stroke:#ef6c00,color:#7a3e00,stroke-width:1px;
  classDef workload fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20,stroke-width:1px;

  class PE actor;
  class UI,Auth,Fleet,CAPI,GitOps,Policy,Obs mgmt;
  class P1,P2,P3,P4 infra;
  class W1,W2,W3,W4 workload;
```

### Service Descriptions (Architecture Diagram)

- **Platform Engineer**: initiates cluster lifecycle operations through NKP.
- **UI / API**: control entry point for cluster requests and day-2 operations.
- **Auth (OIDC/LDAP/RBAC/SSO)**: enforces identity, authentication, and authorization.
- **Fleet / Workspaces**: organizes clusters by tenant, environment, and lifecycle workflow.
- **CAPI Management Plane**: handles declarative lifecycle orchestration for workload clusters.
- **Infrastructure Providers**: provider API layers used to provision cloud/on-prem resources.
- **Workload Clusters**: Kubernetes clusters created on each provider.
- **GitOps Controller**: applies platform/application manifests into workload clusters.
- **Policy & Security**: enforces guardrails, compliance, and security baselines.
- **Observability Stack**: receives telemetry/status and provides centralized dashboards/alerts.

Detailed CRD object interactions and provider-specific provisioning behavior are captured in Diagram 2.

## Propagation Model

### Policy and Security to Workload Clusters

- Management defines baseline policy bundles and guardrails
- GitOps applies policy manifests into each workload cluster
- Cluster-local policy engines enforce continuously
- Compliance and drift status is aggregated back to management

### Observability to Workload Clusters

- Management defines a standard telemetry package
- GitOps deploys telemetry agents/collectors to each workload cluster
- Cluster-local collectors ship metrics, logs, and traces to central backends
- Central dashboards and alerting provide fleet-wide visibility

## CRD-to-Provider Provisioning Flow (Authoritative)

This flow isolates how Cluster API CRDs drive infrastructure provisioning per cloud provider, and how a workload cluster becomes ready.

```mermaid
flowchart TB
  U["Platform Engineer"] --> NKP["NKP UI / API"]
  NKP --> APPLY["Create cluster spec in management cluster"]

  subgraph MGMT["Management Cluster"]
    direction TB
    CL["Cluster CR (cluster.x-k8s.io)"]
    CP["ControlPlane CR (provider-specific)"]
    MD["MachineDeployment CR"]
    MHC["MachineHealthCheck CR (optional)"]

    NIX["NutanixCluster CR"]
    AWS["AWSCluster CR"]
    GCP["GCPCluster CR"]
    AZR["AzureCluster CR"]
  end

  APPLY --> CL
  CL --> CP
  CL --> MD
  CL -. optional .-> MHC

  CL --> NIX
  CL --> AWS
  CL --> GCP
  CL --> AZR

  subgraph CAPI_CTRL["CAPI + Provider Controllers"]
    direction TB
    CORE["CAPI Core Controllers"]
    CAPX["CAPX Controller"]
    CAPA["CAPA Controller"]
    CAPG["CAPG Controller"]
    CAPZ["CAPZ Controller"]
  end

  CL --> CORE
  CP --> CORE
  MD --> CORE
  NIX --> CAPX
  AWS --> CAPA
  GCP --> CAPG
  AZR --> CAPZ

  subgraph CLOUD["Infrastructure APIs"]
    direction TB
    PRISM["Nutanix Prism Central API"]
    EC2["AWS APIs (EC2/VPC/LB/IAM)"]
    GCE["GCP APIs (Compute/VPC/IAM/LB)"]
    ARM["Azure APIs (ARM/VNet/VMSS/LB)"]
  end

  CAPX --> PRISM
  CAPA --> EC2
  CAPG --> GCE
  CAPZ --> ARM

  PRISM --> NODES_NIX["Nutanix VMs + Network + LB"]
  EC2 --> NODES_AWS["AWS Instances + Network + LB"]
  GCE --> NODES_GCP["GCP Instances + Network + LB"]
  ARM --> NODES_AZR["Azure VMs + Network + LB"]

  NODES_NIX --> BOOT["Bootstrap nodes (kubeadm/cloud-init)"]
  NODES_AWS --> BOOT
  NODES_GCP --> BOOT
  NODES_AZR --> BOOT

  BOOT --> READY["Workload Kubernetes Cluster Ready"]
  READY --> STATUS["Status/conditions updated on Cluster CR"]

  classDef actor fill:#f3e5f5,stroke:#8e24aa,color:#4a148c,stroke-width:1px;
  classDef mgmt fill:#e8f0fe,stroke:#1a73e8,color:#0b3d91,stroke-width:1px;
  classDef crd fill:#e3f2fd,stroke:#1565c0,color:#0d47a1,stroke-width:1px;
  classDef infra fill:#fff4e5,stroke:#ef6c00,color:#7a3e00,stroke-width:1px;
  classDef workload fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20,stroke-width:1px;

  class U actor;
  class NKP,APPLY,CORE,CAPX,CAPA,CAPG,CAPZ,BOOT,READY,STATUS mgmt;
  class CL,CP,MD,MHC,NIX,AWS,GCP,AZR crd;
  class PRISM,EC2,GCE,ARM infra;
  class NODES_NIX,NODES_AWS,NODES_GCP,NODES_AZR workload;
```

### Service Descriptions (CRD Provisioning Flow)

- **NKP UI / API**: accepts cluster creation/update requests and persists desired state.
- **Cluster CR**: root object that binds control plane, workers, and provider infrastructure references.
- **ControlPlane CR**: defines API server/etcd/control-plane node strategy for the target cluster.
- **MachineDeployment CR**: manages desired worker node pools and rolling updates.
- **MachineHealthCheck CR (optional)**: remediates unhealthy machines based on health policies.
- **Provider CRDs (`NutanixCluster`, `AWSCluster`, `GCPCluster`, `AzureCluster`)**: encode provider-specific networking/compute/load-balancer requirements.
- **CAPI Core Controllers**: reconcile generic cluster lifecycle resources and ownership flow.
- **CAPX/CAPA/CAPG/CAPZ Controllers**: translate provider CRDs into provider API calls.
- **Provider APIs**: execute create/update/delete of infra primitives in each cloud platform.
- **Provider Infrastructure Outputs**: VMs/instances, network constructs, and load balancers created per provider.
- **Bootstrap Step**: installs Kubernetes components (for example, kubeadm/cloud-init flow).
- **Cluster Ready + Status Update**: marks cluster conditions and readiness back on management CRDs.

## Architecture Review Thread (Round 2)

### Review Checks

- Verified arrows represent valid control flow only (no provider-to-provider or cluster-to-cluster dependency arrows).
- Confirmed CRD-to-controller-to-provider API flow is explicit for all four providers.
- Marked `MachineHealthCheck` linkage as optional to match real deployment patterns.
- Confirmed telemetry direction is from workload clusters to observability stack.
- Kept terminology consistent with CAPI lifecycle constructs and provider-controller model.

### Corrections Applied

- Converted `Cluster -> MachineHealthCheck` from mandatory solid arrow to optional dashed arrow.
- Added service-level descriptions under both diagrams so each component role is explicit.
- Retained consistent visual style (`flowchart TB`, class colors, and grouped subgraphs) with the rest of ADR-004.

## Design Notes

- Management-first control model for provisioning and day-2 operations
- CAPI as declarative lifecycle API for create/scale/upgrade/repair
- Provider-specific infrastructure adapters under a common control pattern
- Parallel workload subsystems with consistent policy and telemetry controls
