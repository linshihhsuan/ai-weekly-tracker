# Weekly AI / AI Accelerator Digest

日期：2026-12-06
範圍：過去 7 天（Asia/Taipei）

## Executive Summary

- **TPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **LLM** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **inference** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **multimodal** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **GPU** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。
- **agent** 是本週高頻主題，相關內容橫跨研究、產業或硬體動態。

## 1. Top AI Papers This Week

### [USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](https://arxiv.org/abs/2612.06141v1)

- **Authors:** Nathan Elger, Jun Zhou, Ben Torkian, Adam Frederiksen, Myk Milligan, Bob Doran, David Reddy, Beth Woods, Harry Jenkins, Chris Drake, Austin Blackwell, Paul Sagona
- **Source:** arXiv
- **Date:** 2026-12-04
- **One-sentence summary:** Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs.
- **Why it matters:** Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs.
- **Tags:** cs.AI, cs.CL

### [MosaicAttention: Dual-Pooled Sparse Attention for Accelerating Multi-View 3D Geometry Transformers](https://arxiv.org/abs/2612.05940v1)

- **Authors:** Zhizhen Pan, Yufa Zhou, Rui Ding, Xiaoling Zhou, Weize Ma, Jun Lin, Pu Zhao, Xuan Shen
- **Source:** arXiv
- **Date:** 2026-12-03
- **One-sentence summary:** Feed-forward multi-view geometry Transformers estimate camera poses and scene geometry from input images in a single forward pass, leveraging global attention to integrate information across views. However, the quadratic computational complexity of global attention poses a substantial bottleneck for long-sequence infe…
- **Why it matters:** Feed-forward multi-view geometry Transformers estimate camera poses and scene geometry from input images in a single forward pass, leveraging global attention to integrate information across views. However, the quadratic computational complexity of global attention poses a substantial bottleneck for long-sequence infe…
- **Tags:** cs.CV

### [Next-WAM: Any-to-any World Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.05971v1)

- **Authors:** Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang, Ryan Ji, Shuo Jiang, Runwei Guan, Peiwen Sun, Fei Zhou, Chuang Yu, Mingxing Wen, Xiangyu Yue
- **Source:** arXiv
- **Date:** 2026-12-03
- **One-sentence summary:** Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions.
- **Why it matters:** Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions.
- **Tags:** cs.RO, cs.CV

### [RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs](https://arxiv.org/abs/2612.06109v1)

- **Authors:** Sihang Zhao, Chengjie Jiang, Jing Li, Yunqi Zhou, Jiafeng Yan, Jonathan Li
- **Source:** arXiv
- **Date:** 2026-12-04
- **One-sentence summary:** Processing ultra-high-resolution remote sensing images with multimodal large language models incurs substantial computational overhead due to long visual token sequences. Existing pruning methods typically remove visual tokens after the vision encoder, reducing the cost of downstream reasoning while leaving the visual…
- **Why it matters:** Processing ultra-high-resolution remote sensing images with multimodal large language models incurs substantial computational overhead due to long visual token sequences. Existing pruning methods typically remove visual tokens after the vision encoder, reducing the cost of downstream reasoning while leaving the visual…
- **Tags:** cs.CV

### [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)

- **Authors:** Jerry Xiong, Ying Shen, Ismini Lourentzou
- **Source:** arXiv
- **Date:** 2026-12-04
- **One-sentence summary:** Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existin…
- **Why it matters:** Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existin…
- **Tags:** cs.CV, cs.AI

### [Fast Training, Faster Inference: Mask-Driven Multi-Token Prediction for Speech LLMs](https://arxiv.org/abs/2612.06192v1)

- **Authors:** Haoning Xu, Zhaoqing Li, Shuang Liu, Huimeng Wang, Youjun Chen, Wenqian Cui, Jiajun Deng, Tianzi Wang, Wang Geng, Xiang Wen, Xunying Liu
- **Source:** arXiv
- **Date:** 2026-12-04
- **One-sentence summary:** Speech language models encode a few seconds of audio as hundreds of acoustic tokens. Predicting several tokens in one forward pass can shorten synthesis, but inserting extra prediction positions during training leaves less room for real speech in each sequence.
- **Why it matters:** Speech language models encode a few seconds of audio as hundreds of acoustic tokens. Predicting several tokens in one forward pass can shorten synthesis, but inserting extra prediction positions during training leaves less room for real speech in each sequence.
- **Tags:** eess.AS, cs.AI

### [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](https://arxiv.org/abs/2612.06157v1)

- **Authors:** Zhihao Tang, Chao Li, Jun Zhao
- **Source:** arXiv
- **Date:** 2026-12-04
- **One-sentence summary:** Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still rele…
- **Why it matters:** Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still rele…
- **Tags:** cs.AI

### [Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence](https://arxiv.org/abs/2612.06016v1)

- **Authors:** Zijian Zhang, Wenqing Tian, Lihua Zhang, Qiang Liu, Liang Wang
- **Source:** arXiv
- **Date:** 2026-12-04
- **One-sentence summary:** Spatial reasoning, 3D reconstruction, and novel-view synthesis describe complementary aspects of the physical world, yet are typically isolated, limiting exchange between semantic and geometric evidence. We present TinkerCube, a coordinated multimodal model connecting spatial understanding, target-view geometry predic…
- **Why it matters:** Spatial reasoning, 3D reconstruction, and novel-view synthesis describe complementary aspects of the physical world, yet are typically isolated, limiting exchange between semantic and geometric evidence. We present TinkerCube, a coordinated multimodal model connecting spatial understanding, target-view geometry predic…
- **Tags:** cs.CV

## 2. Industry News

### [Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization](https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-05
- **Summary:** In LLM training, Model FLOPs Utilization (MFU) and Hardware FLOPs Utilization (HFU) are key measures of ML training efficiency. But how do we measure them at...
- **Impact:** In LLM training, Model FLOPs Utilization (MFU) and Hardware FLOPs Utilization (HFU) are key measures of ML training efficiency. But how do we measure them at...

### [Combine Tile Code and SIMT Library Calls in One Kernel with NVIDIA CUDA Tile](https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-04
- **Summary:** NVIDIA CUDA Tile enables you to write GPU kernels in terms of tiles instead of threads. You load a tile of data, operate on it as a whole, and store the result....
- **Impact:** NVIDIA CUDA Tile enables you to write GPU kernels in terms of tiles instead of threads. You load a tile of data, operate on it as a whole, and store the result....

### [How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models](https://developer.nvidia.com/blog/how-nvidia-nim-tuning-delivers-2x-throughput-for-open-models/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-05
- **Summary:** When a new open model is released, inference teams need to get it into production quickly and efficiently. That means selecting a compatible checkpoint,...
- **Impact:** When a new open model is released, inference teams need to get it into production quickly and efficiently. That means selecting a compatible checkpoint,...

### [How to Validate an AI Factory Software Stack Ahead of Hardware Delivery](https://developer.nvidia.com/blog/how-to-validate-an-ai-factory-software-stack-ahead-of-hardware-delivery/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-04
- **Summary:** Test the GPU stack without GPU hardware using NVIDIA Mokka, then run it on the NVIDIA DSX Air simulation platform. AI factories bring together some of the most...
- **Impact:** Test the GPU stack without GPU hardware using NVIDIA Mokka, then run it on the NVIDIA DSX Air simulation platform. AI factories bring together some of the most...

### [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography)

- **Source:** OpenAI News
- **Date:** 2026-12-05
- **Summary:** OpenAI and Anthropic report weaknesses in some cryptography used online and support faster adoption of NIST’s post-quantum standards, which are unaffected.
- **Impact:** OpenAI and Anthropic report weaknesses in some cryptography used online and support faster adoption of NIST’s post-quantum standards, which are unaffected.

### [Expanding AI access for California’s public servants](https://openai.com/index/expanding-ai-access-california-government)

- **Source:** OpenAI News
- **Date:** 2026-12-05
- **Summary:** Eligible California state and local agencies can get ChatGPT Enterprise with no monthly platform fee per user and 50% off usage. Learn how to request a quote.
- **Impact:** Eligible California state and local agencies can get ChatGPT Enterprise with no monthly platform fee per user and 50% off usage. Learn how to request a quote.

### [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)

- **Source:** Hugging Face Blog
- **Date:** 2026-12-04
- **Summary:** No summary was provided by the source.
- **Impact:** No summary was provided by the source.

### [Sierra completes 3 months of work in 2 days with Codex](https://openai.com/business/customer-stories/sierra-internal-ai-codex)

- **Source:** OpenAI News
- **Date:** 2026-12-04
- **Summary:** Sierra uses Codex to build and scale an internal AI platform that helps employees find answers, prepare for meetings, ship code, and more.
- **Impact:** Sierra uses Codex to build and scale an internal AI platform that helps employees find answers, prepare for meetings, ship code, and more.

## 3. Open Source Projects

### [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)

- **Stars:** 68,948
- **Language:** JavaScript
- **Updated date:** 2026-12-06
- **Summary:** Stop renting your intelligence. Own it with AnythingLLM.
- **Why it is useful:** Stop renting your intelligence. Own it with AnythingLLM.

### [langgenius/dify](https://github.com/langgenius/dify)

- **Stars:** 162,496
- **Language:** Python
- **Updated date:** 2026-12-06
- **Summary:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.
- **Why it is useful:** Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without rebuilding the stack.

### [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)

- **Stars:** 81,586
- **Language:** Python
- **Updated date:** 2026-12-06
- **Summary:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.
- **Why it is useful:** Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.

### [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)

- **Stars:** 47,876
- **Language:** TypeScript
- **Updated date:** 2026-12-06
- **Summary:** The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more.
- **Why it is useful:** The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more.

### [deepset-ai/haystack](https://github.com/deepset-ai/haystack)

- **Stars:** 27,172
- **Language:** Python
- **Updated date:** 2026-12-05
- **Summary:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.
- **Why it is useful:** Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and generation.

### [bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book)

- **Stars:** 60,884
- **Language:** Python
- **Updated date:** 2026-12-05
- **Summary:** 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码
- **Why it is useful:** 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码

### [pytorch/ao](https://github.com/pytorch/ao)

- **Stars:** 3,042
- **Language:** Python
- **Updated date:** 2026-12-06
- **Summary:** PyTorch native quantization for training and inference
- **Why it is useful:** PyTorch native quantization for training and inference

### [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

- **Stars:** 147,030
- **Language:** Python
- **Updated date:** 2026-12-05
- **Summary:** 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.
- **Why it is useful:** 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source.

## 4. AI Accelerator & Hardware Trends

### [USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](https://arxiv.org/abs/2612.06141v1)

- **Source:** arXiv
- **Date:** 2026-12-04
- **Summary:** Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs.
- **Hardware relevance:** Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs.
- **Keywords:** TPU, GPU

### [MosaicAttention: Dual-Pooled Sparse Attention for Accelerating Multi-View 3D Geometry Transformers](https://arxiv.org/abs/2612.05940v1)

- **Source:** arXiv
- **Date:** 2026-12-03
- **Summary:** Feed-forward multi-view geometry Transformers estimate camera poses and scene geometry from input images in a single forward pass, leveraging global attention to integrate information across views. However, the quadratic computational complexity of global attention poses a substantial bottleneck for long-sequence infe…
- **Hardware relevance:** Feed-forward multi-view geometry Transformers estimate camera poses and scene geometry from input images in a single forward pass, leveraging global attention to integrate information across views. However, the quadratic computational complexity of global attention poses a substantial bottleneck for long-sequence infe…
- **Keywords:** TPU, NPU

### [Next-WAM: Any-to-any World Action Model for Robotic Manipulation](https://arxiv.org/abs/2612.05971v1)

- **Source:** arXiv
- **Date:** 2026-12-03
- **Summary:** Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions.
- **Hardware relevance:** Vision-Language-Action (VLA) models and World-Action Models (WAMs) have advanced robot manipulation by leveraging multimodal understanding and predictive modeling, respectively. Nevertheless, both paradigms struggle to jointly reason over task intent, forecast visual outcomes, and output precise actions.
- **Keywords:** TPU

### [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312v1)

- **Source:** arXiv
- **Date:** 2026-12-04
- **Summary:** Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existin…
- **Hardware relevance:** Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existin…
- **Keywords:** TPU, GPU

### [Fast Training, Faster Inference: Mask-Driven Multi-Token Prediction for Speech LLMs](https://arxiv.org/abs/2612.06192v1)

- **Source:** arXiv
- **Date:** 2026-12-04
- **Summary:** Speech language models encode a few seconds of audio as hundreds of acoustic tokens. Predicting several tokens in one forward pass can shorten synthesis, but inserting extra prediction positions during training leaves less room for real speech in each sequence.
- **Hardware relevance:** Speech language models encode a few seconds of audio as hundreds of acoustic tokens. Predicting several tokens in one forward pass can shorten synthesis, but inserting extra prediction positions during training leaves less room for real speech in each sequence.
- **Keywords:** TPU, GPU

### [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](https://arxiv.org/abs/2612.06157v1)

- **Source:** arXiv
- **Date:** 2026-12-04
- **Summary:** Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still rele…
- **Hardware relevance:** Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still rele…
- **Keywords:** TPU

### [Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization](https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/)

- **Source:** NVIDIA Technical Blog
- **Date:** 2026-12-05
- **Summary:** In LLM training, Model FLOPs Utilization (MFU) and Hardware FLOPs Utilization (HFU) are key measures of ML training efficiency. But how do we measure them at...
- **Hardware relevance:** In LLM training, Model FLOPs Utilization (MFU) and Hardware FLOPs Utilization (HFU) are key measures of ML training efficiency. But how do we measure them at...
- **Keywords:** GPU

### [Testing a Safety-Critical Matching Component of an LLM-Based Simulated Patient: Blind Test Sets, Overfitted Cut-offs and a Cascade](https://arxiv.org/abs/2612.05991v1)

- **Source:** arXiv
- **Date:** 2026-12-04
- **Summary:** Components that decide what an LLM application may say are ordinary software and need tests, but their correct behaviour is defined by meaning, so no specification lists their inputs. We report a case study of testing one such component: the matcher in Rapport, a spoken simulated psychiatric patient, which decides whi…
- **Hardware relevance:** Components that decide what an LLM application may say are ordinary software and need tests, but their correct behaviour is defined by meaning, so no specification lists their inputs. We report a case study of testing one such component: the matcher in Rapport, a spoken simulated psychiatric patient, which decides whi…
- **Keywords:** TPU, NPU

## 5. What I Should Study Next

- TPU
- LLM
- FPGA / ASIC accelerator architecture
- systolic arrays and dataflow
- quantized inference optimization

## 6. Suggested Reading Order

1. 先讀 Industry News，建立本週產業背景。
2. 接著瀏覽 Open Source Projects，動手理解工具與工作流。
3. 再讀 Top AI Papers，掌握方法、實驗與 benchmark。
4. 最後深入 AI Accelerator & Hardware Trends，串連架構、效能與系統限制。
