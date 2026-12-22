# OCR arXiv Daily Pro — 2026-12-22

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-21 09:10 - 2026-12-22 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e093b974-4d

---

## 📄 论文详情

### 1. BlackHoleMerge: Content-Adaptive Visual Token Compression from Within Document Parsing VLMs

- **ArXiv ID**: [2612.33950v1](https://arxiv.org/abs/2612.33950v1)
- **作者**: Mengyu Wu, Cheng Cui, Ting Sun, Suyin Liang, Yi Liu
- **发布时间**: 2026-12-21
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.33950v1](https://arxiv.org/pdf/2612.33950v1)
- **相关度评分**: 10/10

#### 英文摘要

High-resolution document parsing VLMs typically encode thousands of visual tokens per page, yet the content of a document page is highly non-uniform: text, formulas, and tables carry most of the semantic information, while blank margins and background regions occupy large portions of the page. Existing compression strategies -- fixed downsampling, token pruning, and fixed-ratio merging -- either overlook this density heterogeneity or discard tokens outright, making it hard to reach high compression rates without degrading fine-grained OCR performance. We propose BlackHoleMerge, a training-based, content-adaptive method for visual-token compression in document parsing VLMs. Our approach stems from a simple observation: a pretrained document parsing VLM already embeds an annotation-free density signal within its own internal representations -- the L2 norm of its ViT Key (K) vectors -- which reflects the text and structural density of each page region. BlackHoleMerge translates this intrinsic signal directly into compression decisions inside the visual encoder. It preserves text- and structure-dense regions at fine granularity, while folding blank and redundant regions into these informative tokens so that information is compressed rather than discarded. We then train the model to adapt to the resulting shortened visual sequences. As a result, the model dynamically reallocates its visual budget according to document density, requiring neither external detectors nor predefined compression ratios. We validate BlackHoleMerge on multiple end-to-end OCR backbones: on OmniDocBench v1.6, it achieves almost 70% average visual-token compression while maintaining nearly lossless parsing accuracy relative to the uncompressed models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7ed40cf1-83

---

### 2. Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing

- **ArXiv ID**: [2612.34107v1](https://arxiv.org/abs/2612.34107v1)
- **作者**: Boming Chen, Yuanqi Shao, Zining Wang, Da Zhang, Zhentao Guo...
- **发布时间**: 2026-12-21
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.34107v1](https://arxiv.org/pdf/2612.34107v1)
- **相关度评分**: 10/10

#### 英文摘要

Modern document parsing models perform well on clean images but remain vulnerable to real-world visual degradations, motivating input enhancement to improve robustness across parsers. Yet document-dependent enhancement effects and potentially erroneous tool choices call for adaptive policies that can reassess intermediate results and explore alternative paths. We propose Perceiving Before Cognizing, which defines visual enhancement before parsing as an independently learnable interactive decision-making task, using parsing utility to guide optimization and improve the accessibility of task-relevant visual evidence. We introduce the AgenticDoc framework to support the reuse of this enhancement capability across parsers. To support policy learning for this task, we introduce Action-to-Token On-Policy Distillation (A2T-OPD), which bridges the gap between action-level teacher supervision and token-level generative policy learning. AgenticDoc improves all 13 evaluated parsers on Wild-OmniDocBench by 7.15 on average, including an average gain of 7.44 across nine parsers not used for training feedback. Overall performance on OmniDocBench v1.6 documents is preserved, with an average score change of +0.41. On PureDocBench, average gains across ten parsers reach 2.48 across the three scenarios.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 51eeb189-a8

---

### 3. Turath-Nusantara: A Clean-Room Unicode 16.0 Benchmark and Neuro-Symbolic Toolkit for Kitab Kuning, Pegon, Jawi, and Pesantren Makna Gandul

- **ArXiv ID**: [2612.34617v1](https://arxiv.org/abs/2612.34617v1)
- **作者**: Ridlo Abelian
- **发布时间**: 2026-12-21
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.34617v1](https://arxiv.org/pdf/2612.34617v1)
- **相关度评分**: 10/10

#### 英文摘要

Southeast Asian Islamic textual heritage, spanning unvocalized Classical Arabic (Kitab Kuning Gundul), Javanese/Sundanese/Madurese Aksara Pegon, Malay Aksara Jawi, and Pesantren interlinear grammatical glosses (Makna Gandul / rumuz), remains severely underserved by modern large language models (LLMs). Existing benchmarks fragment this ecosystem into disconnected silos: indigenous script benchmarks evaluate OCR and transliteration without Classical Arabic diacritization (Auto-Tashkeel) or Makna Gandul parsing, while Arabic diacritizers silently corrupt Pegon and Jawi codepoints (collapsing Pegon ga U+06AE vs. DBP Jawi U+0762, Pegon nya U+06D1 vs. Jawi U+06BD, or stripping the official Unicode 16.0 Pegon pepet U+0897). We introduce Turath-Nusantara v0.2, a clean-room Apache-2.0 benchmark of 240 balanced items across 4 tracks paired with a zero-dependency deterministic symbolic toolkit (turath_nusantara.py, 34/34 unit tests, 240/240 oracle self-test PASS) and a Neuro-Symbolic Guarded Auto-Tashkeel pipeline. Evaluating 4-bit open-weight models across NVIDIA L4 (aisingapore/Qwen-SEA-LION-v5-9B, NF4) and Apple M4 (mlx-community/Qwen3-8B-4bit, MLX) on v0.2 (n=240) exposes severe pure-LLM failure modes: zero-shot overall exact accuracy reaches only 23.75% (SEA-LION) and 9.17% (Qwen3), with 5.00% Unicode 16.0 script normalization and base consonant hallucination on 23.3%-31.7% of Auto-Tashkeel items. Integrating our Neuro-Symbolic Guard raises overall exact accuracy to 82.08% (+58.33 pp) and 77.50% (+68.33 pp), enforces 100.00% consonant integrity, and cuts Auto-Tashkeel DER by 21.4% relative overall (0.2215 to 0.1742) and 32.6% relative on Arabic-Pegon/Jawi code-switched lines (0.4222 to 0.2847).

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f429183c-87

---

### 4. Ichnia: From General to Medical Deep Research

- **ArXiv ID**: [2612.34550v1](https://arxiv.org/abs/2612.34550v1)
- **作者**: The Ichnia Project Team
- **发布时间**: 2026-12-21
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.34550v1](https://arxiv.org/pdf/2612.34550v1)
- **相关度评分**: 10/10

#### 英文摘要

Deep research agents search iteratively to answer factual questions or synthesize evidence from multiple sources into reports. In medicine, these agents must assess the strength and applicability of evidence and determine when new findings warrant revising scientific understanding or clinical recommendations. We introduce Ichnia, a family of 35B-A3B agents for general (Ichnia-base) and medical (Ichnia-med) deep research. To preserve key information across context compression, both agents maintain a structured research state that records candidate answers, supporting and conflicting evidence, and open questions. Each state update is checked against tool outputs to maintain consistency and source traceability. Training combines supervised fine-tuning and reinforcement learning on multi-step research tasks, with trajectories selected for factual accuracy, evidence support, and search quality. Ichnia-med additionally draws on medical literature curated for relevance and timeliness and receives specialized training in medical evidence synthesis. Ichnia-base led agents below 40B parameters across six general benchmarks, scoring 88.1% on BrowseComp and 63.5% on the text-only subset of Humanity's Last Exam with tools. Ichnia-med scored 52.4/100 on MedProbeBench for guideline generation and 20.8/100 on GuideEvo-Bench for guideline revision, leading compact agents and outperforming two of three larger open-weight models on each benchmark. Analysis of execution traces showed that Ichnia reformulated queries in response to new clues and adjusted the balance between search and reading across tasks. We will open-source Ichnia-base and release a subset of our training data to support further research on medical evidence synthesis and guideline updates, helping connect emerging medical evidence with clinical practice.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6b5cd12e-dc

---

### 5. SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization

- **ArXiv ID**: [2612.34791v1](https://arxiv.org/abs/2612.34791v1)
- **作者**: Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado, Richard McCreadie
- **发布时间**: 2026-12-21
- **分类**: cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.34791v1](https://arxiv.org/pdf/2612.34791v1)
- **相关度评分**: 10/10

#### 英文摘要

Universal Information Extraction (UIE) systems translate free text into structured knowledge automatically given a set of target information types to look for. They are an important foundational technology for the construction of knowledge bases and are increasingly relevant to agentic AI to extract key facts from long contexts. Developing UIE systems is training-intensive; generative models learn from large UIE datasets to increase the range of information types they can accurately recognise. However, it is now common for UIE models be asked to extract content for ad-hoc tasks for which no training data exists. In this paper, we argue that stacking more training datasets is not the only answer; models can learn how to reason more effectively about unseen tasks, and we introduce a new learning framework, SAMPO (Self-Adaptive Reasoning via Masked Preference Optimization), to do this. SAMPO supervises the reasoning process directly using self-generated reasoning traces; it learns how to adapt the reasoning trajectory and stopping criteria per example, a capability that we show transfers to unseen schemas at inference time. Through extensive experiments over 26 zero-shot UIE benchmarks, we show that SAMPO increases extraction effectiveness by a statistically significant margin over the strongest baseline, while also reducing thinking tokens (cost) by 26% on average, balancing extraction effectiveness with computational efficiency on unseen extraction tasks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a6fddf88-19

---

### 6. VAR: Mining Visual Anchors from Vision Encoders for Entity Retrieval in Knowledge-Based Visual Question Answering

- **ArXiv ID**: [2612.34757v1](https://arxiv.org/abs/2612.34757v1)
- **作者**: Yuantian Zhu, Wenxuan Guo, Yuyang Hong, Zeyu Lei, Jiaqi Gu...
- **发布时间**: 2026-12-21
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.34757v1](https://arxiv.org/pdf/2612.34757v1)
- **相关度评分**: 10/10

#### 英文摘要

In knowledge-based visual question answering (KB-VQA), retrieving the gold document is critical for accurate answers and requires matching the question to entities in the knowledge base. However, standard vision encoders often underemphasize subtle, entity-discriminative cues, entangling them with irrelevant background noise in the final global representation. While recent methods address this via query-side region cropping or knowledge-base-side captioning, they either rely on brittle explicit region selection or incur substantial preprocessing overhead. Moreover, existing verification strategies often rely on binary relevance decisions, discarding the relative strength of visual support among candidates. In this paper, we reveal an overlooked phenomenon: fine-grained, entity-discriminative semantics already persist in high-level token representations, merely underexpressed during global aggregation. We conceptualize these compact, retrieval-critical token subsets as Visual Anchors. Based on this insight, we propose VAR (Visual Anchors for Entity Retrieval), a fine-grained entity retrieval framework. VAR first mines visual anchors and uses them to guide [CLS] updates through the remaining frozen encoder layers, strengthening their contribution to the retrieval representation without pixel-space region extraction or knowledge-base index reconstruction. To further improve gold-document ranking, VAR leverages concise visual-attribute descriptions from top-ranked candidates. Beyond binary verification, VAR uses a VLM calibrator to estimate continuous visual support and trains a lightweight gate to jointly calibrate the relative visual support of a candidate set against their retrieval confidence for Top-1 document correction. Extensive experiments demonstrate that VAR achieves state-of-the-art performance on E-VQA, InfoSeek, and OK-VQA.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2c577bcf-fd

---

### 7. Continual Learning from a Year of News: How Data Exposure Shapes Fact Acquisition and Forgetting in LLMs

- **ArXiv ID**: [2612.34737v1](https://arxiv.org/abs/2612.34737v1)
- **作者**: Hippolyte Pilchen, Franck Signe Talla, Romain Fabre, Maxime Peyrard, Eric Gaussier...
- **发布时间**: 2026-12-21
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.34737v1](https://arxiv.org/pdf/2612.34737v1)
- **相关度评分**: 10/10

#### 英文摘要

While continual pre-training (CPT) is a cost-effective alternative to retraining large language models, how models acquire and retain factual knowledge from naturally occurring data remains poorly understood. We introduce a realistic testbed that sequentially trains models on unseen 2025 Common Crawl News data and evaluates them on 206k generated questions. Our analysis shows that fact acquisition depends mainly on how often a fact is stated and on the diversity of the documents stating it. Frequent statements alone do not guarantee long-term retention; instead, retention depends on the subsequent data distribution. Later mentions of the answer strongly predict retention, especially in related contexts. Interventions on later training data confirm that exposure to the answer entity and its context both drive retention. We confirm that these learning and forgetting dynamics generalize across model families and sizes. We open-source our testbed (pipeline code and QA are available at https://huggingface.co/datasets/kyutai/CLKairosNewsQA) to help the community design better CPT strategies.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4277b24c-c0

---

### 8. SegESR: Segmentation Enhanced Super-Resolution via Structurally Guided Diffusion

- **ArXiv ID**: [2612.34731v1](https://arxiv.org/abs/2612.34731v1)
- **作者**: Andrea Tomasoni, Romeo Lanzino, Marco Raoul Marini, Omar Bayoumi, Luigi Cinque...
- **发布时间**: 2026-12-21
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.34731v1](https://arxiv.org/pdf/2612.34731v1)
- **相关度评分**: 10/10

#### 英文摘要

Diffusion-based Image Super-Resolution (ISR) models achieve remarkable perceptual quality but often suffer from structural hallucinations. Specifically, existing semantic-aware methods rely on high-level tags or text prompts that inherently lack fine-grained geometric information. In this work, we propose Segmentation Enhanced Super-Resolution (SegESR), a framework leveraging the hierarchical layout-preserving features of a foundational segmentation model, alongside text, to construct a robust structural scaffold for the restoration process. To effectively integrate these priors, we introduce the Parallel Attention Fusion Block (PAFB), which disentangles semantic and spatial conditions, injecting them via a parallel stream architecture. Furthermore, we design a perceptual loss optimized directly within the pre-trained segmentation feature space. Extensive experiments demonstrate that SegESR effectively mitigates hallucinations, substantially improving synthetic fidelity (+2.22 dB PSNR, +0.06 SSIM) and providing competitive real-world perceptual quality.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2f175182-c8

---

### 9. OUKD: A Reproducible Framework and Web Corpus for Higher Education

- **ArXiv ID**: [2612.34597v1](https://arxiv.org/abs/2612.34597v1)
- **作者**: Obed D. A. Forkuo
- **发布时间**: 2026-12-21
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.34597v1](https://arxiv.org/pdf/2612.34597v1)
- **相关度评分**: 10/10

#### 英文摘要

Higher-education websites contain institutional information that is difficult to reuse systematically because it is distributed across heterogeneous sources. The Open University Knowledge Dataset (OUKD) provides a seed-driven acquisition and processing framework and an empirical corpus derived from Ghanaian higher-education websites. Browser-assisted crawling, HTML extraction, table preservation and exact-text deduplication produced 149,457 unique documents containing 59,761,243 words from 217,425 eligible HTML inventory rows. Source references, hashes and audit records support traceability. The retained-source yield was 97.64%, indicating operational feasibility rather than comprehensive coverage or validated extraction accuracy. The corpus supports documentary analysis and institutional information retrieval, subject to access and redistribution conditions. Independent reproduction and extraction-quality assessment remain outstanding.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ea85fef6-b7

---

### 10. Does the Video Come from the Brain? Evaluating and Preserving Brain Information in Brain-to-Video Reconstruction

- **ArXiv ID**: [2612.34589v1](https://arxiv.org/abs/2612.34589v1)
- **作者**: Erfan Baghaei Potraghloo, Parsa Razmara, Saeid Shokoufa, Arya Fayyazi, Seyedarmin Azizi...
- **发布时间**: 2026-12-21
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.34589v1](https://arxiv.org/pdf/2612.34589v1)
- **相关度评分**: 10/10

#### 英文摘要

Brain-to-video decoders are judged by one shared evaluation protocol, whose raw scores do not show how much of a reconstruction comes from the brain. Using released outputs and data, we compute chance as implemented (0.75 for two-way accuracy instead of 0.5, first noted in a CineBrain issue), brain-free outputs, a brain gain tested against time shifts and a position-matched floor, both calibrated on footage without brain signal, and identification bits, a lower bound on what an output reveals about the viewed clip. One training clip, chosen as the best constant output on training data and returned for every test clip, matches or beats every published video two-way value we read. A constant class distribution scores above every published CC2017 two-way value and CineBrain $N$-way value (both comparisons exact only for NEURONS). Three CC2017 decoders have brain gains, yet NEURONS and SemVideo carry 26% to 29% as many DINOv2 identification bits as a linear readout of the same subjects' fMRI. On CineBrain, four of the six released CineSync$^\star$ checkpoints, run in two independent pipelines, show no measurable brain gain under the documented pairing. Shared stimulus-locked fMRI signal emerges only after within-run standardisation, omitted in the release. In a controlled test with a frozen image generator, an adapter trained from scratch on brain readouts carries fewer bits than one trained only on stimuli, most clearly when rendering from noise, while a fine-tune on readouts is not consistently lower. As a proof of concept, and not as a better decoder, a decoder whose generator is never trained on brain data scores 0.178 more bits than NEURONS in DINOv2 features, the space used to tune it, also on interleaved confirmation clips. On Friends, linear retrieval with decoder and rule fixed in advance exceeds the position-matched floor for all four subjects.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 87f43f1e-06

---

### 11. PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction

- **ArXiv ID**: [2612.34582v1](https://arxiv.org/abs/2612.34582v1)
- **作者**: Bate Li, Houqiang Zhong, Tianchi Zhu, Zhengxue Cheng, Li Song...
- **发布时间**: 2026-12-21
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.34582v1](https://arxiv.org/pdf/2612.34582v1)
- **相关度评分**: 10/10

#### 英文摘要

Feed-forward Gaussian models reconstruct a 3D scene from a few photographs in one pass, but post-optimizing with sparse inputs leads to overfitting, because the learned prior is used only once at initialization. We present PriorGuard-GS (PGGS), a plug-and-play post-processing module that keeps the pretrained prior in the loop throughout optimization and adapts it to a new scene without retraining. Prior-Guided Geometry Adaptation updates the scene features with a shared geometry-focused low-rank transformation, and re-decodes them with the frozen pretrained decoder, so the prior shapes the geometry throughout optimization and the refined geometry remains an output of the pretrained decoder. Prior-Conditioned Compensation attaches separate rendering Gaussians to the decoded prior primitives, corrects their local geometry, decouples appearance from the prior, and adapts the scene capacity, so scene-specific detail is no longer bound to the pretrained feature layout. PGGS delivers large gains across different feed-forward models, improving PSNR over feed-forward prediction by up to 5.38 dB. On a new split with widely separated inputs, it improves over direct optimization by up to 1.29 dB, for every model and input view count, and exceeds the best of 6 optimization-based sparse-view 3DGS methods by up to 2.84 dB. It also attains the best SSIM and LPIPS on LLFF. In our experiments, PGGS plugs into 6 feed-forward models of different architectures and input types without retraining, including 2 for unposed inputs.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 476974a1-c3

---

### 12. LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans

- **ArXiv ID**: [2612.34577v1](https://arxiv.org/abs/2612.34577v1)
- **作者**: Yuheng Liu, Yuelin Xin, Baihan Yang, Chen Wang, Xin Lin...
- **发布时间**: 2026-12-21
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.34577v1](https://arxiv.org/pdf/2612.34577v1)
- **相关度评分**: 10/10

#### 英文摘要

We present LLScenes, a collection of editable 3D scenes reconstructed from images of real environments. The models reproduce the captured views and provide a starting point for physical simulation. The first release includes 1,000 outdoor scenes from DL3DV and 1,000 indoor scenes from ScanNet++. For each scene, a coding agent estimates the layout from multiple views and writes Python code to construct the geometry, assign materials, and set up lighting. It then renders the scene from the original camera viewpoints and compares the results with the source images to guide further revisions. We review every scene manually before release. Each Blender project preserves the camera trajectory alongside the geometry, materials, and lighting. Users can edit individual objects, add joints and physical properties, and render the resulting changes from the original viewpoints.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: fc8944d7-13

---

### 13. SuperStream: Incremental Superquadric Decomposition from Egocentric Videos

- **ArXiv ID**: [2612.34795v1](https://arxiv.org/abs/2612.34795v1)
- **作者**: Giacomo Cirò, Elisabetta Fedele, Marc Pollefeys, Zuria Bauer, Chiara Plizzari
- **发布时间**: 2026-12-21
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.34795v1](https://arxiv.org/pdf/2612.34795v1)
- **相关度评分**: 10/10

#### 英文摘要

Reconstructing a scene from egocentric video requires building a coherent 3D representation from a stream of partial views. As the camera moves, newly revealed geometry must be integrated while information about regions that leave the field of view is retained. Superquadric primitives offer a compact representation of objects, but existing decomposition methods have been developed on synthetic data and to reconstruct input point clouds in a single forward pass, without accumulating information across frames. We introduce SuperStream, the first method for incremental superquadric reconstruction from real egocentric RGB-D video. SuperStream learns to aggregate partial views into a compact latent superquadric state, recovering object geometry without storing or revisiting past inputs, keeping memory constant over the sequence. Experiments show that SuperStream preserves geometry and, relative to a full-cloud oracle, keeps improving as coverage increases, while baselines plateau or deteriorate. It achieves higher IoU with both ground-truth and estimated cameras and masks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9a43db1b-d1

---

### 14. TopoRadar: Learning Persistent Topological Structure for Multi-View Radar Semantic Segmentation

- **ArXiv ID**: [2612.34784v1](https://arxiv.org/abs/2612.34784v1)
- **作者**: Ali Zia, Muhammad Umer Ramzan, Usman Ali, Abdelwahed Khamis, Abdul Rehman...
- **发布时间**: 2026-12-21
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.34784v1](https://arxiv.org/pdf/2612.34784v1)
- **相关度评分**: 10/10

#### 英文摘要

Radar semantic segmentation requires recovering foreground structure from sparse and fragmented observations. Range--angle, range--Doppler, and angle--Doppler projections provide complementary spatial and motion information, yet their different projection geometries can separate or merge object responses. Pixel-wise supervision does not explicitly constrain the resulting connectivity errors. We formulate multi-view radar semantic segmentation as a topological structural recovery problem, seeking to recover annotation-consistent foreground structure while respecting differences between views. We introduce \textbf{TopoRadar}, which couples persistent feature conditioning with component-level structural supervision. Its \textbf{DuoPerLay} module computes sublevel and superlevel cubical persistence from learned multi-view features, characterising connectivity and holes across filtration thresholds to condition the segmentation representation. A structural consistency loss uses optimal transport to align persistent component summaries between predictions and annotations within each output view, providing component-level supervision for foreground structure. On CARRADA, TopoRadar achieves 64.87\% range--Doppler mIoU, outperforming the published TransRadar and recent HyperRadar results by 0.97 and 1.07 percentage points, respectively; in the range--angle view, it exceeds HyperRadar while remaining below TransRadar and MARSS. Relative to a TransRadar backbone re-trained under our protocol, TopoRadar reduces connected-component error by approximately 30\% and spurious-component counts by approximately 35\% across both views. A single-view adaptation achieves 83.17\% mIoU on RADIal, improving TransRadar by 2.07 percentage points.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 089ac61e-6c

---

### 15. Plug-and-Compress with Frozen-model Inversion via per-eXAmple overfitted Token Embeddings

- **ArXiv ID**: [2612.34782v1](https://arxiv.org/abs/2612.34782v1)
- **作者**: Leonardo Magliolo, Gabriele Spadaro, Giuseppe Valenzise, Enzo Tartaglione
- **发布时间**: 2026-12-21
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.34782v1](https://arxiv.org/pdf/2612.34782v1)
- **相关度评分**: 10/10

#### 英文摘要

Extremely low bitrate image compression increasingly relies on pretrained diffusion decoders, whose generative prior synthesizes fine-grained details the bitstream cannot afford. In diffusion-based codecs such as StableCodec, however, the conditioning is purely descriptive, fixed in advance or inferred from the input, and not fitted to the reconstruction. The prior, rather than the source, resolves the ambiguity, and the decoder generates plausible details inconsistent with the original, trading pixel-level fidelity for realism, an instance of the perception-distortion trade-off. In this work, we propose FIXATE, a plug-and-play module that makes the conditioning of a pretrained diffusion-based codec instance-specific and improves fidelity. At the encoder, a per-image conditioning vector is fitted by gradient descent through the frozen decoder under a rate-distortion objective and entropy-coded with a codec-agnostic entropy model. Since the vector acts on the denoising trajectory alone, the decoder weights and denoising steps are unchanged. At equal total bitrate, FIXATE reduces detail inconsistent with the original: with the same entropy model for all three codecs, it improves the PSNR of StableCodec, RDEIC, and DiffC on every dataset. Realism improves substantially on DiffC, is preserved on RDEIC, and decreases slightly on StableCodec.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 23f17a08-df

---
