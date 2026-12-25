# OCR arXiv Daily Pro — 2026-12-25

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-24 09:10 - 2026-12-25 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: eacc79de-18

---

## 📄 论文详情

### 1. Proxy-Robust Training-free Detection of LLM-Generated Text via Calibrated Neuron-Level Evidence

- **ArXiv ID**: [2612.40944v1](https://arxiv.org/abs/2612.40944v1)
- **作者**: Jinghao An, Yihuai Xu, Yongwei Wang, Yu Zhao, Xin Ding...
- **发布时间**: 2026-12-24
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.40944v1](https://arxiv.org/pdf/2612.40944v1)
- **相关度评分**: 10/10

#### 英文摘要

Reliable detection of LLM-generated text is increasingly important for mitigating misinformation, academic misconduct, and other integrity risks. In black-box settings, training-free detectors typically adopt an accessible LLM as a proxy to score a text with its probability sequence or representations derived from the proxy. However, probability-based evidence can vary sharply with selected proxy LLMs, while existing representation-based methods aggregate entire hidden layers and thereby entangle generation-related evidence with content- and domain-dependent variations. This work introduces Neurons-Detect, a training-free detector that localizes detection evidence from a sparse set of neurons in the gate pre-activation space of a proxy LLM. Without specifically optimizing a detector, we leverage a small labeled calibration set of human-LLM text pairs to identify human-sensitive and LLM-sensitive neurons through pairwise contrast and cross-pair consensus. It then constructs class-conditional activation prototypes and scores a test text by its relative distance to the two prototypes. The same calibration procedure can be applied to different accessible proxy models, allowing the detector to exploit model-specific representations while maintaining a general detection pipeline. Experiments over multiple domains, source LLMs, proxy-model families, input lengths, paraphrasing attacks, and languages demonstrate that Neurons-Detect consistently outperforms representative training-based and training-free detectors by a large margin, establishing a new state-of-the-art benchmark in LLM-generated text detection.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ea52013c-97

---

### 2. eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals

- **ArXiv ID**: [2612.41323v1](https://arxiv.org/abs/2612.41323v1)
- **作者**: Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana, Felice Catania, Lisa Fontana...
- **发布时间**: 2026-12-25
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.41323v1](https://arxiv.org/pdf/2612.41323v1)
- **相关度评分**: 10/10

#### 英文摘要

While clinical notes serve as a backbone for several research fields, access to large-scale real-world clinical text remains limited by privacy, governance, and data-quality challenges. We present eCREAM-medCorpus-v1.1, a large-scale dataset of de-identified emergency department clinical notes collected from five Italia hospitals, composed by 9.3 million free-text clinical notes and 293.6 million words. The resource is released1 under a Creative Common Attribution licence (CC-BY 4.0), and it is intended to support clinical natural language processing, information extraction, language model adaptation and evaluation, and research on cross-institutional generalisation. We describe the data-generation, the de-identification procedures and validation, and the release format.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 81f2a42c-00

---

### 3. At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases

- **ArXiv ID**: [2612.41423v1](https://arxiv.org/abs/2612.41423v1)
- **作者**: Mika Littor, Aakanksha Naik, Eric Horvitz, Tom Hope
- **发布时间**: 2026-12-25
- **分类**: cs.CL, cs.AI, cs.DL
- **PDF**: [https://arxiv.org/pdf/2612.41423v1](https://arxiv.org/pdf/2612.41423v1)
- **相关度评分**: 10/10

#### 英文摘要

Every year, physicians publish thousands of case reports documenting clinical anomalies that extend current understandings of disease, diagnosis, and therapy. These community-curated signals about atypical patients could be used to improve AI systems' ability to detect unusual cases, anticipate severe outcomes, and generate insights. We build EdgeCase-EHR, a knowledge base of case reports reformulated into realistic single-hospitalization electronic health record notes linked to outcomes and authors' insights. Because retrospective reports mix visits and hindsight, we develop Case2EHR, a pipeline with verified corrections to limit temporal leakage and misattribution. We introduce insight generation, a single-case discovery task testing whether LLMs, given only one hospital record and no cues, identify what is unusual and state implications, hypotheses, and research questions. We evaluate 15 LLMs on admission-time outcome prediction and insight generation using post-cutoff reports. GPT-6.3 Astra reaches only 16.7-20.4% precision on sepsis and acute organ failure, and models miss most authors' insights, especially on mechanisms and research questions. Fine-tuning open LLMs improves prediction and beats zero-shot prompting on acute organ failure. We hope our work will help turn reported anomalies into a continually updated library for training and evaluating AI at the edge of medical understanding.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1a852f05-b8

---

### 4. DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos

- **ArXiv ID**: [2612.41409v1](https://arxiv.org/abs/2612.41409v1)
- **作者**: Shengrong Gu, Peiyan Guan, Yequan Bie, Duo Li, Quande Liu...
- **发布时间**: 2026-12-25
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41409v1](https://arxiv.org/pdf/2612.41409v1)
- **相关度评分**: 10/10

#### 英文摘要

Video character replacement swaps people in a source video for reference identities while preserving motion, lighting, bystanders, and lip sync. Existing methods typically operate on short clips of 5-10 s and struggle to scale due to costly bidirectional attention, scarce paired long-video training data, and exposure bias in autoregressive generation. To address these challenges, we present DaCapo, an end-to-end, mask-free, and pose-free framework built around sparse anchoring and streaming synthesis, achieving minute-scale replacement from short-clip training. Within a single DiT adapted by one unified IC-LoRA, reference-guided anchoring establishes target identity anchors on keyframes, while source-guided temporal synthesis propagates the edit across successive video chunks conditioned on the anchor, the unmasked source stream, and its own history. Task-specific 3D RoPE layouts support this decoupled design, allowing target identity editing and background preservation to be coordinated without masks or pose skeletons. To bridge short-clip training and long-horizon inference, we combine reverse-paired real supervision, history corruption, and periodic anchor refresh to improve supervision quality and alleviate exposure bias. Finally, we pair four-step DMD with stage-aligned history conditioning and wavefront scheduling to emit one chunk per concurrent forward round after pipeline fill, reaching real-time 768p generation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7d7e5d53-14

---

### 5. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale

- **ArXiv ID**: [2612.41334v1](https://arxiv.org/abs/2612.41334v1)
- **作者**: Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan...
- **发布时间**: 2026-12-25
- **分类**: cs.AI, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.41334v1](https://arxiv.org/pdf/2612.41334v1)
- **相关度评分**: 10/10

#### 英文摘要

Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU experience may be unsure what to change when their results differ from a GPU baseline. We introduce NumericBridge, an open-source framework for diagnosing and mitigating numerical discrepancies across inference, supervised fine-tuning, and reinforcement learning. Given a single natural-language request, an agent can autonomously adapt both environments, run experiments, identify the cause, implement and verify a fix, and draft an upstream pull request. We also establish an open community where developers extend shared cases with new measurements, tests, and fixes that agents can reuse in later investigations. By December 2026, the NumericBridge community had documented 1,109 cases, 677 issues, and 279 validated repairs. Contributors had also submitted 45 pull and merge requests to 21 upstream projects, with three already merged.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f0adfdd3-6c

---

### 6. Evolving Agent Expertise from Conversational Feedback

- **ArXiv ID**: [2612.41207v1](https://arxiv.org/abs/2612.41207v1)
- **作者**: Changyue Wang, Runzhong Qiao, Qingyao Ai, Mo Yu, Blaze Chen...
- **发布时间**: 2026-12-25
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.41207v1](https://arxiv.org/pdf/2612.41207v1)
- **相关度评分**: 10/10

#### 英文摘要

Deployed Large Language Model (LLM) agents accumulate extensive interaction logs in which user feedback implicitly signals where and how the model should improve. Learning from such feedback is difficult because the signal is both weak and mixed. It is weak because it arrives as free-form text with no success oracle, and because each remark covers only a fragment of what a task requires, so a reusable lesson emerges only after many remarks are aggregated. It is mixed because a single remark may point to a flawed procedure, a missing fact, or a skill applied where it does not belong. Existing methods each maintain a single kind of store and therefore absorb only part of this signal. Memory systems retain facts but never distill them into procedures, while skill-evolution methods distill procedures but discard the facts and never learn when a skill should not be applied. To address this, we present SkillWeave, which learns from feedback logs alone, without a success oracle or parameter updates, by jointly evolving a skill library, an evidence-grounded knowledge base, and the applicability conditions of each skill. Logs are processed in batches. Each batch first extracts missing facts, then groups logs into task topics, and finally creates or revises one skill per topic together with the conditions that govern its use. On user-feedback benchmarks covering legal, academic, and open-domain tasks, SkillWeave outperforms up to eight memory and skill-evolution baselines across three backbone LLMs, and it stays competitive on long-document tasks. Code is available at https://github.com/bebr2/SkillWeave .

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6f5d7fc5-10

---

### 7. FactorLLM1.0 Technical Report

- **ArXiv ID**: [2612.41077v1](https://arxiv.org/abs/2612.41077v1)
- **作者**: Yuehan Jin, Ziyang Xu, Kaiqi Zhong, Xiyuan Zhang, Gaochen Wu...
- **发布时间**: 2026-12-24
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.41077v1](https://arxiv.org/pdf/2612.41077v1)
- **相关度评分**: 10/10

#### 英文摘要

We introduce FactorLLM1.0, an effort to build a high-performing large language model for the specialized task of quantitative factor mining. We construct diverse reasoning-oriented training data from three complementary sources: financial research reports, public factor libraries with operator documentation, and backtest-screened distillation from strong language models. We use supervised fine-tuning (SFT) to adapt Qwen3.8-27B. To evaluate both factor-mining knowledge and the quality of generated factors, we present FactorLLM-Benchmark, built from our data and our Alpha-Kernel backtesting engine. The benchmark measures basic knowledge, answer completeness and explainability, and factor performance under full, incremental, and standalone evaluation. Small-data experiments show that several 200-example variants improve over the base model on important benchmark dimensions, although the strongest API model remains ahead on the reported aggregate metrics. These results motivate broader controlled experiments on data composition and post-training. We release the fine-tuned model weights and FactorLLM-Benchmark.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 92f272b8-22

---

### 8. Plan Where You Can Predict: Continuous Visual Semantics for Video Generation

- **ArXiv ID**: [2612.41068v1](https://arxiv.org/abs/2612.41068v1)
- **作者**: Ye Tian, Chao Tang, Qingyu Shi, Wanggui He, Mushui Liu...
- **发布时间**: 2026-12-24
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41068v1](https://arxiv.org/pdf/2612.41068v1)
- **相关度评分**: 10/10

#### 英文摘要

Text-to-video diffusion models rely on prompts that often leave scene layout and motion underspecified. We propose Prax, a framework where a multimodal large language model (MLLM) autoregressively predicts continuous visual tokens as direct conditioning for a video diffusion transformer. This direct interface avoids both quantization error and secondary MLLM re-encoding. Our key observation is that high-dimensional vision features provide strong oracle guidance, yet lose much of that benefit when predicted from text. We therefore learn a compact channel bottleneck to trade minimal oracle fidelity for much stronger predictability. Within this space, teacher forcing trains on reference histories, whereas inference relies on sampled predictions. Perturbing training histories narrows this gap, but fixed reference targets may conflict with valid choices in the altered history. We therefore introduce History-Adaptive Supervision (HAS), which shifts the next-group target by the preceding group's feature residual, preserving the local reference increment. We further introduce Temporal Semantic Alignment (TSA) to couple sampling noise across groups and inject temporal positions into cross-attention, and post-train the predictor with rewards on synthesized videos. With a 5B synthesizer, Prax reaches 82.83 Semantic Score and 27.93 Overall Consistency on VBench. It also extends naturally to instruction-guided video editing, achieving 3.26 on OpenVE-Bench and remaining competitive with several larger unified models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8c9ae1e6-da

---

### 9. Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations to World-State Abstractions

- **ArXiv ID**: [2612.41457v1](https://arxiv.org/abs/2612.41457v1)
- **作者**: Shengqiong Wu, Michael Ying Yang, Long Chen, Angela Dai, Ranjay Krishna...
- **发布时间**: 2026-12-25
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41457v1](https://arxiv.org/pdf/2612.41457v1)
- **相关度评分**: 10/10

#### 英文摘要

Scene graphs were introduced to describe the objects in an image and the relations between them. Researchers have since extended them to environments observed from many viewpoints, to scenes that change over time, and to states over which embodied agents plan and act. Multimodal foundation models are trained to answer questions about objects, their attributes, and their relations without explicit scene graphs, so it is not evident when an explicit scene graph is worth building. This survey examines that question for scene graphs extracted at test time to reason or act, and for those used in training. We study scene graphs of images, text, videos, 3D scenes, and 4D sequences, how they represent space and time, and how they support downstream tasks. For each task, we ask whether a scene graph keeps all the information that the task needs, which we call state sufficiency, and how far published experiments show it. For construction, foundation models supply the vocabulary and the commonsense knowledge, whereas associating entities across observations and updating their states remain open. For use, controlled comparisons show that scene graphs contribute to retrieval, question answering, generation, and simulated navigation, and in the few studies that test it, a model that reads the scene graph alone scores lower than one that reads the raw input. The object states that manipulation needs come mostly from annotation or simulators, and no system yet learns to predict how a scene graph that it estimates itself changes under its own actions. For evaluation, existing metrics measure agreement with sparse annotation, and no standard protocol tests consistency across views or the correctness of updates. We conclude that explicit scene graphs remain worth maintaining for content that has to be checked independently of a foundation model, queried over time, edited, or reused across tasks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c9128a23-cc

---

### 10. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

- **ArXiv ID**: [2612.41456v1](https://arxiv.org/abs/2612.41456v1)
- **作者**: Yiran Guan, Cheng Wang, Yuhan Liu, Pei Fu, Zhenbo Luo...
- **发布时间**: 2026-12-25
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41456v1](https://arxiv.org/pdf/2612.41456v1)
- **相关度评分**: 10/10

#### 英文摘要

Answering spatial questions about a video stream requires understanding its geometry, and recovering depth and camera pose makes this understanding explicit. Yet 3D reconstruction models only recover geometry without reasoning, whereas multimodal large language models (MLLMs) output no or only partial geometry, or rely on a separate 3D module. We present Uspace, a native MLLM that unifies streaming spatial reasoning and 3D reconstruction. In a single causal pass over the incoming video, prediction heads decode per-frame dense depth and camera pose directly from the MLLM's hidden states, while the model draws on the same states to answer questions and decide when to respond as frames arrive. Uspace thus requires no external geometry module, as the MLLM itself serves as the online 3D reconstructor. Since online geometry relies on correspondence across frames while standard ViTs process frames independently, we introduce StreamLink, which adds early temporal modeling to the vision encoder and links each frame to past frames before its tokens enter the LLM. We train Uspace on a mixture of geometric and spatial instruction data, and find that geometric supervision in turn improves spatial reasoning. Uspace-4B matches the streaming reconstruction model CUT3R in Co3Dv2 pose and surpasses it in KITTI video depth, while the same weights reach 74.2 on VSI-Bench, the best among the compared spatial MLLMs. It further attains an answer-timing accuracy of 96.1% on Stream3D-Bench and processes each streamed frame in about 33 ms on a single GPU. These results suggest that 3D reconstruction and spatial reasoning, long handled by separate models, can be served by one simple MLLM.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 287bd930-bd

---

### 11. WorldShop: Training-Free Scene Editing for Interactive World Models

- **ArXiv ID**: [2612.41455v1](https://arxiv.org/abs/2612.41455v1)
- **作者**: Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag
- **发布时间**: 2026-12-25
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.41455v1](https://arxiv.org/pdf/2612.41455v1)
- **相关度评分**: 10/10

#### 英文摘要

Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world editing, enabling persistent modifications to previously generated content during ongoing exploration. Our key insight is to treat the model's context memory as the editing interface. WorldShop projects overlapping memory observations into a unified panorama, applies the requested edit, and synchronizes the changes across the stored latent history. The updated memory then guides subsequent generations through the model's existing autoregressive retrieval mechanism, allowing edits to persist across camera motion and revisits. Without requiring additional training or architectural modifications, WorldShop supports object replacement, insertion, removal, and restyling guided by text or reference images. Experiments demonstrate substantial improvements over existing baselines, achieving 97.0% local and 99.0% global edit success, compared with 80.0% and 38.0% for the strongest baseline, respectively.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7c84bce1-d6

---

### 12. WAM Beats VLA on Most Tasks in a Controlled Comparison

- **ArXiv ID**: [2612.41454v1](https://arxiv.org/abs/2612.41454v1)
- **作者**: Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo...
- **发布时间**: 2026-12-25
- **分类**: cs.RO, cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41454v1](https://arxiv.org/pdf/2612.41454v1)
- **相关度评分**: 10/10

#### 英文摘要

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predicts future frames only during training, so both policies generate actions directly from the current observation at inference. W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. Under perturbations, it wins 29 of 40 tasks on LIBERO-Plus and 32 of 40 on LIBERO-Pro, and its lead in overall success grows from 1.05 percentage points on LIBERO to 6.43 and 9.08, respectively. Across four real-world tasks, W-WAM completes 78% of standard trials versus 72% for Q-VLA, and 40% versus 26.67% with distractors. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six. Letting W-WAM's action expert also attend to future video tokens during both training and inference adds a further 0.50-4.67 points over standard W-WAM. Code repository: https://github.com/iPPLab/WAM-vs-VLA

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d1c022a0-f8

---

### 13. StreamFork: Ultra-Fast Parallel Streaming Video Reasoning

- **ArXiv ID**: [2612.41453v1](https://arxiv.org/abs/2612.41453v1)
- **作者**: You Qin, Bobo Li, Roger Zimmermann, Hao Fei
- **发布时间**: 2026-12-25
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41453v1](https://arxiv.org/pdf/2612.41453v1)
- **相关度评分**: 10/10

#### 英文摘要

Streaming video assistants decide at every update whether to stay silent, record or reply, but replies are rare, so their cost is dominated by waiting. Common proactive designs call the answer generator for each waiting decision, and separate monitors for concurrent requests re-encode the same frames. We present StreamFork, a dual-system framework for parallel streaming video reasoning. A lightweight monitor scores each decision without decoding and calls a frozen responder only when needed. Each update is encoded once into a bounded cache shared by all requests, and AV-Fork Attention gives each request a private branch that matches a separate pass in exact arithmetic. A cumulative-sum rule and episode tuning time the first alert. With a visual 4B monitor, StreamFork improved all four proactive benchmarks with 41.4% to 99.4% fewer calls to OneStreamer-4B and raised OmniMMI-PA first-alert accuracy from 50.5% to 64.0%. It cut service time per update by 3.53$\times$ on ProactiveVideoQA, and shared encoding made monitoring 8.36$\times$ faster with 16 concurrent requests.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d4dcc847-46

---

### 14. RGBX-SR: RGB-Guided Intrinsic Super-Resolution

- **ArXiv ID**: [2612.41449v1](https://arxiv.org/abs/2612.41449v1)
- **作者**: George Z. Wei, Michael Fischer, Krishna Kumar Singh, Jae Shin Yoon
- **发布时间**: 2026-12-25
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.41449v1](https://arxiv.org/pdf/2612.41449v1)
- **相关度评分**: 10/10

#### 英文摘要

Intrinsic properties such as depth, surface normals, albedo, and irradiance support a range of vision and graphics tasks, yet existing prediction models often produce low-resolution outputs. We address the problem of upsampling and restoring low-resolution intrinsic maps using high-resolution RGB images as guidance. A key challenge is that boundaries in RGB images do not necessarily correspond to those in intrinsic maps, as different intrinsic properties exhibit distinct geometric, material, and illumination discontinuities. This makes it difficult to selectively transfer high-frequency details from RGB images. To address this challenge, we propose RGBX-SR, a unified intrinsic super-resolution framework trained across multiple modalities to leverage shared scene information while accounting for their distinct relationships with RGB guidance. We further introduce multi-task boundary supervision to distinguish intrinsic-specific discontinuities and support structural reconstruction. Building on a pretrained flow-based image prior, we adopt two-stage training to first adapt the model to intrinsic reconstruction through conditional flow matching, then specialize it for deterministic, single-step refinement from low-resolution predictions, eliminating iterative sampling at inference. Experiments on high-resolution benchmarks demonstrate the effectiveness of our approach in recovering fine structures and refining intrinsic predictions. The project page is available at https://gzhihongwei.github.io/rgbx-sr/.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d330f311-1a

---

### 15. Strongly Language-Centric Causal World Models

- **ArXiv ID**: [2612.41447v1](https://arxiv.org/abs/2612.41447v1)
- **作者**: Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng...
- **发布时间**: 2026-12-25
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.41447v1](https://arxiv.org/pdf/2612.41447v1)
- **相关度评分**: 10/10

#### 英文摘要

World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language integration, how closely the language model and video generator work together. Arguing that language is a more effective way than pixels for a world model to handle cause and effect, we push language centricity along both dimensions: every few frames, a language model generates the next dense state, a fine-grained description that tries to capture as much as possible, and a flow-matching video generator acts only as a renderer for whatever the text leaves out. The two share attention over the interleaved history and are trained jointly, narrowing the information gap between text and video. We evaluate on the two central challenges of world models, rollout stability (drifting) and memory, and find that this strongly language-centric design greatly improves both.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1f64f072-49

---
