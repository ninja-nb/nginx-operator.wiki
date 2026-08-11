# ADR-004 - Nutanix NKP Design

This page captures a reference architecture for running Kubernetes clusters on Nutanix Kubernetes Platform (NKP), with a management-plane-first design and Cluster API based lifecycle operations.

## Architecture Diagram

```mermaid
flowchart TB

User["Platform Engineer"]

subgraph MGMT["NKP Management Cluster"]
  UI["UI / API"]
  Auth["Auth (OIDC/LDAP/RBAC/SSO)"]
  Fleet["Fleet / Workspaces"]
  CAPI["CAPI + Controllers"]
  LCM["Lifecycle Management"]
  GitOps["FluxCD GitOps"]
  Obs["Observability Stack"]
  Policy["Policy & Security"]
end

subgraph INFRA["Nutanix Infrastructure"]
  CAPX["CAPI Provider Nutanix (CAPX)"]
  Prism["Prism Central APIs"]
  AHV["AHV Compute"]
  Net["Network/Subnets/IPAM"]
  Stor["Storage/Volumes"]
  Img["VM Images"]
end

subgraph WK["Workload Cluster"]
  CP["Control Plane (API/Scheduler/Controller/etcd)"]
  Workers["Worker Nodes"]
  Runtime["containerd"]
  CNI["CNI"]
  CSI["Nutanix CSI"]
  CCM["Cloud Controller Manager"]
  Ingress["Ingress / LB"]
  Apps["Apps / Services"]
end

User --> UI
UI --> Auth
UI --> Fleet
UI --> CAPI
Fleet --> LCM
LCM --> CAPI
GitOps --> WK
Policy --> MGMT
Policy --> WK
Obs --> MGMT
Obs --> WK

CAPI --> CAPX
CAPX --> Prism
Prism --> AHV
Prism --> Net
Prism --> Stor
Prism --> Img

AHV --> CP
AHV --> Workers

CP --> Runtime
Workers --> Runtime
CP --> CNI
CP --> CSI
CP --> CCM
Ingress --> Apps
```

## Design Notes

- **Management-first control model**: NKP management cluster hosts the control services that drive provisioning, fleet operations, governance, and day-2 lifecycle tasks.
- **Open lifecycle APIs**: CAPI is the core declarative interface for create/scale/upgrade/repair flows.
- **Nutanix infrastructure binding**: CAPX translates CAPI intents into Prism Central API operations for AHV-based VM infrastructure.
- **Parallel workload subsystems**: CNI, CSI, ingress, and runtime are related but not serially chained; they operate as independent cluster subsystems.
- **GitOps and policy posture**: Flux-based GitOps and policy/security controls are represented as platform capabilities acting across workload clusters (and, where applicable, management components).

## Validation References

- NKP product architecture and capabilities: [Nutanix Kubernetes Platform](https://www.nutanix.com/products/kubernetes-management-platform)
- CAPX repository (Cluster API Provider for Nutanix): [cluster-api-provider-nutanix](https://github.com/nutanix-cloud-native/cluster-api-provider-nutanix)
- CAPX Prism credential and API interaction details: [CAPX Credential Management](https://opendocs.nutanix.com/capx/latest/credential_management/)
- Existing project wiki target page: [Nutanix NKP design](https://github.com/ninja-nb/nginx-operator/wiki/Nutanix-NKP-design)