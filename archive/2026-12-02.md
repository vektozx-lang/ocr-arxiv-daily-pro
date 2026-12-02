# OCR arXiv Daily Pro — 2026-12-02

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-01 09:10 - 2026-12-02 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3863eb78-7c

---

## 📄 论文详情

### 1. Beyond Accuracy: Evaluating Evidence Preservation under Visual Token Pruning in MLLMs

- **ArXiv ID**: [2612.01178v1](https://arxiv.org/abs/2612.01178v1)
- **作者**: Kahyeon Kim, Byeonggeuk Lim, YoungBin Kim
- **发布时间**: 2026-12-01
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.01178v1](https://arxiv.org/pdf/2612.01178v1)
- **相关度评分**: 10/10

#### 英文摘要

Multimodal large language models (MLLMs) achieve strong performance across vision--language tasks, but processing hundreds of visual tokens incurs substantial inference cost. Visual token pruning reduces this overhead, yet current evaluations mainly focus on aggregate accuracy and efficiency. This leaves an important question unanswered: does pruning preserve question-relevant visual evidence associated with correct prediction? We study this from an evidence-centric perspective by aligning retained tokens with scene-graph, OCR, and object annotations. Using token-count-matched restoration of dropped evidence and non-evidence tokens, we test whether evidence loss contributes to pruning-induced errors. Across multiple pruning methods, token budgets, and MLLMs, restoring evidence yields substantially greater recovery than restoring the same number of non-evidence tokens, while similar task accuracy can conceal markedly different evidence-preservation behavior. Our findings highlight evidence preservation as an important complementary criterion for evaluating visual token pruning.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4f551d51-4a

---

### 2. $\mathbf{D^4}$: Dense Depth from Differential Defocus

- **ArXiv ID**: [2612.02375v1](https://arxiv.org/abs/2612.02375v1)
- **作者**: Tianao Li, Mairui Li, Hongyu Wen, Praneeth Chakravarthula, Qi Guo...
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02375v1](https://arxiv.org/pdf/2612.02375v1)
- **相关度评分**: 10/10

#### 英文摘要

Depth from differential defocus (DfDD) is a physics-based depth estimation technique featuring high efficiency and simple optics. However, depth from defocus relies on scene texture, and existing DfDD methods produce sparse, noisy metric depth maps that lead to low accuracy when directly combined with existing depth refinement methods. In this work, we present Dense Depth from Differential Defocus ($\mathbf{D^4}$), a novel framework producing SOTA dense metric depth from a physics-based initialization and a data-driven depth prior. We combine an improved DfDD confidence equation with a physics-augmented lightweight network. Specifically, our network embeds DfDD's confidence-weighted depth map, augments a compressed ViT encoder with optics-conditioned frame-pair attention, and decodes depth with a DfDD-prompted head. We train for robustness to novel optics via on-the-fly approximate rendering and demonstrate zero-shot generalization across simulated and real-world datasets, including top-ranked performance on the real-world ZEDD benchmark.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 645f2574-8f

---

### 3. Geodesic Tensor Diffusion for Estimation of the Local Riemannian Metric in Machine Learning

- **ArXiv ID**: [2612.02345v1](https://arxiv.org/abs/2612.02345v1)
- **作者**: Alexandre L. M. Levada
- **发布时间**: 2026-12-02
- **分类**: cs.LG, cs.AI, math.DG
- **PDF**: [https://arxiv.org/pdf/2612.02345v1](https://arxiv.org/pdf/2612.02345v1)
- **相关度评分**: 10/10

#### 英文摘要

Distances are the raw material of nearest-neighbour search, clustering, kernel methods and graph-based learning, yet the Euclidean distance between two data points can be badly misleading when the data lie on a curved, folded or non-uniformly sampled manifold. The object that tells us how to measure lengths and angles \emph{locally}, at each sample, is the Riemannian metric tensor. We present Geodesic Tensor Diffusion (GTD), a simple and scalable algorithm that estimates this tensor at every point of a dataset. GTD imagines a random walker that takes one short step from each sample and records the second moment of the step. Three design choices make this idea work on real data: steps are measured along shortest paths of a $k$-nearest-neighbour graph, so that they follow the data instead of cutting across folds; step probabilities are corrected by an $α=1$ density normalization, so that densely sampled regions do not bias the estimate; and the reference point is excluded from its own neighbourhood. The algorithm needs one truncated Dijkstra search and one small singular value decomposition per sample, is embarrassingly parallel, and its cost grows only linearly with the ambient dimension. We explain, with simple arguments, why it works: the estimate does not depend on the sampling density, its systematic error is an explicit curvature term of order $h^2$, and it converges at explicit rates in which the ambient dimension enters only logarithmically. Experiments on synthetic manifolds, image manifolds in $\mathbb{R}^{1024}$ and handwritten digits confirm the theory down to its constants, show the advantages of GTD on folded manifolds and under non-uniform sampling, and identify its failure modes. A reference implementation is publicly available.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c57d8d43-53

---

### 4. Agent2Figure: Evidence-Grounded Scientific Figure Generation via Geometry Compilation to Editable Vectors

- **ArXiv ID**: [2612.02439v1](https://arxiv.org/abs/2612.02439v1)
- **作者**: Guian Fang, Mengsha Liu, Mike Zheng Shou
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02439v1](https://arxiv.org/pdf/2612.02439v1)
- **相关度评分**: 10/10

#### 英文摘要

Automatically generating scientific method figures requires both content faithfulness and geometric correctness. Existing approaches fall into two families: one directly produces non-editable raster images, while the other generates vector code but asks the model to predict absolute coordinates, which is where layout errors originate and where they are hardest to repair automatically. We propose Agent2Figure, which reformulates method-figure generation as a compilation process that separates semantic decisions from geometric solving. A language model first produces FigureSpec, a typed, evidence-grounded intermediate representation that describes visual elements, semantic relations, grouping constraints, and their source text in the paper, but contains no coordinates. A deterministic geometry compiler then solves all element positions, connection anchors, and orthogonal paths, so that alignment, non-overlap, and port-to-port connection hold by construction for every object it constrains and every relation FigureSpec declares. A geometry checker and a vision-language reviewer diagnose residual issues, after which the system patches FigureSpec and recompiles rather than editing the final image. On PaperBananaBench (292 samples), Agent2Figure reaches an overall score of 63.9 against 57.4 for PaperBanana under the same judge, on a scale where the author's own figure is 50 by construction, and lowers the alignment, non-orthogonality, and connector-crossing error rates to 3.4%, 7.2%, and 1.7%.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a14319cd-24

---

### 5. OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights

- **ArXiv ID**: [2612.02432v1](https://arxiv.org/abs/2612.02432v1)
- **作者**: Yanqing Liu, Letian Zhang, Huaxiu Yao, Zeyu Zheng, Yuyin Zhou...
- **发布时间**: 2026-12-02
- **分类**: cs.CV, cs.CL, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.02432v1](https://arxiv.org/pdf/2612.02432v1)
- **相关度评分**: 10/10

#### 英文摘要

Industry labs offer leading multimodal embedding models only via proprietary APIs (e.g., Google, Amazon, ByteDance) or open weights (e.g., Alibaba, Tencent, NVIDIA), without releasing their full post-training data, recipes, and code. We present OpenEmbed, a family of 0.8B-9B multimodal embedding models with frontier-competitive performance and fully open post-training. Built on Qwen3.5 backbones over 122 datasets (51M curated query-target pairs), our two-stage recipe pairs contrastive learning with decoupled distillation. Across 2B-9B, OpenEmbed matches or approaches leading industry models on MMEB-V2, scoring 81.1 on its 36 image tasks (including a state-of-the-art 97.6 on grounding) and 82.4 on 24 visual-document tasks at 9B. OpenEmbed-2B exceeds the strongest prior fully open 2B model (VLM2Vec-V2) by 14 points on images and 11 on visual documents. OpenEmbed-9B also surpasses public benchmark results for Google, Amazon, and Voyage APIs on DOCCI and ViDoRe V3. Controlled ablations show that broader task coverage, lightweight vision adaptation, explicit page negatives, and decoupled distillation drive these gains. We release our data, code, and weights to support fully reproducible multimodal embedding research.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a4ff26d9-a1

---

### 6. Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug

- **ArXiv ID**: [2612.02421v1](https://arxiv.org/abs/2612.02421v1)
- **作者**: Xiaobo Chen, Yan Mo, Sihong He
- **发布时间**: 2026-12-02
- **分类**: cs.SE, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.02421v1](https://arxiv.org/pdf/2612.02421v1)
- **相关度评分**: 10/10

#### 英文摘要

Coding agents are asked to make continuous integration (CI) pass, and many pipelines accept a repair once the static-analysis warning is gone and the build is green. We ask whether a green build means the bug is fixed. We study one trap: a flagged exception handler in a function whose docstring says the exception must propagate. Hidden tests check the documented behavior. In two synthetic-code studies, one registered on OSF and one hash-frozen before testing, agents rarely suppressed warnings on real bugs (at most 1.2%). On these traps, however, they cleared the warning and kept the bug in 22.5-75.0% of cases, usually by narrowing the handler to the exception that must propagate. Plain CI accepted 85.8% of these wrong repairs, and with the exception rules of ruff or pylint, 50.0%. A generic reminder helped one of three agents; a docstring-review turn and a CI check derived from the docstring helped all three. A third study, hash-frozen before testing, used real library and recent GitHub functions and 7 agents, four of them frontier models. Under the original CI, agents left the documented exception swallowed in 9.7-51.5% of traps. The review turn, which also adds tool calls, lowered this for every agent. An executable contract witness in CI lowered it for 4 of the 5 agents tested. On the half of the units with a witness, the rate fell from 12.6-54.8% to 0.0-6.0% (post hoc). A passing build does not test the documented error path; pipelines should test it directly.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d9b3a882-4a

---

### 7. FairSummEval: Unified Evaluator for Fairness in Abstractive Multi-document Summarization

- **ArXiv ID**: [2612.02306v1](https://arxiv.org/abs/2612.02306v1)
- **作者**: Olubusayo Olabisi, Yufei Tao, Ameeta Agrawal
- **发布时间**: 2026-12-02
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.02306v1](https://arxiv.org/pdf/2612.02306v1)
- **相关度评分**: 10/10

#### 英文摘要

Large Language Models (LLMs) have grown in popularity in recent years and are known for their ability to generate output in various forms. Text summarization is one of the uses of LLMs that have been highly beneficial to users. Given the millions of training parameters that go into training LLMs, they have achieved remarkable success in generating summaries of good textual quality, but not so much in fairness of multi-document sets written by diverse authors. We define four major fairness dimensions that should be passed down from source document to summary, to preserve the integrity in terms of diversity of the source document, and propose a unified metric FairSummEval for evaluating fairness in summarization without relying on input group distribution or proportion. To test the effectiveness of our proposed metric, we introduce a controlled set framework for metric validation since human perception of fairness is known to be subjective. We compare our metrics with other fairness metrics, and our results show that despite needing no attribute label or group distribution, our proposed metric is more consistent in evaluating fairness of summaries on both structured and unstructured data across multiple domains.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 046a728b-3b

---

### 8. Enhancing Transferability of Targeted Adversarial Attacks for Object Detection

- **ArXiv ID**: [2612.02212v1](https://arxiv.org/abs/2612.02212v1)
- **作者**: Alexis Winter, Romaric Audigier, Angélique Loesch, Bertrand Luvison
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02212v1](https://arxiv.org/pdf/2612.02212v1)
- **相关度评分**: 10/10

#### 英文摘要

Safety-critical object detection systems based on deep neural networks can be compromised by adversarial examples, which are inputs altered by small, bounded perturbations. Beyond affecting a single model, these perturbations can also transfer from a source model to deceive unknown detectors. In this work, we focus on targeted misclassification, which allows attackers to introduce specific malicious behaviours into the system. To generate transferable attacks, current methods rely on surrogate ensembling or loss engineering, and still transfer poorly across architectures, e.g., from CNN-based to Transformer-based detectors. In image classification, input transformations used as data augmentations improve the transferability of adversarial examples, but they have rarely been used for targeted attacks on detectors. To bridge these domains, we propose GSOD (Grid Shuffling for Object Detection), a targeted misclassification attack that adapts block-shuffling input transformations from classification to object detection. GSOD randomly shuffles the cells of a fixed uniform grid, with a new permutation for each view, and slices the bounding-box targets along the grid lines so that they move with their cells. Each view breaks the global scene layout while keeping valid, axis-aligned localization targets. This is meant to push the perturbation toward local object features rather than scene context. On PASCAL VOC, GSOD transfers the target class to more unseen detectors than prior targeted attacks. On both PASCAL VOC and MS COCO, it also causes the largest drop in detection performance (mAP and mAR) among the targeted attacks and input transformations we evaluate. Additionally, we provide insights into adapting classification-based transformations and composing ensembles for black-box attacks. Code is available at https://github.com/CEA-LIST/GSOD.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: fc8045c3-e4

---

### 9. GovernRAG: Governance of Retrieval and Response Generation

- **ArXiv ID**: [2612.02208v1](https://arxiv.org/abs/2612.02208v1)
- **作者**: Madhav Sunil, Tasneem AS
- **发布时间**: 2026-12-02
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.02208v1](https://arxiv.org/pdf/2612.02208v1)
- **相关度评分**: 10/10

#### 英文摘要

Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieval, document versioning, evidence tracking, grounding checks, and abstention address individual failure modes, but do not jointly preserve the scope of a human deployment approval as sources and their derived indexes change. GovernRAG introduces a governance layer with two contracts. The Knowledge-Scope Contract records an immutable deployment snapshot of approved document and chunk identifiers, source-file hashes, logical index manifests, and retrieval settings. Dense and sparse retrieval are restricted to this snapshot before evidence reaches the reranker or language model. A source or index mismatch marks the contract stale and blocks inference until human reapproval. The Grounding Contract assesses evidence sufficiency, checks claims against retrieved context, allows one repair attempt, and otherwise abstains. We evaluated GovernRAG in a pilot comprising a ten-query poisoned-knowledge experiment and forty live requests across four retrieval configurations. Each unrestricted configuration (dense and hybrid) returned 9 out-of-scope chunks among 50 retrieved results and crossed the approved boundary in 6 of 10 live queries. No out-of-scope chunks were observed for human-scoped retrieval or GovernRAG. GovernRAG detected all five simulated fingerprint mutations. The heuristic verifier abstained on 4 of 8 answerable queries, reducing task success to 50.0%. The pilot supports the feasibility of approval-bound retrieval governance and identifies verifier quality as the main practical limitation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2d328b6e-4c

---

### 10. Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models

- **ArXiv ID**: [2612.02142v1](https://arxiv.org/abs/2612.02142v1)
- **作者**: Runguo Li, Zijia Wang, Minglei Wang, Aizierjiang Aiersilan, Liang He...
- **发布时间**: 2026-12-02
- **分类**: cs.LG, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02142v1](https://arxiv.org/pdf/2612.02142v1)
- **相关度评分**: 10/10

#### 英文摘要

Online reinforcement learning (RL) has become a standard way to align text-to-image flow models with human preferences, but it erodes a property users value as much as quality: variety. After RL tuning, the images for one prompt converge on one composition; on SD3.5-Medium tuned with DiffusionNFT, held-out CLIP diversity falls to 38% of the base model's. Rather than retrain with a new objective, as most existing remedies do, we ask where along the sampling path diversity is lost and whether the reward needs that loss. Switching the adapter off by noise level reveals a sharp asymmetry: the collapse happens in the first few high-noise steps, where the adapter steers every seed toward the same layout, while the reward added there is largely redundant, since later steps recover it from the base model's own composition. Training needs these steps; sampling does not. We therefore propose late activation: the base model composes the image and hands over to the adapter below a noise level τ, with no retraining and no extra network evaluations. It keeps 96% of NFT's reward gain with 25% higher CLIP diversity and 23% less drift, beats early stopping and velocity or LoRA-weight scaling at matched reward, matches annealed guidance at half its sampling time, and holds across three rewards and four RL methods. Paired with a stronger training tilt, it improves on default NFT in reward and diversity at once, over ten training seeds per arm. Our noise-level attribution also offers a simple diagnostic of where RL tuning gains reward and loses diversity.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c2cd4b29-15

---

### 11. MARS: Segment Anything via Correspondence Matching

- **ArXiv ID**: [2612.02457v1](https://arxiv.org/abs/2612.02457v1)
- **作者**: Yufei Deng, Youmin Zhang, Junchao Yuan, Chenyang Fu, Yuchen Wan...
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02457v1](https://arxiv.org/pdf/2612.02457v1)
- **相关度评分**: 10/10

#### 英文摘要

Promptable segmentation tells a model where the target is but not what it looks like, so even correct point prompts can leak into the background or leave holes. We recast the task as correspondence matching and introduce MARS: each positive point becomes a visual prompt pairing its position with the image feature sampled there, and a ViT matches these prompts against the whole image before a DPT head decodes the mask. Trained on MARSET, a new dataset of high-resolution renders with pixel-accurate masks, MARS outperforms SAM and HQ-SAM in most settings, keeps improving as prompts are added, and transfers to specialized domains and one-shot segmentation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 27c027ac-c0

---

### 12. GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion

- **ArXiv ID**: [2612.02454v1](https://arxiv.org/abs/2612.02454v1)
- **作者**: Runyi Yang, Mengjiao Ma, Letian Shi, Deheng Zhang, Kanzhi Wu...
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02454v1](https://arxiv.org/pdf/2612.02454v1)
- **相关度评分**: 10/10

#### 英文摘要

Structured latent diffusion can now generate high fidelity single 3D object Gaussians, while practical scene-level counterparts remain limited in scope and fidelity. We present GaussianDiT, a framework for fast generation of indoor 3D Gaussian scenes via diffusion. We first learn a compact and structured full scene Gaussian encoder by leveraging a pretrained 3DGS foundation model in our generative architecture. We thus construct the GaussianVAE with a hierarchical adaptive decoder that can produce varying number of Gaussian primitives in hierarchically decoded cells. Consequently, the number of latents remains limited, and generation becomes tractable with a single flow transformer. Despite this simple design, we enable several generative applications with improved performance and a large speedup. On a corpus of more than 7,000 indoor scenes, GaussianDiT improves geometric coverage from 40.6% to 64.1% over the autoregressive baseline and yields better completions. Compared to the state-of-the-art GaussianGPT, sampling a scene takes roughly two seconds, which is 458x faster.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6297a99d-f0

---

### 13. CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models

- **ArXiv ID**: [2612.02452v1](https://arxiv.org/abs/2612.02452v1)
- **作者**: Junyuan Xiao, Yawen Shao, Siyu Ren, Xin Zhou, Jingqi Tian...
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02452v1](https://arxiv.org/pdf/2612.02452v1)
- **相关度评分**: 10/10

#### 英文摘要

Interactive video world models often struggle to preserve scene identity and geometry across viewpoint changes and extended exploration. We present CohereWorld, a reinforcement learning post-training framework that introduces two complementary rewards for spatial and long-horizon consistency. The Cross-Action Branch Consistency Reward aligns jointly visible scene content across noise-matched action branches from a shared history, while the Long-Horizon Loop Consistency Reward evaluates scene recovery at pose-matched revisits along closed camera trajectories. Both rewards combine semantic and geometric feedback, with cross-action supervision additionally anchoring information preservation to the last history observation. Together with action-following and visual-quality feedback, they form a three-level reward framework. Stagewise reward training progresses from action-and-quality warm-up to cross-action training and then loop training, with no reward evaluation or optimization at inference. We further introduce CohereBench and the accompanying CohereData to support consistency training and evaluate cross-action scene preservation and single- and repeated-loop consistency over short, medium, and long horizons. Experiments demonstrate leading cross-action and loop consistency on CohereBench and improved subject and background consistency on VBench. Systematic ablations validate the benefits of our consistency rewards and stagewise training.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 88a6bcb7-b9

---

### 14. Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers

- **ArXiv ID**: [2612.02451v1](https://arxiv.org/abs/2612.02451v1)
- **作者**: Shangye Song, Yun Sing Koh, Xinyu Zhang
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02451v1](https://arxiv.org/pdf/2612.02451v1)
- **相关度评分**: 10/10

#### 英文摘要

Larger diffusion transformers (DiTs) generate higher-quality images at the cost of many more parameters. Looped DiTs avoid this by running a shared group of blocks several times per sampling step. However, their sampling remains slow, since every step runs the full network, including several passes of the shared blocks. Training-free caching methods typically reuse cached results after a warm-up of full steps fixed for all prompts, but on Looped-DiT, we find that different images need different numbers of warm-up steps, so a fixed warm-up wastes full steps on some images and is insufficient for others. We thus propose $LoopCache$, a training-free caching method that lets the loop decide when caching starts. Its adaptive warm-up monitors the loop update, i.e. the total change made by the loop passes, and ends once this update settles. Compared with the output change monitored by existing methods, the loop update better separates images that need a long warm-up from those that need a short one. After the warm-up, a drift-corrected velocity cache reuses the velocity on the skipped steps, which is more accurate than the commonly reused residual, and at each refresh applies a correction that adds back the displacement these steps missed. Neither component requires extra forward passes. At $3.5\times$ and $4.8\times$ speed-ups, LoopCache generates images closer to the full model's than existing caching methods and keeps over 99% of the original average score.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 116e311f-1e

---

### 15. RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions

- **ArXiv ID**: [2612.02450v1](https://arxiv.org/abs/2612.02450v1)
- **作者**: Maksat Kengeskanov, Nina Konovalova, Ramazan Fazylov, Fabio Pizzati, Ivan Laptev
- **发布时间**: 2026-12-02
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.02450v1](https://arxiv.org/pdf/2612.02450v1)
- **相关度评分**: 10/10

#### 英文摘要

Animation of human characters and control of humanoid robots both require generative models of interaction. Generated interactions should adhere to input instructions, scene context, social norms and physical plausibility. While recent work has made great progress in human motion generation, generation of interactions remains agnostic to scene context and person-specific instructions. To address this problem, we introduce RoCoCo, a model that jointly generates video and 3D motion for two interacting humans from an image and a caption. Individual prompts specify which human performs each action, while joint processing allows both motions and the video to inform each other. We further improve physical plausibility through post-training based on body contacts and penetration, and reduce motion jitter through smoothing during denoising. Experiments on Inter-X and unseen interactions show improved text alignment and motion quality over motion-only methods and two-stage baselines. Our approach also improves video consistency over the base video model and assigns actions to the intended humans more reliably. We will release code and models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: db90da7b-9d

---
