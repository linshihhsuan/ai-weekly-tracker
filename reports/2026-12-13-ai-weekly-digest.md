# Weekly AI / AI Accelerator Digest

日期：2026-12-13
範圍：過去 7 天（Asia/Taipei）

## Executive Summary

- **agent** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **LLM** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **TPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **multimodal** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **inference** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **GPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。

## 1. Top AI Papers This Week

### [From Vibe-Coding to Verified-Coding: A Case Study in Human-Architected, AI-Assisted, Human-Audited Verification of MoE-Inference Support in nano-vLLM](https://arxiv.org/abs/2612.16993v1)

- **Authors:** Jun Yang, Wei Zhang, Kexin Pei, Shyam Ramji
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** AI4Code models have made "vibe-coding" routine, yet the correctness of AI-generated code still rests on testing, not verification. As agents grow able to draft proofs cheaply, a division of labor emerges: a domain expert architects the system and states each subcomponent's properties, an AI agent drafts the proofs, a…
- **Why it matters:** AI4Code models have made "vibe-coding" routine, yet the correctness of AI-generated code still rests on testing, not verification. As agents grow able to draft proofs cheaply, a division of labor emerges: a domain expert architects the system and states each subcomponent's properties, an AI agent drafts the proofs, a…
- **Tags:** cs.AI, cs.PF, cs.SE

### [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326v1)

- **Authors:** Nataliya Kosmyna, Eugene Hauptmann, Diane Balallo, Pattie Maes
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forg…
- **Why it matters:** Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forg…
- **Tags:** cs.HC, cs.AI

### [LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers](https://arxiv.org/abs/2612.17080v1)

- **Authors:** Jiayu Qin, Shipeng Bai, You Wu, Hong Liu, Xili Wang, Pingwei Sun, Jianchao Tan, Jiacheng Li, He Zhang, Yifan Lu, Jiaqi Zhang, Kefeng Zhang, Yuchen Xie, Xunliang Cai
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating pre…
- **Why it matters:** Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating pre…
- **Tags:** cs.LG

### [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1)

- **Authors:** Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel, Lunbo Xu, Xiaohui Tao, Zhe Gan
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning.
- **Why it matters:** Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning.
- **Tags:** cs.CV, cs.AI, cs.IR

### [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174v1)

- **Authors:** Siqi Wan, Jingwen Chen, Yehao Li, Yingwei Pan, Ting Yao, Tao Mei
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request.
- **Why it matters:** Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request.
- **Tags:** cs.CV, cs.MM

### [CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping](https://arxiv.org/abs/2612.17119v1)

- **Authors:** Jiaojiao Han, Zhenjie Wan, Xiujin Liu, Jinman Zhao, Minghao Guo, Mengru Wang, Julian McAuley, Xin Xu
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based t…
- **Why it matters:** Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based t…
- **Tags:** cs.CL, cs.AI, cs.LG

### [AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems](https://arxiv.org/abs/2612.17228v1)

- **Authors:** Yueli He, Haotai Weng, Aavyan Kapoor, Eugene Wu, Nairen Cao, Qian Xie
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows.
- **Why it matters:** Choosing a model for each role in an LLM workflow requires comparing complete assignments on task quality and deployment cost. Evaluating every assignment becomes expensive as the number of roles and candidate models grows.
- **Tags:** cs.LG, cs.AI, cs.MA, cs.SE

### [SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering](https://arxiv.org/abs/2612.17180v1)

- **Authors:** Naixuan Huang, Huihui Fang, Ziyuan Yang, Si Yong Yeo, Zhiqi Shen
- **Source:** arXiv
- **Date:** 2026-12-11
- **One-sentence summary:** Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA).
- **Why it matters:** Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA).
- **Tags:** cs.CV

## 2. Industry News

### [Serve More Shoppers at Once: Scale Your Retail AI Assistant with NVIDIA Nemotron](https://developer.nvidia.com/blog/serve-more-shoppers-at-once-scale-your-retail-ai-assistant-with-nvidia-nemotron/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-12
- **Summary:** Third-party AI agents have opened a new channel for retailers to reach shoppers. But because those agents sit between the retailer and the shopper, a...
- **Impact:** Third-party AI agents have opened a new channel for retailers to reach shoppers. But because those agents sit between the retailer and the shopper, a...

### [How to Evaluate Autonomous Vehicle Behavior and Safety Performance with NVIDIA Halos SAFE](https://developer.nvidia.com/blog/how-to-evaluate-autonomous-vehicle-behavior-and-safety-performance-with-nvidia-halos-safe/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-11
- **Summary:** Safety validation of autonomous vehicles (AVs) requires coverage of a wide range of driving scenarios, including rare, high-risk interactions. The volume of...
- **Impact:** Safety validation of autonomous vehicles (AVs) requires coverage of a wide range of driving scenarios, including rare, high-risk interactions. The volume of...

### [Training the next Olmo with Google Cloud TPUs](https://huggingface.co/blog/allenai/google-cloud-neurips)

- **Source:** Hugging Face Blog
- **Date:** 2026-12-10
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [Introducing GPT‑6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)

- **Source:** OpenAI News
- **Date:** 2026-12-12
- **Summary:** We’re introducing GPT‑6.3 Astra, our new flagship model for your hardest work.
- **Impact:** We’re introducing GPT‑6.3 Astra, our new flagship model for your hardest work.

### [Easing power grid congestion](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)

- **Source:** Google DeepMind Blog
- **Date:** 2026-12-11
- **Summary:** CANOS-PST and CANOS-Switch help grid operators relieve power grid congestion in milliseconds.
- **Impact:** CANOS-PST and CANOS-Switch help grid operators relieve power grid congestion in milliseconds.

### [QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU](https://huggingface.co/blog/qvac/transcribepsy2)

- **Source:** Hugging Face Blog
- **Date:** 2026-12-10
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [Investing in San Francisco](https://openai.com/index/investing-in-san-francisco-housing)

- **Source:** OpenAI News
- **Date:** 2026-12-10
- **Summary:** OpenAI is committing up to $100 million in loans to the Housing Accelerator Fund. The goal is to help stalled housing projects in San Francisco break ground.
- **Impact:** OpenAI is committing up to $100 million in loans to the Housing Accelerator Fund. The goal is to help stalled housing projects in San Francisco break ground.

### [How Mazda and OpenAI are rethinking automotive design with Astra](https://openai.com/index/mazda-openai-automotive-design-astra)

- **Source:** OpenAI News
- **Date:** 2026-12-10
- **Summary:** Mazda and OpenAI explore AI agents for automotive design, using simulations to test crash components, improve aerodynamics, and inform future research.
- **Impact:** Mazda and OpenAI explore AI agents for automotive design, using simulations to test crash components, improve aerodynamics, and inform future research.

## 3. Open Source Projects

### [langgenius/dify](https://github.com/langgenius/dify)

- **Stars:** 162,964
- **Language:** Python
- **Updated date:** 2026-12-13
- **Summary:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.
- **Why it is useful:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

### [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

- **Stars:** 24,317
- **Language:** Python
- **Updated date:** 2026-12-13
- **Summary:** AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / her…
- **Why it is useful:** AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / her…

### [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

- **Stars:** 82,009
- **Language:** Python
- **Updated date:** 2026-12-13
- **Summary:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.
- **Why it is useful:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.

### [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)

- **Stars:** 48,157
- **Language:** TypeScript
- **Updated date:** 2026-12-13
- **Summary:** The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more.
- **Why it is useful:** The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more.

### [OpenNMT/CTranslate2](https://github.com/OpenNMT/CTranslate2)

- **Stars:** 4,792
- **Language:** C++
- **Updated date:** 2026-12-13
- **Summary:** Fast inference engine for Transformer models
- **Why it is useful:** Fast inference engine for Transformer models

### [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)

- **Stars:** 69,173
- **Language:** JavaScript
- **Updated date:** 2026-12-12
- **Summary:** Stop renting your intelligence. Own it with AnythingLLM.
- **Why it is useful:** Stop renting your intelligence. Own it with AnythingLLM.

### [pytorch/ao](https://github.com/pytorch/ao)

- **Stars:** 3,046
- **Language:** Python
- **Updated date:** 2026-12-13
- **Summary:** PyTorch native quantization for training and inference
- **Why it is useful:** PyTorch native quantization for training and inference

### [deepset-ai/haystack](https://github.com/deepset-ai/haystack)

- **Stars:** 27,215
- **Language:** Python
- **Updated date:** 2026-12-12
- **Summary:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.
- **Why it is useful:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.

## 4. AI Accelerator & Hardware Trends

### [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](https://arxiv.org/abs/2612.17326v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forg…
- **Hardware relevance:** Humans are fragile species, we evolved to survive in societies, working together, relying closely on how we model other humans' performance and behaviors, ultimately making information our survival currency. Cognitively, there is a tax on all information we input, output, process, keep, remember, and even when we forg…
- **Keywords:** TPU, NPU

### [LoopExit: Prefill Early Exit with Cache Sharing for Looped Transformers](https://arxiv.org/abs/2612.17080v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating pre…
- **Hardware relevance:** Looped Transformers deepen computation without adding parameters by iterating a shared block of layers across $R$ rounds, yet running every prompt token through all $R$ rounds inflates time to first token while per-round KV caches limit multi-turn concurrency. Existing remedies either share KV without accelerating pre…
- **Keywords:** GPU

### [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request.
- **Hardware relevance:** Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request.
- **Keywords:** TPU, NPU

### [CAFE: Cost-efficient Agentic Explanation of SAE Features via Stagnation-aware Early Stopping](https://arxiv.org/abs/2612.17119v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based t…
- **Hardware relevance:** Sparse Autoencoders (SAEs) have improved the interpretability of large language models (LLMs) by decomposing dense representations into sparse features, but explaining these features remains a significant challenge. Recent agentic explainers tackle this problem by iterative hypothesis refinement and activation-based t…
- **Keywords:** TPU

### [SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering](https://arxiv.org/abs/2612.17180v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA).
- **Hardware relevance:** Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA).
- **Keywords:** NPU

### [Learning Acoustic Scene Decomposition](https://arxiv.org/abs/2612.17263v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** We study the problem of decomposing a single audio recording into the latent factors that produced it: the dry audio of each source and the room impulse response (RIR) through which it reaches the listener. Existing methods tackle pieces of this problem in isolation, focusing on RIR estimation, audio source separation…
- **Hardware relevance:** We study the problem of decomposing a single audio recording into the latent factors that produced it: the dry audio of each source and the room impulse response (RIR) through which it reaches the listener. Existing methods tackle pieces of this problem in isolation, focusing on RIR estimation, audio source separation…
- **Keywords:** NPU

### [EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices](https://arxiv.org/abs/2612.17232v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs.
- **Hardware relevance:** A video assistant on a phone or smart glasses must keep pace with the camera, retrieve events from long ago, and speak only when it should. Current streaming video LLMs miss at least one of these needs.
- **Keywords:** GPU

### [Softmax Transformers Adaptively Learn Heterogeneous Functions in In-Context Nonparametric Regression](https://arxiv.org/abs/2612.17155v1)

- **Source:** arXiv
- **Date:** 2026-12-11
- **Summary:** We investigate the generalization performance of Transformers in an in-context nonparametric regression setting. While Transformers have been shown to learn general classes of smooth functions in-context, it remains unclear whether Transformers can learn functions whose smoothness varies across the input domain.
- **Hardware relevance:** We investigate the generalization performance of Transformers in an in-context nonparametric regression setting. While Transformers have been shown to learn general classes of smooth functions in-context, it remains unclear whether Transformers can learn functions whose smoothness varies across the input domain.
- **Keywords:** NPU, ISCA

## 5. What I Should Study Next

- agent
- LLM
- FPGA / ASIC accelerator architecture
- systolic arrays and dataflow
- quantized inference optimization

## 6. Suggested Reading Order

1. 先讀 Industry News，建立本週產業背景。
2. 接著瀏覽 Open Source Projects，動手理解工具與工作流。
3. 再讀 Top AI Papers，掌握方法、實驗與 benchmark。
4. 最後深入 AI Accelerator & Hardware Trends，串連架構、效能與系統限制。
