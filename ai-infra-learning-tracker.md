# AI Infrastructure Learning Tracker

A checklist to track progress across AI Infra sub-domains. For each skill: a high-star GitHub project to practice with, and an intro YouTube video for the core concept.

> GitHub star counts are approximate (mid-2026) and grow over time.

**Progress:** 0 / 9 sub-domains completed

---

## For Engineers with Distributed-Systems Experience

If you already have distributed-systems engineering experience, the generic "0-to-1" order below is **not** optimal for you. Your existing knowledge (scheduling, fault tolerance, RPC, consistency, networking) transfers to some layers but **not** to the GPU/numerical layer — which is exactly the technical moat of AI Infra. Use this customized guidance.

### What you can skip / fast-track

- [x] **§4 Containerization & Orchestration** — Skip the beginner Docker/K8s videos. Only add the AI-specific parts: **GPU scheduling** (NVIDIA device plugin, `nvidia.com/gpu`), **KEDA/Karpenter autoscaling on GPU metrics**.
- [x] **§5 Distributed Computing / Ray** — You already know the actor model & scheduling. Skip "What is Ray"; read the [Ray architecture paper (OSDI 2018)](https://www.usenix.org/conference/osdi18/presentation/moritz) and focus on its scheduling / object-store tradeoffs vs systems you know.
- [x] **§7 IaC & Cloud** — You've likely used Terraform. Only add **GPU instances / Spot / multi-AZ cost optimization**.
- [x] **§8 Observability** — You know Prometheus/Grafana/SLOs. Only add **GPU metrics (DCGM exporter)** and LLM-specific signals: TTFT, prefix-cache hit rate, queue depth.

### Where to invest your focus (knowledge gaps)

- [ ] **§1 Compute & GPU Programming — HIGHEST PRIORITY.** Biggest gap. You're used to network/consistency/throughput; here you must internalize **GPU memory hierarchy, CUDA execution model, memory-bandwidth bottlenecks, kernel fusion**.
- [ ] **§2 Distributed Training — RECALIBRATE your intuition.** AllReduce/AllGather are no longer abstract RPC; they're tightly coupled with gradients, VRAM, and the compute graph. Focus on **ZeRO memory sharding** and **NCCL topology awareness (NVLink vs PCIe vs cross-node)**.
- [ ] **§3 Inference & Serving — YOUR QUICK WIN.** **PagedAttention** will feel familiar (it ports OS virtual-memory/paging to the KV cache). Use it as a confidence-building entry point where your OS/distributed intuition pays off.

### Re-ordered learning path (for you)

```
[Quick check] K8s GPU scheduling + GPU observability metrics (1-2 days)
        |
[Play to strength] vLLM / PagedAttention (leverage OS/distributed intuition)
        |
[Main effort] CUDA / GPU programming (biggest gap, invest most)
        |
[Recalibrate] Distributed training: NCCL communication + ZeRO memory sharding
        |
[Integrate] Capstone
```

### New sub-domain to add: AI Networking & Interconnect

Given your background, this is a **differentiator** (heavily weighted in NVIDIA's NCP-AII cert) that builds directly on your existing networking knowledge.

- **Required skills:** RDMA/RoCE, InfiniBand, NCCL topology, GPUDirect, collective-communication tuning
- [ ] **Practice repo:** [NVIDIA/nccl](https://github.com/NVIDIA/nccl) (~3.5k★) — collective communication library
  - Reference: the networking chapters of [stas00/ml-engineering](https://github.com/stas00/ml-engineering)
- [ ] **Intro video:** [What is RDMA / InfiniBand — networking for AI clusters](https://www.youtube.com/results?search_query=RDMA+InfiniBand+explained+AI+cluster)

---

## 1. Compute & GPU Programming
The lowest layer — squeezing performance out of GPUs/accelerators. Separates AI Infra from generic DevOps.

- **Required skills:** CUDA programming, GPU memory hierarchy, NCCL, kernel optimization, C/C++, mixed precision

- [ ] **Practice repo:** [NVIDIA/cuda-samples](https://github.com/NVIDIA/cuda-samples) (~7k★) — official runnable CUDA examples
  - Alt: [NVIDIA/TensorRT](https://github.com/NVIDIA/TensorRT) (~12k★) — inference-kernel optimization
- [ ] **Intro video:** [CUDA Programming Course – High-Performance Computing (freeCodeCamp)](https://www.youtube.com/results?search_query=CUDA+Programming+Course+freeCodeCamp)

---

## 2. Distributed Training
Scaling model training across many GPUs / nodes.

- **Required skills:** Data/model/pipeline/tensor parallelism, PyTorch DDP/FSDP, NCCL collectives, gradient sharding, ZeRO

- [ ] **Practice repo:** [deepspeedai/DeepSpeed](https://github.com/deepspeedai/DeepSpeed) (~42k★) — ZeRO, pipeline & tensor parallelism
  - Alt: [hpcaitech/ColossalAI](https://github.com/hpcaitech/ColossalAI) (~41k★)
- [ ] **Intro video:** [DeepSpeed: Extreme-scale model training (Microsoft Research)](https://www.youtube.com/results?search_query=DeepSpeed+extreme+scale+model+training)

---

## 3. Inference & Model Serving
Serving trained models with high throughput / low latency — highest-demand sub-domain in 2025–2026.

- **Required skills:** KV-cache/PagedAttention, continuous batching, quantization, tensor parallelism, OpenAI-compatible APIs, Triton/vLLM

- [ ] **Practice repo:** [vllm-project/vllm](https://github.com/vllm-project/vllm) (~84k★) — the de-facto LLM serving engine
  - Alt: [triton-inference-server/server](https://github.com/triton-inference-server/server), [sgl-project/sglang](https://github.com/sgl-project/sglang) (~30k★)
  - Read-the-code exercise: [GeeeekExplorer/nano-vllm](https://github.com/GeeeekExplorer/nano-vllm) — minimal vLLM reimplementation
- [ ] **Intro video:** [vLLM Explained – Fast LLM Serving with PagedAttention](https://www.youtube.com/results?search_query=vLLM+PagedAttention+explained)

---

## 4. Containerization & Orchestration
Packaging and scheduling AI workloads reliably — the backbone every other layer runs on.

- **Required skills:** Docker, Kubernetes, Helm, GPU scheduling (NVIDIA device plugin), autoscaling (KEDA/Karpenter), operators

- [ ] **Practice repo:** [ray-project/kuberay](https://github.com/ray-project/kuberay) (~2.6k★) — running distributed AI on K8s
  - Reference: [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) (~110k★)
- [ ] **Intro video:** [Kubernetes Crash Course for Absolute Beginners — TechWorld with Nana](https://www.youtube.com/watch?v=s_o8dwzRlu4)
  - Also: [Docker Tutorial for Beginners — TechWorld with Nana](https://www.youtube.com/watch?v=3c-iBn73dDE)

---

## 5. Distributed Computing / Cluster Runtime
The general-purpose engine that ties training, tuning, and serving together.

- **Required skills:** Task/actor model, resource placement, fault tolerance, scaling Python workloads

- [ ] **Practice repo:** [ray-project/ray](https://github.com/ray-project/ray) (~43k★) — unified compute engine (Train, Tune, Serve, Data)
- [ ] **Intro video:** [Ray Explained – Scaling Python & ML (Anyscale)](https://www.youtube.com/results?search_query=what+is+ray+anyscale)

---

## 6. MLOps & Workflow Orchestration
Automating the model lifecycle: pipelines, experiment tracking, versioning, retraining.

- **Required skills:** MLflow, Airflow, Kubeflow, DVC, CI/CD, model registry, data/feature pipelines, drift detection

- [ ] **Practice repo:** [mlflow/mlflow](https://github.com/mlflow/mlflow) (~19k★) — tracking/registry
  - Orchestration: [apache/airflow](https://github.com/apache/airflow) (~37k★)
- [ ] **Intro video:** [MLflow Tutorial for Beginners](https://www.youtube.com/results?search_query=MLflow+tutorial+for+beginners)
  - Also: [Full Stack Deep Learning — MLOps Infrastructure & Tooling](https://fullstackdeeplearning.com/spring2021/lecture-6/)

---

## 7. Infrastructure as Code (IaC) & Cloud
Reproducibly provisioning GPU clusters and cloud resources.

- **Required skills:** Terraform, Ansible/CloudFormation, AWS/GCP/Azure (IAM, VMs, object storage), networking, cost optimization

- [ ] **Practice repo:** [hashicorp/terraform](https://github.com/hashicorp/terraform) (~44k★)
  - Provider examples: [terraform-aws-modules](https://github.com/terraform-aws-modules)
- [ ] **Intro video:** [Terraform Course – From BEGINNER to PRO — TechWorld with Nana](https://www.youtube.com/watch?v=SLB_c_ayRMo)

---

## 8. Observability & Monitoring
Watching GPU utilization, latency, throughput, and reliability of AI systems.

- **Required skills:** Prometheus, Grafana, OpenTelemetry, GPU metrics (DCGM exporter), SLOs, alerting, scraping `/metrics` endpoints

- [ ] **Practice repo:** [prometheus/prometheus](https://github.com/prometheus/prometheus) (~57k★) + [grafana/grafana](https://github.com/grafana/grafana) (~66k★)
- [ ] **Intro video:** [Prometheus & Grafana Crash Course](https://www.youtube.com/results?search_query=prometheus+grafana+crash+course)

---

## Suggested Learning Order

```
Linux/Cloud + Docker (Level 1-2)
        |
Kubernetes + Terraform + Observability   <- DevOps/Platform core
        |
Ray (distributed runtime)
        |
CUDA/GPU + Distributed Training (DeepSpeed)   <- the "AI" differentiator
        |
vLLM/Triton Inference Serving + MLOps pipelines   <- production AI
```

---

## Capstone Project

- [ ] Deploy **vLLM on Kubernetes** with a GPU node pool
- [ ] Autoscale with **KEDA**
- [ ] Expose metrics to **Prometheus / Grafana**
- [ ] Provision the whole cluster with **Terraform**
- [ ] Add an **MLflow** model registry
- [ ] Add an **Airflow** retraining pipeline

---

## Consolidated Resources

- [ ] [ai-infra-curriculum/ai-infra-engineer-learning](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning) — free, MIT-licensed 10-module curriculum (foundations → LLM infrastructure) with labs
- [ ] [stas00/ml-engineering](https://github.com/stas00/ml-engineering) — the "ML Engineering Open Book," reference for GPU/distributed-training infra
