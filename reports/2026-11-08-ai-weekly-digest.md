# Weekly AI / AI Accelerator Digest

日期：2026-11-08
範圍：過去 7 天（Asia/Taipei）

## Executive Summary

- **LLM** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **agent** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **TPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **GPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **inference** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **multimodal** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。

## 1. Top AI Papers This Week

### [A Generative Foundation Model for Multimodal Tokamak Tasks](https://arxiv.org/abs/2611.08153v1)

- **Authors:** Yingshuai Ji, Haodong Feng, Guohong Deng, Gelin Bian, Yue Wang
- **Source:** arXiv
- **Date:** 2026-11-05
- **One-sentence summary:** Tokamak experiments record diverse measurements, including waveforms, profiles, fields, and scalars, which are used to reconstruct the plasma, forecast its evolution, recover associated control signals, and estimate disruption risk. Most models are built separately for one task and a fixed set of inputs and outputs, a…
- **Why it matters:** Tokamak experiments record diverse measurements, including waveforms, profiles, fields, and scalars, which are used to reconstruct the plasma, forecast its evolution, recover associated control signals, and estimate disruption risk. Most models are built separately for one task and a fixed set of inputs and outputs, a…
- **Tags:** cs.AI, cs.CE

### [StrataFlux: Memory-Hierarchy-Native Low-Bit LLM Inference](https://arxiv.org/abs/2611.08363v1)

- **Authors:** Jake Hyun, Ziyu Zhao, Jae-sun Seo, Mohamed S. Abdelfattah
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** Quantization reduces the memory and bandwidth demands of large language model (LLM) inference but can degrade accuracy; offloading higher-precision data can instead stall generation. We introduce StrataFlux, a framework that challenges this tradeoff by recovering accuracy lost to low-bit weight and key-value (KV) cach…
- **Why it matters:** Quantization reduces the memory and bandwidth demands of large language model (LLM) inference but can degrade accuracy; offloading higher-precision data can instead stall generation. We introduce StrataFlux, a framework that challenges this tradeoff by recovering accuracy lost to low-bit weight and key-value (KV) cach…
- **Tags:** cs.LG, cs.DC

### [AutoCompress: Automated Hardware-Guided Model Compression](https://arxiv.org/abs/2611.08290v1)

- **Authors:** Sheldon Liang, Ali Taghibakhshi, Saurav Muralidharan, Sharath Turuvekere Sreenivas, Ashwath Aithal, Pavlo Molchanov, Nima Tajbakhsh
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** LLM pruning must preserve quality while meeting hardware- and workload-specific constraints on latency, throughput, and memory. Existing pruning workflows often target parameter counts, requiring practitioners to manually select model sizes that meet latency, throughput, and GPU memory limits.
- **Why it matters:** LLM pruning must preserve quality while meeting hardware- and workload-specific constraints on latency, throughput, and memory. Existing pruning workflows often target parameter counts, requiring practitioners to manually select model sizes that meet latency, throughput, and GPU memory limits.
- **Tags:** cs.LG, cs.AI

### [ProQuant: Progressive Quantization-aware Training for Edge MLLMs](https://arxiv.org/abs/2611.08216v1)

- **Authors:** Yufei Xue, Yushi Huang, Jiawei Shao, Pingcheng Dong, Yonghao Tan, Shiyao Li, Kwang-Ting Cheng, Jun Zhang
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** Multi-modal large language models (MLLMs) with impressive perception and understanding capabilities will enable a range of downstream applications. However, their substantial computational and memory requirements hinder the real-world implementation, particularly for resource-constrained edge devices.
- **Why it matters:** Multi-modal large language models (MLLMs) with impressive perception and understanding capabilities will enable a range of downstream applications. However, their substantial computational and memory requirements hinder the real-world implementation, particularly for resource-constrained edge devices.
- **Tags:** cs.CV, cs.CL

### [Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations](https://arxiv.org/abs/2611.08269v1)

- **Authors:** Xiaobo Chen, Genliang Zhu, Ziyuan Wang, Chu Wang
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** After a runtime or API migration, an LLM-repaired procedure can run cleanly yet return wrong results, and a release check on typical test inputs ships it. We report a preregistered study of 73 tasks covering 60 documented changes in CPython, Node.js and SQLite.
- **Why it matters:** After a runtime or API migration, an LLM-repaired procedure can run cleanly yet return wrong results, and a release check on typical test inputs ships it. We report a preregistered study of 73 tasks covering 60 documented changes in CPython, Node.js and SQLite.
- **Tags:** cs.SE, cs.AI

### [FedReason: Large Language Models as Weight-Space Meta-Aggregators for Heterogeneous Federated Learning](https://arxiv.org/abs/2611.08383v1)

- **Authors:** Ali Mohammadi Ruzbahani, Abbas Yazdinejad, Hadis Karimipour
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** Federated learning servers combine client models with a fixed aggregation rule, and each rule in common use is designed for one kind of heterogeneity. We study whether a large language model (LLM) that inspects the client models can choose the rule itself, without any training on the server.
- **Why it matters:** Federated learning servers combine client models with a fixed aggregation rule, and each rule in common use is designed for one kind of heterogeneity. We study whether a large language model (LLM) that inspects the client models can choose the rule itself, without any training on the server.
- **Tags:** cs.CR, cs.AI

### [Terminal-style Mathematical Modeling Bench: The First Agentic and Verifiable Benchmark for Mathematical Modeling](https://arxiv.org/abs/2611.08237v1)

- **Authors:** Xiaojun Wu, Cehao Yang, Xuhui Jiang, Chengjin Xu, Jia Li, Jian Guo
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** Mathematical modeling turns an open-ended real-world problem into assumptions, a model, a solution, and a defended recommendation, and its answers matter only if they are both close to a credible reference and physically feasible; existing benchmarks either score solver fragments or grade reports with an LLM judge, le…
- **Why it matters:** Mathematical modeling turns an open-ended real-world problem into assumptions, a model, a solution, and a defended recommendation, and its answers matter only if they are both close to a credible reference and physically feasible; existing benchmarks either score solver fragments or grade reports with an LLM judge, le…
- **Tags:** cs.CL

### [XStack: A Benchmark for ML Repo Migration](https://arxiv.org/abs/2611.08472v1)

- **Authors:** Linrong Cai, Taiming Lu, Haozhe Chen, Zhuang Liu
- **Source:** arXiv
- **Date:** 2026-11-06
- **One-sentence summary:** ML code should run where researchers choose, not where it was first written. Today, machine learning code mainly lives in two ecosystems, PyTorch on NVIDIA GPUs and JAX on Google TPUs.
- **Why it matters:** ML code should run where researchers choose, not where it was first written. Today, machine learning code mainly lives in two ecosystems, PyTorch on NVIDIA GPUs and JAX on Google TPUs.
- **Tags:** cs.LG, cs.AI

## 2. Industry News

### [Speed Up Image Generation with FLUX 3 Image Klein on NVIDIA Blackwell GPUs](https://developer.nvidia.com/blog/speed-up-image-generation-with-flux-3-image-klein-on-nvidia-blackwell-gpus/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-07
- **Summary:** When deploying diffusion models in design tools, image editors, and visual production workflows, developers must account for inference latency. Generating an...
- **Impact:** When deploying diffusion models in design tools, image editors, and visual production workflows, developers must account for inference latency. Generating an...

### [How NVIDIA Uses AI Agents to Streamline AI Factory Operations](https://developer.nvidia.com/blog/how-nvidia-uses-ai-agents-to-streamline-ai-factory-operations/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-05
- **Summary:** As GPU clusters scale, operations span compute, network, hardware, and scheduling. Site reliability engineers (SREs) often have to examine multiple dashboards...
- **Impact:** As GPU clusters scale, operations span compute, network, hardware, and scheduling. Site reliability engineers (SREs) often have to examine multiple dashboards...

### [Measuring how AI agents handle everyday wet-lab science](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science)

- **Source:** OpenAI News
- **Date:** 2026-11-06
- **Summary:** OpenAI introduces BioBasicsBench, a 100-task benchmark measuring how well AI agents interpret raw experimental data and handle everyday wet-lab science.
- **Impact:** OpenAI introduces BioBasicsBench, a 100-task benchmark measuring how well AI agents interpret raw experimental data and handle everyday wet-lab science.

### [How NVIDIA Factory Operations Blueprint Coordinates AI Agents to Investigate Production Issues](https://developer.nvidia.com/blog/how-nvidia-factory-operations-blueprint-coordinates-ai-agents-to-investigate-production-issues/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-05
- **Summary:** A Siemens report estimates that unplanned downtime costs an average large plant in the surveyed sectors $253 million per year. Whether investigating a failed...
- **Impact:** A Siemens report estimates that unplanned downtime costs an average large plant in the surveyed sectors $253 million per year. Whether investigating a failed...

### [Accelerating Reinforcement Learning Weight Refit with the Reshard Collective](https://developer.nvidia.com/blog/accelerating-reinforcement-learning-weight-refit-with-the-reshard-collective/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-07
- **Summary:** During reinforcement learning (RL) post-training, training trajectories are generated on the fly by running inference with the current policy model. For...
- **Impact:** During reinforcement learning (RL) post-training, training trajectories are generated on the fly by running inference with the current policy model. For...

### [Configure, Certify, and Operate Kubernetes GPU Clusters with NVIDIA DSX OS](https://developer.nvidia.com/blog/configure-certify-and-operate-kubernetes-gpu-clusters-with-nvidia-dsx-os/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-06
- **Summary:** One underperforming GPU can slow an entire distributed training job. The node may pass basic health checks and show normal utilization, leaving operators to...
- **Impact:** One underperforming GPU can slow an entire distributed training job. The node may pass basic health checks and show normal utilization, leaving operators to...

### [Five Ways NVIDIA Co-Design Maximizes the Value of Every Byte in the AI Factory](https://developer.nvidia.com/blog/five-ways-nvidia-co-design-maximizes-the-value-of-every-byte-in-the-ai-factory/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-06
- **Summary:** In an AI factory, high bandwidth memory (HBM)is the fastest, most expensive, and most contested memory tier. Every byte spent on a redundant weight copy, an...
- **Impact:** In an AI factory, high bandwidth memory (HBM)is the fastest, most expensive, and most contested memory tier. Every byte spent on a redundant weight copy, an...

### [ToyBlocks: A controlled world for robot learning and evaluation](https://huggingface.co/blog/allenai/toyblocks)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-06
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

## 3. Open Source Projects

### [langgenius/dify](https://github.com/langgenius/dify)

- **Stars:** 160,643
- **Language:** Python
- **Updated date:** 2026-11-08
- **Summary:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.
- **Why it is useful:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

### [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

- **Stars:** 79,103
- **Language:** Python
- **Updated date:** 2026-11-08
- **Summary:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.
- **Why it is useful:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.

### [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)

- **Stars:** 68,052
- **Language:** JavaScript
- **Updated date:** 2026-11-07
- **Summary:** Stop renting your intelligence. Own it with AnythingLLM.
- **Why it is useful:** Stop renting your intelligence. Own it with AnythingLLM.

### [deepset-ai/haystack](https://github.com/deepset-ai/haystack)

- **Stars:** 26,943
- **Language:** Python
- **Updated date:** 2026-11-07
- **Summary:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.
- **Why it is useful:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.

### [Jit-Roy/WeeLLM](https://github.com/Jit-Roy/WeeLLM)

- **Stars:** 150
- **Language:** Python
- **Updated date:** 2026-11-07
- **Summary:** WeeLLM runs large diffusion models with as little as 4 GB of VRAM, without any quantization. It dynamically determines how many layers can fit within the available VRAM and streams the text encoder and transformer layers to the GPU layer by layer, enabling inference on hardware with limited VRAM.
- **Why it is useful:** WeeLLM runs large diffusion models with as little as 4 GB of VRAM, without any quantization. It dynamically determines how many layers can fit within the available VRAM and streams the text encoder and transformer layers to the GPU layer by layer, enabling inference on hardware with limited VRAM.

### [OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2)

- **Stars:** 4,739
- **Language:** C++
- **Updated date:** 2026-11-08
- **Summary:** Fast inference engine for Transformer models
- **Why it is useful:** Fast inference engine for Transformer models

### [mem0ai/mem0](https://github.com/mem0ai/mem0)

- **Stars:** 68,599
- **Language:** Python
- **Updated date:** 2026-11-07
- **Summary:** The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists.
- **Why it is useful:** The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists.

### [labring/FastGPT](https://github.com/labring/FastGPT)

- **Stars:** 29,999
- **Language:** TypeScript
- **Updated date:** 2026-11-08
- **Summary:** FastGPT is a knowledge-based platform built on the LLMs, offers a comprehensive suite of out-of-the-box capabilities such as data processing, RAG retrieval, and visual AI workflow orchestration, letting you easily develop and deploy complex question-answering systems without the need for extensive setup or configurati…
- **Why it is useful:** FastGPT is a knowledge-based platform built on the LLMs, offers a comprehensive suite of out-of-the-box capabilities such as data processing, RAG retrieval, and visual AI workflow orchestration, letting you easily develop and deploy complex question-answering systems without the need for extensive setup or configurati…

## 4. AI Accelerator & Hardware Trends

### [A Generative Foundation Model for Multimodal Tokamak Tasks](https://arxiv.org/abs/2611.08153v1)

- **Source:** arXiv
- **Date:** 2026-11-05
- **Summary:** Tokamak experiments record diverse measurements, including waveforms, profiles, fields, and scalars, which are used to reconstruct the plasma, forecast its evolution, recover associated control signals, and estimate disruption risk. Most models are built separately for one task and a fixed set of inputs and outputs, a…
- **Hardware relevance:** Tokamak experiments record diverse measurements, including waveforms, profiles, fields, and scalars, which are used to reconstruct the plasma, forecast its evolution, recover associated control signals, and estimate disruption risk. Most models are built separately for one task and a fixed set of inputs and outputs, a…
- **Keywords:** TPU, NPU

### [StrataFlux: Memory-Hierarchy-Native Low-Bit LLM Inference](https://arxiv.org/abs/2611.08363v1)

- **Source:** arXiv
- **Date:** 2026-11-06
- **Summary:** Quantization reduces the memory and bandwidth demands of large language model (LLM) inference but can degrade accuracy; offloading higher-precision data can instead stall generation. We introduce StrataFlux, a framework that challenges this tradeoff by recovering accuracy lost to low-bit weight and key-value (KV) cach…
- **Hardware relevance:** Quantization reduces the memory and bandwidth demands of large language model (LLM) inference but can degrade accuracy; offloading higher-precision data can instead stall generation. We introduce StrataFlux, a framework that challenges this tradeoff by recovering accuracy lost to low-bit weight and key-value (KV) cach…
- **Keywords:** GPU

### [AutoCompress: Automated Hardware-Guided Model Compression](https://arxiv.org/abs/2611.08290v1)

- **Source:** arXiv
- **Date:** 2026-11-06
- **Summary:** LLM pruning must preserve quality while meeting hardware- and workload-specific constraints on latency, throughput, and memory. Existing pruning workflows often target parameter counts, requiring practitioners to manually select model sizes that meet latency, throughput, and GPU memory limits.
- **Hardware relevance:** LLM pruning must preserve quality while meeting hardware- and workload-specific constraints on latency, throughput, and memory. Existing pruning workflows often target parameter counts, requiring practitioners to manually select model sizes that meet latency, throughput, and GPU memory limits.
- **Keywords:** GPU

### [Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations](https://arxiv.org/abs/2611.08269v1)

- **Source:** arXiv
- **Date:** 2026-11-06
- **Summary:** After a runtime or API migration, an LLM-repaired procedure can run cleanly yet return wrong results, and a release check on typical test inputs ships it. We report a preregistered study of 73 tasks covering 60 documented changes in CPython, Node.js and SQLite.
- **Hardware relevance:** After a runtime or API migration, an LLM-repaired procedure can run cleanly yet return wrong results, and a release check on typical test inputs ships it. We report a preregistered study of 73 tasks covering 60 documented changes in CPython, Node.js and SQLite.
- **Keywords:** TPU, NPU

### [FedReason: Large Language Models as Weight-Space Meta-Aggregators for Heterogeneous Federated Learning](https://arxiv.org/abs/2611.08383v1)

- **Source:** arXiv
- **Date:** 2026-11-06
- **Summary:** Federated learning servers combine client models with a fixed aggregation rule, and each rule in common use is designed for one kind of heterogeneity. We study whether a large language model (LLM) that inspects the client models can choose the rule itself, without any training on the server.
- **Hardware relevance:** Federated learning servers combine client models with a fixed aggregation rule, and each rule in common use is designed for one kind of heterogeneity. We study whether a large language model (LLM) that inspects the client models can choose the rule itself, without any training on the server.
- **Keywords:** TPU

### [XStack: A Benchmark for ML Repo Migration](https://arxiv.org/abs/2611.08472v1)

- **Source:** arXiv
- **Date:** 2026-11-06
- **Summary:** ML code should run where researchers choose, not where it was first written. Today, machine learning code mainly lives in two ecosystems, PyTorch on NVIDIA GPUs and JAX on Google TPUs.
- **Hardware relevance:** ML code should run where researchers choose, not where it was first written. Today, machine learning code mainly lives in two ecosystems, PyTorch on NVIDIA GPUs and JAX on Google TPUs.
- **Keywords:** TPU, GPU

### [MCUFlowNet: Hardware-Aware Neural Architecture Search for Optical Flow on Microcontrollers](https://arxiv.org/abs/2611.08147v1)

- **Source:** arXiv
- **Date:** 2026-11-05
- **Summary:** Dense optical flow allows small drones to avoid obstacles. However, few dense optical flow networks are designed for microcontrollers (MCUs) with neural accelerators, whose on-chip SRAM limits the input resolution.
- **Hardware relevance:** Dense optical flow allows small drones to avoid obstacles. However, few dense optical flow networks are designed for microcontrollers (MCUs) with neural accelerators, whose on-chip SRAM limits the input resolution.
- **Keywords:** TPU, NPU

### [Beyond K/V Caches: Cross-Model State Handoff in Hybrid Linear-Attention LLMs](https://arxiv.org/abs/2611.08133v1)

- **Source:** arXiv
- **Date:** 2026-11-05
- **Summary:** Production deployments often use different models to balance cost and quality through cascading, routing, and switching models during long conversations. Context accumulates across turns.
- **Hardware relevance:** Production deployments often use different models to balance cost and quality through cascading, routing, and switching models during long conversations. Context accumulates across turns.
- **Keywords:** TPU, NPU

## 5. What I Should Study Next

- LLM
- agent
- FPGA / ASIC accelerator architecture
- systolic arrays and dataflow
- quantized inference optimization

## 6. Suggested Reading Order

1. 先讀 Industry News，建立本週產業背景。
2. 接著瀏覽 Open Source Projects，動手理解工具與工作流。
3. 再讀 Top AI Papers，掌握方法、實驗與 benchmark。
4. 最後深入 AI Accelerator & Hardware Trends，串連架構、效能與系統限制。
