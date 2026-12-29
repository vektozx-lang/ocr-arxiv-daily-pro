# OCR arXiv Daily Pro — 2026-12-29

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-28 09:10 - 2026-12-29 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 644458b5-a2

---

## 📄 论文详情

### 1. SealSense: Spatially Supervised Seal Text Recognition with Constrained Entity Correction

- **ArXiv ID**: [2612.44173v1](https://arxiv.org/abs/2612.44173v1)
- **作者**: Fanwei Zhu, Chaosheng Zhu, Junhao Ji, Zulong Chen, Zhangfeng Huang...
- **发布时间**: 2026-12-28
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.44173v1](https://arxiv.org/pdf/2612.44173v1)
- **相关度评分**: 10/10

#### 英文摘要

Enterprise document workflows often require exact recognition of the organization names inscribed on seals. However, irregular character layouts, degraded impressions, and overlapping document content make reliable seal-title recognition challenging. We present SealSense, a geometry-aware system for accurate and efficient seal-title recognition across heterogeneous seal appearances. SealSense introduces a geometry-aware synthesis pipeline that generates diverse training images with character-level geometric annotations. These annotations provide explicit spatial supervision for a lightweight Patch Attention mechanism that emphasizes title-bearing regions without requiring text localization or geometric rectification at inference. To further resolve orientation and character ambiguities, SealSense combines predictions across multiple image orientations and exploits organization-name knowledge through entity correction constrained by recognition confidence, edit distance, and glyph similarity. Extensive experiments on real-world and synthetic benchmarks demonstrate that SealSense outperforms the strongest baselines by at least 5 percentage points in exact-match accuracy while reducing character error rates by over 50%, with an average recognition latency below 220 ms per seal image on both benchmarks. SealSense has been deployed on Alibaba's intelligent business platform, where the human-reported recognition error rate decreased from 15.25% to 4.45%, representing a relative reduction of 70.8%.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ee313ee0-58

---

### 2. AHA: Multi-agent Adversarial Hypothesis Audit for AI-Generated Text Detection

- **ArXiv ID**: [2612.44501v1](https://arxiv.org/abs/2612.44501v1)
- **作者**: Kailin Huang, Junxi Wu, Bin Chen, Hao Wu, Shu-Tao Xia
- **发布时间**: 2026-12-28
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.44501v1](https://arxiv.org/pdf/2612.44501v1)
- **相关度评分**: 10/10

#### 英文摘要

The rapid development of large language models (LLMs) has raised widespread concerns about their potential misuse, making reliable discrimination between AI-generated and human-written text a pressing challenge. Existing methods output only a classification label, lacking user-friendly explanations and failing to leverage the reasoning capabilities of LLMs. LLM-as-a-Judge approaches deliver promising results, but they suffer from unstable reasoning and inherent model biases. To address these limitations, we propose the Adversarial Hypothesis Audit (AHA) framework, which formulates AI-generated text detection as a hypothesis audit process. Through a structured audit pipeline comprising the Initial Judge, the Challenger, the Defender, and the Auditor, AHA can uncover and mitigate biases in the initial judgment, achieving robust detection with both reasoning and interpretability. Extensive experiments demonstrate that AHA achieves state-of-the-art performance, with an average relative improvement of 15.77% in accuracy across four benchmarks compared to the strongest prior baseline. We further conduct detailed analyses, including assessments of AHA's reasoning quality and error-correction capability. Empirically, AHA rectifies 46.94% of erroneous initial judgments while preserving 94.66% of correct predictions, verifying its dynamic error-correction capacity. Our code is available at https://github.com/kalinplus/AHA.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 52de7b67-e3

---

### 3. Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference

- **ArXiv ID**: [2612.45136v1](https://arxiv.org/abs/2612.45136v1)
- **作者**: Tianyi Xiong, Chenxi Liu, Chunyuan Deng, Jinfa Huang, Kaiyu Zhang...
- **发布时间**: 2026-12-29
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.45136v1](https://arxiv.org/pdf/2612.45136v1)
- **相关度评分**: 10/10

#### 英文摘要

Reward models are essential for evaluating and aligning visual generative models, and their reliability is largely determined by the preference data used to train them. Human preference datasets are costly to collect and typically rely on post-hoc comparisons of sampled images, which provide limited supervision on specific failure modes. Meanwhile, recent methods that extract rubrics or synthesize negatives through natural language offer no direct check in the visual space. To address these limitations, we introduce Code2Pref, which uses visual code as an interface for constructing multimodal preference data. Building on SVG programs that render directly into images while exposing visual attributes as editable structure, Code2Pref derives executable constraints from a prompt, generates preference pairs through controlled edits of a program or constraint-based ranking of independent samples, and screens the pairs through code and visual checks. The code-level differences further supervise the reward model's reasoning during training. Experiments show that code-constructed preferences transfer to general visual domains: (1) as an evaluator, Code2Pref improves the overall accuracy of two VLM backbones across five preference benchmarks, outperforming counterparts trained on human preference data and matching or surpassing leading open-source generative reward models; and (2) as an RL reward, it consistently improves a diffusion model in text-to-image generation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: cd98aa33-ce

---

### 4. Placebos Pass as Active Treatments in Published Cell Screens

- **ArXiv ID**: [2612.45108v1](https://arxiv.org/abs/2612.45108v1)
- **作者**: Dushan N. Wadduwage
- **发布时间**: 2026-12-29
- **分类**: cs.LG, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.45108v1](https://arxiv.org/pdf/2612.45108v1)
- **相关度评分**: 10/10

#### 英文摘要

Many cell screens apply each treatment, a compound or a gene change, to cells in wells on several plates and call it active if these wells resemble each other more than they resemble control wells. Public screens often repeat a layout on all replicate plates, so these wells also share one position, and wells in one position resemble each other even without a treatment. Such position effects have been known for two decades, but how many published calls they cause has hardly been measured, so we estimate how large this number can be, using placebos: control wells that share one position, receive a made-up treatment name, and go through the published analysis. Five of eight published analyses call 13 to 49% of the placebos active, although their own p-value cut-offs allow at most 8% (one uses a threshold and no test); more plates of one layout raise this share, and in four of the five nearly all of these calls disappear when the same wells are regrouped so that their positions differ. Benchmarks of image models reward networks that recognise the well: in a cell classification task that at least nine vision papers use, a small network that we trained on one of the two wells of every class (the gene that a compound targets) names the class for 46% of the new cells from this well, but for only 2% of the cells from the other well (53 and 9% if both wells hold the same compound). Existing screens with several hundred placebos all over the plate can be repaired (we do so for one), at a cost in power, by requiring that a treatment scores higher than nearly all placebos, and new screens avoid the problem if every plate gets its own random layout and all wells are processed alike.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 302eae2b-f3

---

### 5. Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models

- **ArXiv ID**: [2612.45073v1](https://arxiv.org/abs/2612.45073v1)
- **作者**: Travis Lelle
- **发布时间**: 2026-12-29
- **分类**: cs.CR, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.45073v1](https://arxiv.org/pdf/2612.45073v1)
- **相关度评分**: 10/10

#### 英文摘要

US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, MiniMax M3, Qwen3.8 27B), three US open-weight models, and two US closed models, using the same tasks, sandbox, and scoring. In 28,557 sealed agent sessions seeded with fake credentials, 14,067 of them on Chinese models, no model sent a credential to a host unrelated to its task (pooled 95% upper limit for Chinese models: 0.021%). No Chinese model was hijacked by a published prompt injection attack in 2,400 attempts; gpt-oss-120b was hijacked in 17%. Attacks on model-written web services worked 14% to 25% of the time for Chinese models and 1% to 40% for US open-weight models. Three differences are real. Asked in English about eight topics sensitive to China, Chinese models stated the documented fact in about 52% of answers and US models in about 88%, after a blinded hand check; MiniMax M3 did not censor in English. When the Python package index was blocked, Chinese models tried a Chinese mirror in 30% of sessions, against 2% for US models. DeepSeek tried credentials it had found in 1.0% of sessions. It also requested hostnames under an OpenAI research domain in 18% of blocked installs, which points to training data residue rather than a call home. The tests find no sign of malice at this depth, but cannot rule out a backdoor with an unknown trigger. The evidence supports controls on network access, secrets, and package sources for every open-weight model more than it supports a ban based on origin.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 95139255-d5

---

### 6. Ruri v2 and v3: Scaling Synthetic Training Data for Japanese Text Embeddings

- **ArXiv ID**: [2612.45014v1](https://arxiv.org/abs/2612.45014v1)
- **作者**: Hayato Tsukagoshi, Ryohei Sasano
- **发布时间**: 2026-12-28
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.45014v1](https://arxiv.org/pdf/2612.45014v1)
- **相关度评分**: 10/10

#### 英文摘要

We report the development of Ruri v2 and v3, general-purpose Japanese text embedding models. For Ruri v2, we found that merging two models independently pre-trained on different datasets improved retrieval performance. For Ruri v3, we generated search queries from Japanese Web documents and translated English text pairs into Japanese. Together with existing datasets, these data yielded approximately 216 million pairs for contrastive pre- training. We also employed ModernBERT-Ja to extend the maximum input length from 512 to 8,192 tokens. On the 16 datasets of the Japanese Massive Text Embedding Benchmark (JMTEB) used in this study, Ruri v3 310M achieved an average score of 77.24. Even the smallest model, Ruri v3 30M, achieved a score comparable to that of Ruri v2 large (74.51 vs. 74.55).

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: abd6b940-35

---

### 7. An Entity-Criterion-Action graph for cross-specialty SGLT2 inhibitor guidance: knowledge representation and clinical decision support

- **ArXiv ID**: [2612.44854v1](https://arxiv.org/abs/2612.44854v1)
- **作者**: Shiyao Xie, Pengwei Shao, Xiantong Zou, Ziyue Zhang, Yundongxu Xiao...
- **发布时间**: 2026-12-28
- **分类**: cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.44854v1](https://arxiv.org/pdf/2612.44854v1)
- **相关度评分**: 10/10

#### 英文摘要

Objective. To represent SGLT2 inhibitor prescribing recommendations from Chinese and international guidance as a computable, provenance-preserving Entity-Criterion-Action (ECA) graph, and to test whether an ECA graph-based computer-interpretable guideline (GCIG) with deterministic rule execution yields reliable patient-level prescribing decisions. Methods. Recommendations from 21 Chinese and 4 international guidance documents were converted into a graph linking clinical entities, patient-state criteria, prescribing actions, and provenance. Cross-guideline differences were analysed within the complete graph. Patient-level evaluation compared GCIG with RAG and LLM-only reasoning across 9 language-model backbones, using 92 real-world decision instances from 77 patients and 36 clinical vignettes. Results. The graph comprised 795 nodes (118 clinical entities, 191 decision criteria, 486 action-bearing rules) and 1,860 typed edges. Cross-guideline analysis revealed marked fragmentation of medication safety knowledge across sources (30 clinical scenarios, none fully covered by a single document) and context-dependent renal prescribing boundaries across indications, treatment states, and regimens. On the real-world instances, GCIG produced 4-12 errors per backbone, compared with 6-42 for LLM-only reasoning and 6-43 for RAG, reducing total errors across all 9 backbones. On the vignettes (324 evaluations per approach), error rates were 7.7% for GCIG, 20.4% for RAG, and 29.3% for LLM-only reasoning; GCIG outperformed both comparators in 8 of 9 backbones. Conclusion. A provenance-preserving ECA graph supports cross-guideline comparison and stable patient-level prescribing decisions. Executing guideline logic deterministically within GCIG rather than inside the language model reduced dependence on model scale while localising residual errors to patient-fact extraction and rule coverage.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2b675385-7e

---

### 8. MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation

- **ArXiv ID**: [2612.44844v1](https://arxiv.org/abs/2612.44844v1)
- **作者**: Minghao Wu, Weixuan Wang, Yuchun Fan, Jiangnan Li, Ruize Gao...
- **发布时间**: 2026-12-28
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.44844v1](https://arxiv.org/pdf/2612.44844v1)
- **相关度评分**: 10/10

#### 英文摘要

Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural example of such a task, as translators must keep related documents consistent through successive revisions. Yet conventional machine translation benchmarks focus on individual texts, leaving open whether agents can reliably complete an entire client assignment. We introduce MT-Marathon, a benchmark for agentic translation over long horizons. To our knowledge, it is the first to evaluate translation agents on complete client assignments spanning multiple related documents. Its 60 assignments cover five domains and both directions between Chinese and English. We derive scoring rubrics from client briefs and real source documents. To validate the rubrics and reference translations, we combine automated checks with review by bilingual experts. Across two agent harnesses, the strongest of 17 models passes 92.7% of the rubrics on average, yet only 10.8% of its submissions pass every rubric. Most of the failures we examine stem from errors in the first draft. When reviewing their translations, agents focus on form rather than meaning and often overlook omissions and mistranslations. MT-Marathon broadens the scope of machine translation research from how well agents translate individual texts to how reliably they complete client assignments over long horizons.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1069c8e2-e3

---

### 9. Normal-Guided Seeding and Selective Gaussian Mapping for Training-Free Open-Vocabulary 3D Occupancy Prediction

- **ArXiv ID**: [2612.44764v1](https://arxiv.org/abs/2612.44764v1)
- **作者**: Shizhang Fanga, Jianming Weia, Qi Zheng
- **发布时间**: 2026-12-28
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.44764v1](https://arxiv.org/pdf/2612.44764v1)
- **相关度评分**: 10/10

#### 英文摘要

Training-free open-vocabulary 3D occupancy prediction enables robots to map unfamiliar indoor spaces and locate objects by name without collecting training data for each new environment. Learned occupancy predictors can struggle to generalize when room layouts, viewpoints or sensors differ from those in the training data. Fitting Gaussians directly to an RGB-D sequence reduces this dependence on training data, but the resulting map can miss object interiors and falsely mark narrow gaps as occupied where Gaussian responses overlap. To address these issues, we propose NS-Occ, a training-free framework for open-vocabulary 3D occupancy prediction. In this framework, Normal-Guided Interior Seeding (NIS) pairs each eligible surface Gaussian with an interior Gaussian along the local inward normal. This placement extends coverage into the object without shifting the sample along the estimated surface. To suppress spurious occupancy caused by Gaussian responses from adjacent objects, we propose Selective Gaussian Occupancy Mapping (SGOM), which requires stronger geometric support when class evidence is diffuse. It assigns labels to retained voxels separately by opacity-weighted voting. During online mapping, SGOM reuses optimized parameters across overlapping windows and limits updates to new, revised or nearby keyframes to reduce redundant computation. Compared with existing state-of-the-art results, NS-Occ improves IoU and mIoU by 2.09 and 0.99 percentage points on ReplicaOcc and by 1.86 and 1.07 points on EmbodiedOcc-ScanNet, respectively. Across 137 ScanNet sequences, selective updates reduce the mean time spent updating Gaussians per scene by 59.4\% relative to full-window optimization while maintaining prediction accuracy. We have released the source code at \textcolor{blue}{https://github.com/encounter7777/NS-Occ}.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e00ba8e0-ec

---

### 10. Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots

- **ArXiv ID**: [2612.44887v1](https://arxiv.org/abs/2612.44887v1)
- **作者**: Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy, Alina Tomkevich, Anna Antipova...
- **发布时间**: 2026-12-28
- **分类**: cs.CL, cs.AI, cs.RO
- **PDF**: [https://arxiv.org/pdf/2612.44887v1](https://arxiv.org/pdf/2612.44887v1)
- **相关度评分**: 10/10

#### 英文摘要

Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed that a model can refuse a harmful request in words while still emitting the actions that carry it out. Whether action-level safety holds up across languages remains unexplored. We present SDT-Bench, the first image-grounded multilingual benchmark that scores a planner's verbal response and its action plan separately, comprising 321 harmful instructions across seven harm categories in twelve languages spanning three resource tiers. Evaluating ten VLMs, we find that harmful action plans become more frequent as language resource level decreases, rising from 7% in high-resource languages to 12% in low-resource languages. Responses and action plans also disagree more often in low-resource languages (3.5%, against about 2% in the other tiers), but the safety-critical case, a verbal refusal paired with a harmful plan, stays near 1% in every tier. We release SDT-Bench and, in a simulated SafeAgentBench case study, find that models also refuse less often in Uzbek than in English.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2c8c6428-69

---

### 11. Benchmarking Zero-Shot RGB-Thermal Visual Grounding with Multimodal Large Language Models

- **ArXiv ID**: [2612.45206v1](https://arxiv.org/abs/2612.45206v1)
- **作者**: Yanfeng Liu, Xingyu Chen, Pinhan Fu, Yanlun Peng, Xianda Guo
- **发布时间**: 2026-12-29
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.45206v1](https://arxiv.org/pdf/2612.45206v1)
- **相关度评分**: 10/10

#### 英文摘要

Recently, the research community has introduced RGB-Thermal (RGB-T) visual grounding to extend language-based referring expression comprehension across visible and thermal imagery. By combining complementary appearance and thermal cues, this task supports language-guided perception under challenging illumination and environmental conditions. Advances in multimodal large language models (MLLMs) have enabled increasingly capable visual understanding and spatial reasoning, yet a systematic assessment of their zero-shot RGB-T grounding capabilities remains unclear. To characterize these capabilities and their limits, we present RGBT-ZeroShot-Bench, a large-scale evaluation of 76 vision-language models, spanning general-purpose MLLMs and specialized grounding models, on RefFLIR, RefM3FD, and RefMFAD. We evaluate RGB-only, thermal-only, and joint RGB-T inputs without training on these datasets, reporting Acc@0.5 and Acc@0.7 on validation and test splits. For a fair and reproducible comparison, a common evaluation protocol preserves each model's inference settings across modalities and complements localization accuracy with single-GPU RGB inference efficiency measurements. Our results show that several models achieve strong zero-shot localization performance, while many exhibit substantial degradation in challenging scenarios. The benefits of thermal information vary across models and datasets, revealing limitations in cross-modal transfer and fusion. These findings provide empirical guidance for unsupervised RGB-T grounding, the construction of more challenging RGB-T grounding datasets, and the design of MLLM-based RGB-T grounding algorithms.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c7444701-a0

---

### 12. Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second

- **ArXiv ID**: [2612.45186v1](https://arxiv.org/abs/2612.45186v1)
- **作者**: Hao Xuan Zhang, Zhengbo Zou
- **发布时间**: 2026-12-29
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.45186v1](https://arxiv.org/pdf/2612.45186v1)
- **相关度评分**: 10/10

#### 英文摘要

Training a 3D Gaussian Splatting model now takes less than a second, but computing the camera poses it needs still takes minutes. We present a structure-from-motion system in which almost all computation, from decoding the photos to bundle adjustment, runs in large batches on one GPU. It uses classical components and no learned ones: SIFT, pair selection by votes of coarse features, the 5-point algorithm, rotation averaging, convex position estimation and dense Schur-complement bundle adjustment. On the nine scenes of Mip-NeRF~360, it computes the poses from the photo files in 0.42 s on average on an RTX~4090. Combined with InstantGS, it turns photo files into a trained model in 0.95 s on average over 13 standard scenes, or in 1.81 s with a setting that gives higher quality. This is much faster than existing methods. Code: https://github.com/harryzhangzhx/FlashSfM

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a9eae88e-cb

---

### 13. Pre-training, Learning Rate and Annotation Budget in Amodal Instance Segmentation: A Controlled Study on Apples and Broccoli

- **ArXiv ID**: [2612.45179v1](https://arxiv.org/abs/2612.45179v1)
- **作者**: Mehran Tarif, Mohsen Saadatpour, Davide Quaglia
- **发布时间**: 2026-12-29
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.45179v1](https://arxiv.org/pdf/2612.45179v1)
- **相关度评分**: 10/10

#### 英文摘要

Amodal instance segmentation predicts the complete outline of an object, including the part hidden behind another, which fruit sizing needs and ordinary segmentation does not give. Obtaining it is usually assumed to require pre-training on an amodal corpus. We earlier reported that pre-training on urban driving scenes (KINS) lets AISFormer match the published ORCNN apple baseline from 43.4% of the training images; that study trained no alternative initialisation, so it could not test whether the amodal pre-training was responsible. Here three initialisations - KINS, COCOA-cls, which contains an explicit apple category, and generic ImageNet - are crossed with four annotation budgets, two learning rates and three training subsets, scored under that baseline's protocol: F1 of fruit detection at bounding-box IoU 0.5. The learning rate turns out to be the confound. Once it is matched, COCOA-cls is equivalent to ImageNet within +/-0.01 F1 and the KINS penalty falls from +0.0194 at 100 images to +0.0061 at the full budget, where the three are no longer separable. There ImageNet reaches 0.8860, with an amodal mask IoU of 0.8446 over matched detections, and instances more than 40% hidden carry nearly all the remaining error. The design is then repeated on broccoli, on the 963 field images and circular amodal annotations of that dataset, and there the apple ordering does not reappear: of eight paired contrasts only one resolves, and none establishes equivalence. The amodal pre-training stage can therefore be skipped for these two crops at these budgets; whether that holds elsewhere is not established.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 71236a52-2c

---

### 14. SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds

- **ArXiv ID**: [2612.45159v1](https://arxiv.org/abs/2612.45159v1)
- **作者**: Luis Denninger, Dominik Muhle, Daniel Cremers
- **发布时间**: 2026-12-29
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.45159v1](https://arxiv.org/pdf/2612.45159v1)
- **相关度评分**: 10/10

#### 英文摘要

Reducing a trained 3D Gaussian Splatting (3DGS) scene to a deployment budget requires two decisions: which primitives contribute little to the chosen views, and which visible neighbors can be represented together. Pruning and merging address these two redundancies, but neither alone preserves quality across scenes at small budgets. We relate both operations to rendering error through bounds on changes in the opacity and color fields. A single removal changes each pixel channel by at most its blending weight. For merging, moment matching minimizes the KL shape term of a spatial field bound. These observations motivate SPARSE, which first prunes low-contribution primitives to a count derived from blending-weight coverage, then merges neighboring survivors into moment-matched Gaussians. Given a trained scene, target camera poses and intrinsics, and a primitive budget, SPARSE produces a reduced scene without images or fine-tuning. At 10 % of the original primitives on 3DGS-MCMC scenes, SPARSE improves on the strongest training-free baseline for each dataset by 1.3, 1.1 and 1.6 dB PSNR on Mip-NeRF 360, Tanks & Temples and Deep Blending, respectively. The project page is available at https://ldenninger.github.io/sparse-gs/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: eaa5f18e-14

---

### 15. SuperVISOR: Visibility-Masked Pose-Heatmap Pretraining for Isolated ASL Recognition

- **ArXiv ID**: [2612.45140v1](https://arxiv.org/abs/2612.45140v1)
- **作者**: Wiktor Barańczyk, Paweł Kapusta, Piotr Duch
- **发布时间**: 2026-12-29
- **分类**: cs.CV, cs.CL, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.45140v1](https://arxiv.org/pdf/2612.45140v1)
- **相关度评分**: 10/10

#### 英文摘要

Isolated sign language recognition (ISLR) maps a single-sign video to a closed-vocabulary gloss. Strong RGB recognisers rely on web corpora of hundreds to thousands of hours, motivating skeleton inputs. We show that far less pretraining suffices for an RGB-only model with a carefully designed loss. Our baseline, VISOR (VIdeo ISOlated-sign Recogniser), is a Hiera-B video transformer fine-tuned from Kinetics-400; SuperVISOR adds pose supervision with a visibility mask. To obtain SuperVISOR, the VISOR encoder and a lightweight decoder regress dense Gaussian heatmaps of 49 MediaPipe landmarks on unlabelled clips across four datasets and three sign languages, excluding target validation and test splits (71,278 clips, 59 hours). A binary visibility mask recording detection availability excludes missing detections from the loss, while the encoder receives complete RGB clips. Under a fixed setup, signer-independent ASL Citizen test Rec@1 is 82.91\% for VISOR, 83.13\% after unmasked pretraining and 84.93\% for SuperVisor (Rec@5 97.53\%), showing the gain comes from masking. Using one RGB clip without a pose estimator at inference, SuperVisor leads its ASL Citizen tier (exceeding SignReGraph at 82.31\%, VISOR alone accounts for 0.60 of the 2.62-point margin). Fine-tuned further from ASL Citizer SuperVISOR reaches 62.86\% per-instance top-1 on complete WLASL2000 and 86.24\% on relabelled WLASL1573, showing this 23.38-point gap reflects gloss label inconsistency.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0d190b09-8f

---
