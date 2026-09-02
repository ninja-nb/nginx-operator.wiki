# nginx-operator Wiki Home

This wiki is the landing page for architecture and implementation review of `nginx-operator`.
It is organized as ADRs so reviewers can quickly move from platform decisions to actual operator code.
The recommended reading order intentionally moves from platform architecture to workload and operator depth.

## ADR Index (Recommended Reading Order)


1. [ADR-001: Fleet Application Deployment Platform (GitOps Pull Model)](https://github.com/ninja-nb/nginx-operator/wiki/02%20-%20ADR-001%20-%20Fleet%20Application%20Deployment%20Platform%20-%20System%20Design%20Wiki) for fleet-wide deployment strategy and scaling model
2. [ADR-002: Enterprise AI/ML Infrastructure on Kubernetes](https://github.com/ninja-nb/nginx-operator/wiki/03%20-%20ADR-002%20-%20Enterprise%20AI%20ML%20Infrastructure%20on%20Kubernetes) for AI/ML GPU scheduling and resource sharing trade-offs
3. [ADR-003: NGINX Operator Design Q&A](https://github.com/ninja-nb/nginx-operator/wiki/04%20-%20ADR-003%20-%20NGINX%20Operator%20Design%20Q%26A) for operator implementation/debugging depth
4. [ADR-004: Nutanix NKP Platform Architecture Case Study](https://github.com/ninja-nb/nginx-operator/wiki/01%20-%20ADR-004%20-%20Nutanix%20NKP%20Design) for NKP architecture and platform understanding


## What This Demonstrates
- Platform architecture thinking (management-plane-first design)
- Kubernetes operations at scale (fleet, GitOps, policy, observability)
- Practical operator engineering and troubleshooting
- Trade-off reasoning across performance, reliability, and cost

## Actual Operator Implementation

Use these links to review the production-facing code and behavior:

- [Controller Reconcile Logic (`internal/controller/nginxcluster_controller.go`)](https://github.com/ninja-nb/nginx-operator/blob/main/internal/controller/nginxcluster_controller.go)
- [Controller Tests (`internal/controller/nginxcluster_controller_test.go`)](https://github.com/ninja-nb/nginx-operator/blob/main/internal/controller/nginxcluster_controller_test.go)
- [CRD API Types (`api/v1/nginxcluster_types.go`)](https://github.com/ninja-nb/nginx-operator/blob/main/api/v1/nginxcluster_types.go)
- [Sample Custom Resource (`config/samples/platform_v1_nginxcluster.yaml`)](https://github.com/ninja-nb/nginx-operator/blob/main/config/samples/platform_v1_nginxcluster.yaml)
- [Project README (run/deploy/verify)](https://github.com/ninja-nb/nginx-operator/blob/main/README.md)

## Start Here (Fast Path)

1. Read `ADR-004` for NKP platform architecture context.
2. Read `ADR-001` for fleet deployment model and rollout safety.
3. Read `ADR-002` for AI/ML workload placement and GPU governance trade-offs.
4. Read `ADR-003` for operator behavior and debugging depth.
5. Open controller code and tests to validate implementation quality.
