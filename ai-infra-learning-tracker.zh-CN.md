# AI 基础设施学习追踪清单

用于追踪 AI Infra 各细分领域学习进度的清单。每项技能配有：一个高星 GitHub 项目用于实践，以及一个讲解核心概念的入门 YouTube 视频。

> GitHub 星标数为约数（2026 年年中数据），会持续增长。

**进度：** 0 / 9 个细分领域已完成

---

## 面向有分布式系统开发经验的工程师

如果你已有分布式系统开发经验，下方通用的「从 0 到 1」顺序**并不**适合你。你已有的知识（调度、容错、RPC、一致性、网络）可以迁移到部分层级，但**无法**迁移到 GPU / 数值计算这一层——而这恰恰是 AI Infra 的技术护城河。请使用下面这份定制化指引。

### 可跳过 / 加速的部分

- [x] **§4 容器化与编排** —— 跳过 Docker/K8s 入门视频。**只补 AI 特有部分**：**GPU 调度**（NVIDIA device plugin、`nvidia.com/gpu`）、**基于 GPU 指标的 KEDA/Karpenter 自动扩缩容**。
- [x] **§5 分布式计算 / Ray** —— 你已熟悉 Actor 模型与调度。跳过 "What is Ray"；直接读 [Ray 架构论文（OSDI 2018）](https://www.usenix.org/conference/osdi18/presentation/moritz)，关注它在**调度 / 对象存储**上与你熟悉系统的取舍差异。
- [x] **§7 IaC 与云** —— 你大概率用过 Terraform。只补 **GPU 实例 / Spot / 多可用区成本优化**。
- [x] **§8 可观测性** —— 你熟悉 Prometheus/Grafana/SLO。只补 **GPU 指标（DCGM exporter）**和 LLM 特有信号：TTFT、prefix cache 命中率、队列深度。

### 需要投入重心的部分（知识缺口）

- [ ] **§1 计算与 GPU 编程 —— 最高优先级。** 最大缺口。你习惯关注网络/一致性/吞吐，而这里必须吃透 **GPU 内存层级、CUDA 执行模型、显存带宽瓶颈、kernel fusion**。
- [ ] **§2 分布式训练 —— 校准你的直觉。** AllReduce/AllGather 不再是抽象 RPC，而是和梯度、显存、计算图紧耦合。重点看 **ZeRO 显存分片**和 **NCCL 拓扑感知（NVLink vs PCIe vs 跨节点）**。
- [ ] **§3 推理与服务 —— 你的快速突破口。** **PagedAttention** 会让你倍感亲切（它把 OS 虚拟内存/分页搬到了 KV cache）。用它作为建立信心的切入点，充分发挥你的 OS/分布式直觉。

### 为你重排的学习顺序

```
[快速确认] K8s GPU 调度 + 可观测性的 GPU 指标（1-2 天）
        |
[发挥优势] vLLM / PagedAttention（用 OS/分布式直觉快速吃透）
        |
[重点攻坚] CUDA / GPU 编程（最大缺口，投入最多）
        |
[校准直觉] 分布式训练：NCCL 通信 + ZeRO 显存分片
        |
[整合] Capstone
```

### 新增子领域：AI 网络与互联

以你的背景，这是一项**差异化竞争力**（在 NVIDIA NCP-AII 认证中占比很高），且直接建立在你已有的网络知识之上。

- **所需技能：** RDMA/RoCE、InfiniBand、NCCL 拓扑、GPUDirect、集合通信调优
- [ ] **实践项目：** [NVIDIA/nccl](https://github.com/NVIDIA/nccl)（约 3.5k★）——集合通信库
  - 参考：[stas00/ml-engineering](https://github.com/stas00/ml-engineering) 的网络章节
- [ ] **入门视频：** [RDMA / InfiniBand 是什么 —— 面向 AI 集群的网络](https://www.youtube.com/results?search_query=RDMA+InfiniBand+explained+AI+cluster)

---

## 1. 计算与 GPU 编程
最底层——榨取 GPU / 加速器的极致性能。这是 AI Infra 区别于通用 DevOps 的关键所在。

- **所需技能：** CUDA 编程、GPU 内存层级、NCCL、内核优化、C/C++、混合精度

- [ ] **实践项目：** [NVIDIA/cuda-samples](https://github.com/NVIDIA/cuda-samples)（约 7k★）——官方可运行的 CUDA 示例
  - 备选：[NVIDIA/TensorRT](https://github.com/NVIDIA/TensorRT)（约 12k★）——推理内核优化
- [ ] **入门视频：** [CUDA 编程课程 – 高性能计算（freeCodeCamp）](https://www.youtube.com/results?search_query=CUDA+Programming+Course+freeCodeCamp)

---

## 2. 分布式训练
将模型训练扩展到多 GPU / 多节点。

- **所需技能：** 数据/模型/流水线/张量并行、PyTorch DDP/FSDP、NCCL 集合通信、梯度分片、ZeRO

- [ ] **实践项目：** [deepspeedai/DeepSpeed](https://github.com/deepspeedai/DeepSpeed)（约 42k★）——ZeRO、流水线与张量并行
  - 备选：[hpcaitech/ColossalAI](https://github.com/hpcaitech/ColossalAI)（约 41k★）
- [ ] **入门视频：** [DeepSpeed：面向所有人的超大规模模型训练（Microsoft Research）](https://www.youtube.com/results?search_query=DeepSpeed+extreme+scale+model+training)

---

## 3. 推理与模型服务
以高吞吐 / 低延迟提供已训练模型的服务——2025–2026 年需求最高的细分领域。

- **所需技能：** KV 缓存 / PagedAttention、连续批处理、量化、张量并行、OpenAI 兼容 API、Triton/vLLM

- [ ] **实践项目：** [vllm-project/vllm](https://github.com/vllm-project/vllm)（约 84k★）——事实上的 LLM 服务引擎
  - 备选：[triton-inference-server/server](https://github.com/triton-inference-server/server)、[sgl-project/sglang](https://github.com/sgl-project/sglang)（约 30k★）
  - 读码练习：[GeeeekExplorer/nano-vllm](https://github.com/GeeeekExplorer/nano-vllm)——极简版 vLLM 复现
- [ ] **入门视频：** [vLLM 详解 – 基于 PagedAttention 的高速 LLM 服务](https://www.youtube.com/results?search_query=vLLM+PagedAttention+explained)

---

## 4. 容器化与编排
可靠地打包和调度 AI 工作负载——支撑其他所有层运行的基石。

- **所需技能：** Docker、Kubernetes、Helm、GPU 调度（NVIDIA device plugin）、自动扩缩容（KEDA/Karpenter）、Operator

- [ ] **实践项目：** [ray-project/kuberay](https://github.com/ray-project/kuberay)（约 2.6k★）——在 K8s 上运行分布式 AI
  - 参考：[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)（约 110k★）
- [ ] **入门视频：** [Kubernetes 绝对初学者速成课 — TechWorld with Nana](https://www.youtube.com/watch?v=s_o8dwzRlu4)
  - 另外：[Docker 初学者教程 — TechWorld with Nana](https://www.youtube.com/watch?v=3c-iBn73dDE)

---

## 5. 分布式计算 / 集群运行时
将训练、调优和服务串联起来的通用引擎。

- **所需技能：** 任务/Actor 模型、资源放置、容错、扩展 Python 工作负载

- [ ] **实践项目：** [ray-project/ray](https://github.com/ray-project/ray)（约 43k★）——统一计算引擎（Train、Tune、Serve、Data）
- [ ] **入门视频：** [Ray 详解 – 扩展 Python 与 ML（Anyscale）](https://www.youtube.com/results?search_query=what+is+ray+anyscale)

---

## 6. MLOps 与工作流编排
自动化模型生命周期：流水线、实验跟踪、版本管理、再训练。

- **所需技能：** MLflow、Airflow、Kubeflow、DVC、CI/CD、模型注册表、数据/特征流水线、漂移检测

- [ ] **实践项目：** [mlflow/mlflow](https://github.com/mlflow/mlflow)（约 19k★）——跟踪 / 注册表
  - 编排：[apache/airflow](https://github.com/apache/airflow)（约 37k★）
- [ ] **入门视频：** [MLflow 初学者教程](https://www.youtube.com/results?search_query=MLflow+tutorial+for+beginners)
  - 另外：[Full Stack Deep Learning — MLOps 基础设施与工具](https://fullstackdeeplearning.com/spring2021/lecture-6/)

---

## 7. 基础设施即代码（IaC）与云
以可复现的方式provisioning GPU 集群和云资源。

- **所需技能：** Terraform、Ansible/CloudFormation、AWS/GCP/Azure（IAM、虚拟机、对象存储）、网络、成本优化

- [ ] **实践项目：** [hashicorp/terraform](https://github.com/hashicorp/terraform)（约 44k★）
  - Provider 示例：[terraform-aws-modules](https://github.com/terraform-aws-modules)
- [ ] **入门视频：** [Terraform 课程 – 从初学者到高手 — TechWorld with Nana](https://www.youtube.com/watch?v=SLB_c_ayRMo)

---

## 8. 可观测性与监控
监控 GPU 利用率、延迟、吞吐量以及 AI 系统的可靠性。

- **所需技能：** Prometheus、Grafana、OpenTelemetry、GPU 指标（DCGM exporter）、SLO、告警、抓取 `/metrics` 端点

- [ ] **实践项目：** [prometheus/prometheus](https://github.com/prometheus/prometheus)（约 57k★）+ [grafana/grafana](https://github.com/grafana/grafana)（约 66k★）
- [ ] **入门视频：** [Prometheus 与 Grafana 速成课](https://www.youtube.com/results?search_query=prometheus+grafana+crash+course)

---

## 建议学习顺序

```
Linux/云 + Docker（第 1-2 层）
        |
Kubernetes + Terraform + 可观测性   <- DevOps/平台核心
        |
Ray（分布式运行时）
        |
CUDA/GPU + 分布式训练（DeepSpeed）   <- "AI" 差异化能力
        |
vLLM/Triton 推理服务 + MLOps 流水线   <- 生产级 AI
```

---

## 综合实战项目（Capstone）

- [ ] 在 **Kubernetes** 上部署 **vLLM**，配备 GPU 节点池
- [ ] 使用 **KEDA** 实现自动扩缩容
- [ ] 将指标暴露给 **Prometheus / Grafana**
- [ ] 用 **Terraform** provisioning 整个集群
- [ ] 加入 **MLflow** 模型注册表
- [ ] 加入 **Airflow** 再训练流水线

---

## 综合学习资源

- [ ] [ai-infra-curriculum/ai-infra-engineer-learning](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning)——免费、MIT 许可的 10 个模块课程（从基础到 LLM 基础设施），含实验
- [ ] [stas00/ml-engineering](https://github.com/stas00/ml-engineering)——"ML 工程开放手册"，GPU / 分布式训练基础设施参考
