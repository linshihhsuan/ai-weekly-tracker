# Weekly AI / AI Accelerator Digest

日期：2026-11-29
範圍：過去 7 天（Asia/Taipei）

## Executive Summary

- **LLM** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **inference** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **agent** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **TPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **multimodal** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **GPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。

## 1. Top AI Papers This Week

### [Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848v1)

- **Authors:** Tingrui Huang, Yuanyuan Deng, Qingren Yao, Joaquin Vanschoren, Mykola Pechenizkiy, Songgaojun Deng
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** Large language models (LLMs) are increasingly applied to time series reasoning. However, current evaluations often give models events in chronological order and already matched to the time series.
- **Why it matters:** Large language models (LLMs) are increasingly applied to time series reasoning. However, current evaluations often give models events in chronological order and already matched to the time series.
- **Tags:** cs.LG

### [Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing](https://arxiv.org/abs/2611.34700v1)

- **Authors:** Yichang Luo, Hourun Zhu, Shixiong Liu, Kan Wei, Shi Liang, Yidan Zhang, Lei Wang
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** Remote sensing scene understanding requires multimodal large language models (MLLMs) to interpret queried targets in relation to nearby objects and surrounding structures, which serve as spatial references or define the scope of an answer. However, standard answers and bounding boxes often leave these contextual relat…
- **Why it matters:** Remote sensing scene understanding requires multimodal large language models (MLLMs) to interpret queried targets in relation to nearby objects and surrounding structures, which serve as spatial references or define the scope of an answer. However, standard answers and bounding boxes often leave these contextual relat…
- **Tags:** cs.CV

### [One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation](https://arxiv.org/abs/2611.34760v1)

- **Authors:** Daiwei Chen, Anda He, Binwei Yao, Junjie Hu, Ramya Korlakai Vinayak
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity.
- **Why it matters:** Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity.
- **Tags:** cs.LG, cs.AI, cs.CL

### [Hierarchical Graph Metanetworks](https://arxiv.org/abs/2611.34726v1)

- **Authors:** Ioannis Kalogeropoulos, Giorgos Bouritsas, Yannis Panagakis
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** The emerging field of weight space learning has demonstrated the potential to enable metanetworks, i.e. models that process neural network (NN) data, to support several steps of the machine learning lifecycle, from model optimisation to evaluation and adaptation.
- **Why it matters:** The emerging field of weight space learning has demonstrated the potential to enable metanetworks, i.e. models that process neural network (NN) data, to support several steps of the machine learning lifecycle, from model optimisation to evaluation and adaptation.
- **Tags:** cs.LG

### [ProbFaS: Probabilistic Video Frame Selection for MLLMs via Multi-Fidelity Calibration](https://arxiv.org/abs/2611.34903v1)

- **Authors:** Tianru Zhang, Mayank Nautiyal, Hugo Eidmann, Prashant Singh, Ekta Vats
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** Processing long videos with multimodal large language models (MLLMs) is prohibitively expensive, making informative frame selection essential for accurate video understanding. The default uniform sampling often misses task-relevant keyframes, while recent training-free selectors instead pick frames by how well each on…
- **Why it matters:** Processing long videos with multimodal large language models (MLLMs) is prohibitively expensive, making informative frame selection essential for accurate video understanding. The default uniform sampling often misses task-relevant keyframes, while recent training-free selectors instead pick frames by how well each on…
- **Tags:** cs.CV

### [SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator](https://arxiv.org/abs/2611.34750v1)

- **Authors:** Xiang Li, Hongyu Zhou, Ya-Li Li, Tao Li, Rui Zhang, Junjie Lai, Weihua Zhang, Shengjin Wang
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** LLM agents have made remarkable progress in robot manipulation, yet they suffer from expensive inference, dense step-by-step control, and tool bottlenecks. We introduce SOLVE, a training-free, versatile and efficient agent policy: a multimodal LLM agent writes a sparse, ordered sequence of 6-DoF end-effector keyposes…
- **Why it matters:** LLM agents have made remarkable progress in robot manipulation, yet they suffer from expensive inference, dense step-by-step control, and tool bottlenecks. We introduce SOLVE, a training-free, versatile and efficient agent policy: a multimodal LLM agent writes a sparse, ordered sequence of 6-DoF end-effector keyposes…
- **Tags:** cs.RO, cs.CV

### [Distractor-Robust Reinforcement Learning via Variational Bisimulation](https://arxiv.org/abs/2611.34641v1)

- **Authors:** Benjamin Freed, Vivaan Singh, Dean Zadok, Roberto Calandra, Jeff Schneider, Howie Choset
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** Model-based reinforcement learning (MBRL) promises data efficiency and generalization, but typical reconstruction-based objectives encourage models to waste representational capacity on task-irrelevant distractors. We introduce VIBES (Variational Inference for Bisimulation-based Encoded States), a new objective that r…
- **Why it matters:** Model-based reinforcement learning (MBRL) promises data efficiency and generalization, but typical reconstruction-based objectives encourage models to waste representational capacity on task-irrelevant distractors. We introduce VIBES (Variational Inference for Bisimulation-based Encoded States), a new objective that r…
- **Tags:** cs.LG

### [Diverse Alternative Reasoning Traces for Hard Math Problems](https://arxiv.org/abs/2611.34928v1)

- **Authors:** Lukas Aichberger, Adam Golinski, Arno Blaas, Arwen Bradley, Jacob Springer, Mehrdad Farajtabar, Michael Kirchhof, Sinead Williamson
- **Source:** arXiv
- **Date:** 2026-11-26
- **One-sentence summary:** Post-training large language models (LLMs) for mathematical reasoning often relies on accepted traces whose final answers pass a verifier. For hard math problems, however, such traces can be rare under independent Monte Carlo (MC) sampling.
- **Why it matters:** Post-training large language models (LLMs) for mathematical reasoning often relies on accepted traces whose final answers pass a verifier. For hard math problems, however, such traces can be rare under independent Monte Carlo (MC) sampling.
- **Tags:** cs.CL, cs.AI, cs.LG

## 2. Industry News

### [Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon](https://huggingface.co/blog/ggml-org/llamacpp-amd-bench)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-26
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [Where scientists draw the line on AI agents](https://huggingface.co/blog/allenai/where-scientists-draw-the-line-on-ai-agents)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-26
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference](https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-26
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [Taking Trainium3 to the Track: Generating Videos with LTX-2.5](https://huggingface.co/blog/video-trainium3)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-27
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [How to Optimize NVFP4 Attention on NVIDIA RTX Blackwell Through Register Recycling](https://developer.nvidia.com/blog/how-to-optimize-nvfp4-attention-on-nvidia-rtx-blackwell-through-register-recycling/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-26
- **Summary:** Attention can be a major bottleneck when serving world foundation models, where long sequences make inference computationally demanding. On NVIDIA Hopper and...
- **Impact:** Attention can be a major bottleneck when serving world foundation models, where long sequences make inference computationally demanding. On NVIDIA Hopper and...

### [Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems](https://huggingface.co/blog/training-swarms)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-26
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [How to Run NVIDIA Cosmos 3 on Local AI Devices Using Hugging Face Diffusers](https://developer.nvidia.com/blog/how-to-run-nvidia-cosmos-3-on-local-ai-devices-using-hugging-face-diffusers/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-11-25
- **Summary:** Running video generation models locally can be challenging when model weights and intermediate data exceed available GPU memory. NVIDIA Cosmos 3 Nano is a world...
- **Impact:** Running video generation models locally can be challenging when model weights and intermediate data exceed available GPU memory. NVIDIA Cosmos 3 Nano is a world...

### [Hill-climbing Inkling 2 Mini inference on one RTX PRO 6000](https://huggingface.co/blog/inkling-2-mini-inference-hillclimb)

- **Source:** Hugging Face Blog
- **Date:** 2026-11-25
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

## 3. Open Source Projects

### [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book)

- **Stars:** 60,191
- **Language:** Python
- **Updated date:** 2026-11-29
- **Summary:** 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码
- **Why it is useful:** 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码

### [langgenius/dify](https://github.com/langgenius/dify)

- **Stars:** 162,083
- **Language:** Python
- **Updated date:** 2026-11-29
- **Summary:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.
- **Why it is useful:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

### [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

- **Stars:** 81,098
- **Language:** Python
- **Updated date:** 2026-11-29
- **Summary:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.
- **Why it is useful:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.

### [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

- **Stars:** 146,080
- **Language:** Python
- **Updated date:** 2026-11-29
- **Summary:** 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- **Why it is useful:** 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.

### [deepset-ai/haystack](https://github.com/deepset-ai/haystack)

- **Stars:** 27,128
- **Language:** Python
- **Updated date:** 2026-11-28
- **Summary:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.
- **Why it is useful:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.

### [OmniJev/Flide](https://github.com/OmniJev/Flide)

- **Stars:** 584
- **Language:** Python
- **Updated date:** 2026-11-29
- **Summary:** 🔥🔥 The extremely fast inference engine for Jev-style decision models, up to 9.5x faster than vLLM and SGLang
- **Why it is useful:** 🔥🔥 The extremely fast inference engine for Jev-style decision models, up to 9.5x faster than vLLM and SGLang

### [OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2)

- **Stars:** 4,773
- **Language:** C++
- **Updated date:** 2026-11-28
- **Summary:** Fast inference engine for Transformer models
- **Why it is useful:** Fast inference engine for Transformer models

### [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)

- **Stars:** 53,958
- **Language:** TypeScript
- **Updated date:** 2026-11-29
- **Summary:** Your AI workspace for models, agents, and productivity.
- **Why it is useful:** Your AI workspace for models, agents, and productivity.

## 4. AI Accelerator & Hardware Trends

### [Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** Large language models (LLMs) are increasingly applied to time series reasoning. However, current evaluations often give models events in chronological order and already matched to the time series.
- **Hardware relevance:** Large language models (LLMs) are increasingly applied to time series reasoning. However, current evaluations often give models events in chronological order and already matched to the time series.
- **Keywords:** TPU, NPU

### [One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation](https://arxiv.org/abs/2611.34760v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity.
- **Hardware relevance:** Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity.
- **Keywords:** TPU

### [Hierarchical Graph Metanetworks](https://arxiv.org/abs/2611.34726v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** The emerging field of weight space learning has demonstrated the potential to enable metanetworks, i.e. models that process neural network (NN) data, to support several steps of the machine learning lifecycle, from model optimisation to evaluation and adaptation.
- **Hardware relevance:** The emerging field of weight space learning has demonstrated the potential to enable metanetworks, i.e. models that process neural network (NN) data, to support several steps of the machine learning lifecycle, from model optimisation to evaluation and adaptation.
- **Keywords:** NPU

### [Distractor-Robust Reinforcement Learning via Variational Bisimulation](https://arxiv.org/abs/2611.34641v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** Model-based reinforcement learning (MBRL) promises data efficiency and generalization, but typical reconstruction-based objectives encourage models to waste representational capacity on task-irrelevant distractors. We introduce VIBES (Variational Inference for Bisimulation-based Encoded States), a new objective that r…
- **Hardware relevance:** Model-based reinforcement learning (MBRL) promises data efficiency and generalization, but typical reconstruction-based objectives encourage models to waste representational capacity on task-irrelevant distractors. We introduce VIBES (Variational Inference for Bisimulation-based Encoded States), a new objective that r…
- **Keywords:** ISCA

### [What Is a Theory Worth to an LLM Solver? Measuring, Inducing, and Merging Theories in Context](https://arxiv.org/abs/2611.34751v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** Mathematicians solve problems faster when they know the right theory. We ask how much a stated theory is worth to a large language model (LLM) solver, and whether a model can write that theory itself.
- **Hardware relevance:** Mathematicians solve problems faster when they know the right theory. We ask how much a stated theory is worth to a large language model (LLM) solver, and whether a model can write that theory itself.
- **Keywords:** NPU

### [High-Fidelity Image Matting with Pixel-Space Diffusion Transformers](https://arxiv.org/abs/2611.34929v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** Diffusion models have shown strong potential for image matting by transferring generative priors learned from large-scale pretraining. However, existing approaches largely rely on latent diffusion models, whose compressed representations and VAE-based reconstruction introduce a mismatch with the high-frequency precisi…
- **Hardware relevance:** Diffusion models have shown strong potential for image matting by transferring generative priors learned from large-scale pretraining. However, existing approaches largely rely on latent diffusion models, whose compressed representations and VAE-based reconstruction introduce a mismatch with the high-frequency precisi…
- **Keywords:** NPU

### [Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](https://arxiv.org/abs/2611.34907v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** Real-time autoregressive video generators stream minutes of video and accept new prompts on the fly, but struggle to keep people, objects, and places consistent over a long interactive story. Agent systems provide such memory for offline multi-shot generation, yet they read the whole script in advance, plan each shot…
- **Hardware relevance:** Real-time autoregressive video generators stream minutes of video and accept new prompts on the fly, but struggle to keep people, objects, and places consistent over a long interactive story. Agent systems provide such memory for offline multi-shot generation, yet they read the whole script in advance, plan each shot…
- **Keywords:** GPU

### [Routeability Before Routing: Routeability Audit Protocol (RAP) and RouteabilityBench for Audited LLM Model Selection](https://arxiv.org/abs/2611.34825v1)

- **Source:** arXiv
- **Date:** 2026-11-26
- **Summary:** LLM routing aims to choose, for each prompt, which model in a portfolio is most likely to answer correctly. This only makes sense when the benchmark contains enough prompt-specific variation for different models to be best on different inputs.
- **Hardware relevance:** LLM routing aims to choose, for each prompt, which model in a portfolio is most likely to answer correctly. This only makes sense when the benchmark contains enough prompt-specific variation for different models to be best on different inputs.
- **Keywords:** NPU

## 5. What I Should Study Next

- LLM
- inference
- FPGA / ASIC accelerator architecture
- systolic arrays and dataflow
- quantized inference optimization

## 6. Suggested Reading Order

1. 先讀 Industry News，建立本週產業背景。
2. 接著瀏覽 Open Source Projects，動手理解工具與工作流。
3. 再讀 Top AI Papers，掌握方法、實驗與 benchmark。
4. 最後深入 AI Accelerator & Hardware Trends，串連架構、效能與系統限制。
