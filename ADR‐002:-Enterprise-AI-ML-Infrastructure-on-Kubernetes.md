# ADR-002: Enterprise AI/ML Infrastructure on Kubernetes

## Status
Proposed

## Context
Enterprise AI platforms on Kubernetes must support two workload classes with very different runtime behavior:

- **Training workloads** are long-running, throughput-oriented, and often distributed across multiple GPUs.
- **Inference workloads** are latency-sensitive, bursty, and require fast autoscaling.

The core design challenge is how to separate and share expensive GPU resources safely between these workload classes while preserving training SLAs and inference latency objectives.

## Functional Requirements
- Schedule distributed training jobs without partial placement deadlocks.
- Guarantee low-latency inference performance under burst traffic.
- Isolate noisy-neighbor effects between batch and online serving.
- Support efficient GPU utilization, including fractional GPU usage for inference.
- Provide a controlled mechanism to borrow idle training GPUs for lower-priority workloads.

## Non-Functional Requirements
- High GPU utilization while maintaining workload isolation boundaries.
- Predictable training start times and completion reliability.
- P95/P99 inference latency protection during traffic spikes.
- Production-grade observability for GPU health and saturation.
- Security and governance controls for multi-tenant AI teams.

## Decision (Selected High-Level Design)
Adopt a dual-pool GPU architecture with policy-driven borrowing:

- **Training GPU Pool** uses dedicated nodes and whole GPUs for deterministic performance.
- **Inference GPU Pool** uses MIG/time-slicing for higher density and elasticity.
- **Admission and scheduling controls** (Kueue + Volcano + scheduler plugins) enforce placement intent and gang scheduling.
- **Priority-based preemption** allows temporary borrowing of idle training capacity by lower-priority inference/dev workloads.

## Architecture Overview

```mermaid
flowchart TB
    U[User / Application Traffic] --> I[Ingress Controller / API]

    I --> T[Batch Training Pipeline]
    I --> S[Inference Services]

    T --> T1[Framework: Ray / PyTorch]
    T1 --> T2[Scheduler: Kueue + Volcano]
    T2 --> TP[Training GPU Pool]

    S --> S1[Framework: vLLM / Triton]
    S1 --> S2[Autoscaler: KEDA]
    S2 --> IP[Inference GPU Pool]

    TP --> TP1[Taint: gpu=train:NoSchedule]
    TP --> TP2[Whole A100/H100 GPUs]

    IP --> IP1[Taint: gpu=infer:NoSchedule]
    IP --> IP2[MIG / Fractional GPUs]
```

## Core System Components

| Layer | Component | Function and Strategy |
|---|---|---|
| Ingestion and Admission | Kueue / Volcano | Queue incoming training jobs and enforce gang scheduling (all-or-nothing placement) for distributed training. |
| Compute Isolation | Node Pools and Taints | Separate physical node pools via taints/tolerations so long-running training does not degrade latency-sensitive inference APIs. |
| GPU Slicing | NVIDIA MIG / MPS | Partition large GPUs into hardware-isolated slices for inference microservices to improve utilization. |
| Observability | NVIDIA DCGM Exporter | Export GPU temperature, memory bandwidth, and utilization to Prometheus and Grafana for SLO tracking. |

## High-Level Flow

```mermaid
flowchart LR
    User[AI User] --> Platform[AI Platform]
    Platform --> Scheduler[GPU Aware Scheduler]
    Scheduler --> Training[Training Workloads]
    Scheduler --> Inference[Inference Workloads]
    Training --> GPU[GPU Cluster]
    Inference --> GPU
    GPU --> Storage[AI Data Platform]
    GPU --> Network[High Speed Network]
    GPU --> Monitoring[Observability]
    Monitoring --> Ops[Platform Operations]
```

## Detailed Design

```mermaid
flowchart TB
    U[Users / Data Scientists / API Clients]
    U --> E[Entry Layer<br/>Portal + API Gateway + Auth]
    E --> KCP[Kubernetes Control Plane]
    KCP --> SCH[AI Scheduling Layer<br/>Volcano + Kueue + Scheduler Plugins]

    SCH --> TQ[Training Queue<br/>Gang Scheduling]
    SCH --> IQ[Inference Queue<br/>Latency / SLO Aware]

    TQ --> TW[Training Orchestration<br/>Argo + Kubeflow + Ray + PyTorch]
    IQ --> IW[Inference Serving<br/>vLLM / Triton + KEDA]

    TW --> TGPU[Training GPU Pool<br/>Dedicated Whole GPUs]
    IW --> IGPU[Inference GPU Pool<br/>MIG / Time Sharing]

    TGPU --> OP[NVIDIA GPU Operator]
    IGPU --> OP
    OP --> PLUG[Device Plugin + Runtime]
    OP --> MIG[MIG Manager]
    OP --> DCGM[DCGM Exporter]

    TGPU --> NET[High-Performance Network<br/>RDMA / RoCE / NVLink]
    TGPU --> DATA[AI Data Platform<br/>Object Store + Distributed FS + Registry]
    IGPU --> DATA

    KCP --> GOV[Governance Layer<br/>Namespaces + Quotas + RBAC + Policies]
    KCP --> SEC[Security Layer<br/>Secrets + Network Policy + Image Scan]

    DCGM --> OBS[Observability<br/>Prometheus + Grafana + Logs + Traces]
    KCP --> SCALE[Cluster Scaling<br/>Karpenter + Cluster Autoscaler + KEDA]
    SCALE --> TGPU
    SCALE --> IGPU

    %% Color coding
    classDef controlPlane fill:#E8F1FF,stroke:#2F6FEB,stroke-width:2px,color:#0B1F44;
    classDef workload fill:#EAFBF1,stroke:#1A7F37,stroke-width:2px,color:#0D2E17;
    classDef gpuInfra fill:#FFF4E5,stroke:#BC4C00,stroke-width:2px,color:#4A1D00;

    %% Control plane components
    class E,KCP,SCH,TQ,IQ,GOV,SEC,SCALE,OBS controlPlane;
    %% Workload cluster path
    class TW,IW,TGPU,IGPU,NET,DATA workload;
    %% GPU infrastructure components
    class OP,PLUG,MIG,DCGM gpuInfra;
```

### Legend

| Color | Layer | Meaning |
|---|---|---|
| 🔵 Blue | Control Plane | API entry, scheduling, governance, security, observability, and scaling controls |
| 🟢 Green | Workload Cluster Path | Training/inference execution path and data/network dependencies |
| 🟠 Orange | GPU Infrastructure | NVIDIA GPU stack (operator, plugin/runtime, MIG, telemetry) |

### How to read this vertical design
- **Top to bottom flow:** user request enters through platform APIs, passes scheduler decisions, and lands on training or inference GPU pools.
- **Two execution paths:** training path is queue/gang-scheduling heavy; inference path is autoscaling/latency heavy.
- **Shared GPU foundation:** both paths rely on GPU Operator components (device plugin, runtime, MIG, metrics).
- **Cross-cutting controls:** governance, security, scaling, and observability apply to both workload types.

## Interview Framing: Trade-Offs

### 1) Dedicated Node Pools (Safest / Highest Performance)
**Pros**
- Strong compute and memory isolation.
- Minimal noisy-neighbor risk for inference SLOs.
- Simpler operational blast-radius boundaries.

**Cons**
- Lower aggregate GPU utilization.
- Higher infrastructure cost.

### 2) GPU Sharing with MIG (Cost-Optimized / High Efficiency)
**Pros**
- Higher utilization of premium GPUs (A100/H100).
- Better fit for small, bursty inference workloads.
- Hardware-isolated fractional instances.

**Cons**
- Requires Ampere-or-newer GPU support.
- Added provisioning and capacity-planning complexity.

## Next-Step Practice: Borrowing Idle Training GPUs Safely

If training utilization drops (for example, to 30% overnight), use controlled opportunistic scheduling:

1. Define **PriorityClasses**:
   - `training-priority` (high)
   - `dev-inference-priority` (low)
2. Allow low-priority pods to run on training pools using tolerated taints only during policy-approved windows.
3. Enable **scheduler preemption** so high-priority training jobs evict low-priority pods immediately when demand returns.
4. Add guardrails:
   - Queue-level quotas in Kueue
   - PodDisruptionBudgets for critical inference services
   - Time-based admission policy (Kyverno/Gatekeeper)
5. Track reclaim behavior and SLA impact via Prometheus metrics and alerting.

This provides cost-efficient GPU borrowing without violating training SLAs.
