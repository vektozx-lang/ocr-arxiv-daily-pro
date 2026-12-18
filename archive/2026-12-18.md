# OCR arXiv Daily Pro — 2026-12-18

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-17 09:10 - 2026-12-18 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: bd76d4a4-20

---

## 📄 论文详情

### 1. Label-Free Adaptation of Indic Printed OCR

- **ArXiv ID**: [2612.28429v1](https://arxiv.org/abs/2612.28429v1)
- **作者**: Akash Manna, Radha Krishna Deshpande, Ajoy Mondal, C. V. Jawahar
- **发布时间**: 2026-12-17
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.28429v1](https://arxiv.org/pdf/2612.28429v1)
- **相关度评分**: 10/10

#### 英文摘要

Optical Character Recognition (OCR) for Indic scripts faces severe performance drops when models are deployed in domains with unseen fonts, degraded print quality, or complex background common in historical and low-resource archives. Annotating new data for each domain is costly and often impractical. We present a label-free adaptation framework for Indic printed OCR requiring zero manual annotations. Our method uses an iterative semi-supervised training pipeline, starting from a pre-trained OCR model and refining it with high-confidence pseudo-labels from large unlabeled word-image corpora. A confidence-based selection mechanism filters noisy predictions, enabling effective domain adaptation even under heavy image degradation. Our adapted OCR demonstrates superior performance on degraded, historically significant documents featuring diverse printed fonts and multiple Indic languages. The proposed approach enables scalable and efficient OCR adaptation across varied domains and archive conditions by eliminating the need for manual annotations. It is particularly suited for large-scale digitization projects in multilingual, resource-constrained settings. All code and models will be publicly released to foster further research and real-world adoption.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: fa5690ad-26

---

### 2. When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification

- **ArXiv ID**: [2612.28747v1](https://arxiv.org/abs/2612.28747v1)
- **作者**: Quentin Telnoff, Emanuela Boros, Mickael Coustaty, Robin Jarry, Fabrice Crohas...
- **发布时间**: 2026-12-17
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.28747v1](https://arxiv.org/pdf/2612.28747v1)
- **相关度评分**: 10/10

#### 英文摘要

Local post-hoc explanations are widely used to interpret deep document classifiers, yet their reliability depends on design choices rarely examined jointly. We present a controlled empirical study of LIME on RVL-CDIP using a ResNet-50 classifier, investigating segmentation, masking baseline, distance function, kernel width, model output, and perturbation budget. We evaluate explanations through consistency, correctness, and local fidelity properties. Segmentation strongly affects stability by defining the interpretable representation and its dimensionality, while the perturbation budget governs the variability of surrogate estimates. Coarse grids and OCR-based representations achieve stable explanations with fewer perturbations than finer superpixel or hybrid segmentations. OCR-derived regions additionally align with document text, although their observed advantage partly reflects lower dimensionality rather than semantic structure alone. Our findings highlight interactions between representation, sampling, and locality, providing practical guidance for configuring LIME for document images.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3c618835-24

---

### 3. Quantifying Modality Contribution in Continuous User Memory

- **ArXiv ID**: [2612.29118v1](https://arxiv.org/abs/2612.29118v1)
- **作者**: Yurii Laba, Kyrylo Yemets, Viktor Zozulia, Yana Kurliak, Mariya Hirna
- **发布时间**: 2026-12-18
- **分类**: cs.AI, cs.CL, cs.HC
- **PDF**: [https://arxiv.org/pdf/2612.29118v1](https://arxiv.org/pdf/2612.29118v1)
- **相关度评分**: 10/10

#### 英文摘要

Personalized desktop agents must transform continuous, multimodal traces of user activity into a memory that contains enough useful information for retrieval while remaining compact over time. However, it remains unclear which observation modalities capture the most useful user knowledge, how complementary those modalities are, and how repeated observations should be consolidated without losing meaningful updates or recurring behavior. Our work quantifies how different modalities contribute to persistent memory representations and proposes methods for consolidating complementary modality-specific information into a compact and compute-efficient combination of modalities. We evaluate four desktop modalities: screen pixels, OCR text, accessibility trees, and interaction metadata, individually and in combinations. We additionally compare four proposition-merging strategies that reduce redundancy, incorporate temporal information, and control memory growth. Because repeated observations may restate existing knowledge, reflect updates, or capture recurring patterns, effective consolidation must distinguish redundant from novel, updated, and cyclic information. Our results show that Screen and OCR are the most accurate and stable individual modalities, with further gains from all pairwise combinations. At the same time, accessibility trees combined with interaction metadata offer the best overall trade-off between performance and computational efficiency. These findings highlight the complementary roles of modality selection and memory consolidation: modalities determine what user knowledge is captured, while consolidation determines what persists over time. Quantifying modality contribution together with proposition consolidation provides a principled basis for building compact, informative user representations for personalized and agentic information retrieval systems.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: dc2b7780-2b

---

### 4. A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications

- **ArXiv ID**: [2612.28031v1](https://arxiv.org/abs/2612.28031v1)
- **作者**: Wenpeng Mu, Xianglong Wu, Haolin Huang, Xun Li, Xinyue Xiong...
- **发布时间**: 2026-12-17
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.28031v1](https://arxiv.org/pdf/2612.28031v1)
- **相关度评分**: 10/10

#### 英文摘要

Advances in image generation enable the fabrication of convincing text-rich materials, such as contracts, transaction records, and credentials, creating opportunities for misuse in high-stakes applications. However, general-purpose image detection benchmarks provide limited coverage of these materials, leaving detector reliability in high-stakes text-rich settings insufficiently characterized. To support systematic evaluation and detector development in these settings, we introduce HiTRI (High-Stakes Text-Rich Images), a large-scale benchmark containing 388k+ images: 280k+ generated images and 108k+ real images collected from public sources. HiTRI covers six application categories to capture diverse high-stakes use cases. The generated subset spans 14 models and versions, covering open-weight and proprietary systems and multiple releases within selected families, enabling evaluation across diverse generation systems and model releases. We combine OCR-assisted screening and manual review with annotations of discrepancies between prompted and rendered text, and establish explicit partitions for detector training and evaluation. Experiments with nine representative detectors reveal both a substantial transfer gap and the value of target-domain training: detectors trained on a general-purpose dataset achieve at most 62.9\% average accuracy on HiTRI, whereas training on HiTRI enables eight methods to reach at least 94.4\%. Robustness tests reveal method-dependent sensitivity to compression, resizing, and blur, informing detector selection for text-rich images circulated online. HiTRI complements existing benchmarks with curated training data and systematic evaluation protocols for developing more reliable detection in high-stakes text-rich applications. The HiTRI dataset is publicly available on \href{https://www.modelscope.cn/datasets/Jason0123/HiTRI}{ModelScope}.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4c8a3e8f-46

---

### 5. Benchmarking Embodied Fluid Intelligence

- **ArXiv ID**: [2612.29393v1](https://arxiv.org/abs/2612.29393v1)
- **作者**: Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen...
- **发布时间**: 2026-12-18
- **分类**: cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.29393v1](https://arxiv.org/pdf/2612.29393v1)
- **相关度评分**: 10/10

#### 英文摘要

We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in immersive environments. The agent perceives each environment from first-person perspective, using vision, with no privileged information. The agent must infer the environment's objective from the layout and appearance of the environment itself -- and then achieve the objective by physically manipulating the environment's mechanisms. Our experimental results indicate that embodied fluid intelligence in frontier models has undergone a dramatic transformation. The success rate of frontier models on Flint went from 25.6% for Claude Opus 4.8 (released in late May 2026) to 98.1% for Gemini 4 Neon (released in November 2026) -- a 39x reduction in failure rate in six months. In comparison, human testers solved 92.9% of Flint environments on average. We perform extensive analyses that shed light on this transformation and highlight opportunities for further advancing embodied fluid intelligence.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 629a424f-ed

---

### 6. DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

- **ArXiv ID**: [2612.29191v1](https://arxiv.org/abs/2612.29191v1)
- **作者**: Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik
- **发布时间**: 2026-12-18
- **分类**: cs.RO, cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.29191v1](https://arxiv.org/pdf/2612.29191v1)
- **相关度评分**: 10/10

#### 英文摘要

Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation model (DINOv2) in its first denoising step, from the past frames and the candidate actions alone. These features capture the content and layout of the scene rather than its exact appearance, so a planner can compare the prediction directly with the goal image after a single denoising step, without generating the video. Second, we show that DualWM plans more accurately than three feature-space world models. On held-out DROID episodes, it reduces the error of the planned motion from 4.3 cm for the best of them to 2.6 cm, and it reaches the goal more often in closed loop, both in simulation and on a real robot. Third, we show that the network also generates better video than the same model trained for video alone, most clearly on the wrist camera, by feeding the predicted features back during generation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: cf13ef9c-b2

---

### 7. EMCoP: Efficient Multi-Task Cooperative Perception

- **ArXiv ID**: [2612.29142v1](https://arxiv.org/abs/2612.29142v1)
- **作者**: Advait Gupta, Hasin Us Sami, Basak Guler, Hang Qiu, Srikanth Krishnamurthy...
- **发布时间**: 2026-12-18
- **分类**: cs.CV, cs.LG, cs.RO
- **PDF**: [https://arxiv.org/pdf/2612.29142v1](https://arxiv.org/pdf/2612.29142v1)
- **相关度评分**: 10/10

#### 英文摘要

Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's position, its expected movement and road layout helps an agent plan a feasible path. A naive extension of state-of-the-art frameworks would be to exchange information for all tasks independently, imposing heavy strain on shared bandwidth. However, tasks can provide overlapping information: e.g., detection and segmentation can both indicate that a region is occupied. If either provides enough information to plan around it, sharing additional features from both may improve their separate predictions without improving the path. Motivated by this insight, we introduce EMCoP, an $\textbf{E}$fficient $\textbf{M}$ulti-task $\textbf{Co}$operative $\textbf{P}$erception framework that trains a single reinforcement-learning policy to consider all tasks together when deciding how much information each task should share in the current scene. By evaluating the decision space through its effect on the agent's planned path, the policy learns which combinations keep path errors and collisions low while minimizing communication. EMCoP further reduces communication by identifying recurring situations where recently received information remains sufficient. We evaluate EMCoP in cooperative driving on V2X-Sim. Extensive experiments demonstrate that EMCoP is able to reduce communication volume by up to 73% relative to full sharing, where every agent broadcasts all task information without selection.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1559dc93-e3

---

### 8. From Relevance to Utility: Yuanbao Search for LLM Agents

- **ArXiv ID**: [2612.29115v1](https://arxiv.org/abs/2612.29115v1)
- **作者**: Yu Lu, Lixin Zou, Jane Xi, Kailin Jiang, Haiming Xu...
- **发布时间**: 2026-12-18
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.29115v1](https://arxiv.org/pdf/2612.29115v1)
- **相关度评分**: 10/10

#### 英文摘要

Yuanbao Search is a Tencent-built search engine designed for LLM agents rather than human browsing. Conventional search systems primarily optimize human-centric relevance and interaction signals, which are not directly aligned with the utility of retrieved documents for downstream LLM generation. To bridge this gap, we unify retrieval, ranking, and document selection under a single Query-Specific Rubric. The rubric is produced by a coarse-to-fine pipeline at scale and defines utility for individual documents and for document sets. A Labeler predicts document utility for retrieval and ranking. A fixed evaluator uses the same rubric to score sets during training of an offline selection teacher, whose selections supervise the online Gist Selector through distillation. Alignment alone is not sufficient, because long-document ranking and set selection must also fit the serving budget. FineGist compresses each document into a segment-level Gist memory that is computed offline, frozen after multi-task pre-training, and reused across queries, and hierarchical KV reuse substantially reduces document-side storage. The Gist Selector compresses each candidate into a few Gist states and reads a compact candidate pool before choosing a set. Both stages stay within the production latency budget, and the compressed ranker remains close to the uncompressed upper bound. Deployed in Yuanbao Search, the pipeline improves end-to-end answer quality by 11.30% over the online production baseline.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 374c092f-16

---

### 9. J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking

- **ArXiv ID**: [2612.29110v1](https://arxiv.org/abs/2612.29110v1)
- **作者**: Minghan Li, Eric Gaussier
- **发布时间**: 2026-12-18
- **分类**: cs.IR, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.29110v1](https://arxiv.org/pdf/2612.29110v1)
- **相关度评分**: 10/10

#### 英文摘要

Long-document reranking requires identifying relevant evidence and comparing documents, but independently scoring every block incurs substantial inference overhead. We propose J2List, a training-free, two-level listwise reranker using the JEV decision model. The inner stage jointly scores blocks within each document and selects original evidence by expected relevance (ER); the outer stage uses the same model to compare documents through their evidence, without propagating inner scores. On TREC DL19 and DL23 document ranking, J2List achieves nDCG@10 of 0.759 and 0.481, respectively. Gains over leading-block and Qwen3-based selection are significant on both datasets. Compared with independent block scoring, inner listwise scoring reduces requests by 97.4% and input tokens by 57.3% on DL19, with similar and even higher observed effectiveness. Ablations identify outer listwise comparison as the larger source of effectiveness gains and support ER over most-likely grade (MLG) document scoring.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 20d06a09-96

---

### 10. AMoMo: The Future as a Query for World Motion Models

- **ArXiv ID**: [2612.29449v1](https://arxiv.org/abs/2612.29449v1)
- **作者**: Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu, Binbin Huang, Anpei Chen
- **发布时间**: 2026-12-18
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.29449v1](https://arxiv.org/pdf/2612.29449v1)
- **相关度评分**: 10/10

#### 英文摘要

We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed frame, without generating any future image. A decoder combines this readout with the observed depth to predict a heatmap and a depth map for each waypoint, and camera geometry lifts them into 3D. We train the decoder jointly with LoRA adapters in the video DiT, using trajectory supervision only. Across seven test sets, AMoMo lowers the average displacement error to 13.8 cm from 24.7 cm for the strongest baseline, and runs in 0.35 s per prediction. The code and data are available at https://yubel426.github.io/AMoMo

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 67be2a97-20

---

### 11. RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking

- **ArXiv ID**: [2612.29448v1](https://arxiv.org/abs/2612.29448v1)
- **作者**: Connor Dunlop, Pinar Yanardag
- **发布时间**: 2026-12-18
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.29448v1](https://arxiv.org/pdf/2612.29448v1)
- **相关度评分**: 10/10

#### 英文摘要

Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires. Existing work bridges the gap through ODE-to-SDE conversion, transforming the deterministic ODE into an equivalent SDE to inject the noise GRPO needs, but the resulting samplers are inefficient and converge slowly. We propose a groupwise policy optimization algorithm that directly learns from the relative ranking among samples drawn from the same prompt. Intuitively, the model is trained to rank: samples favored by the reward model should incur lower flow-matching velocity prediction error, and a cross-entropy between the reward-induced and model-induced ranking distributions over each group provides a smooth, differentiable objective that enforces this. Since the method does not need stochastic policy-gradient rollouts, it preserves the efficient deterministic ODE sampler throughout training, leading to substantially faster convergence. On video generation benchmarks, this approach requires far fewer GPU-hours than SDE-based GRPO baselines while achieving superior performance on both in-domain and out-of-domain metrics.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7a021336-d9

---

### 12. Self-Sparsifying Representations in Joint-Embedding Predictive Architectures

- **ArXiv ID**: [2612.29447v1](https://arxiv.org/abs/2612.29447v1)
- **作者**: Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer, Salman Khan, Fahad Khan
- **发布时间**: 2026-12-18
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.29447v1](https://arxiv.org/pdf/2612.29447v1)
- **相关度评分**: 10/10

#### 英文摘要

Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We show that much of this degradation is an optimization cost rather than a limit of the sparse code, as aggressive sparsity shrinks gradients and limits early formation of informative features. We therefore introduce S$^2$-JEPA, a self-sparsifying JEPA that paces sparsification from loss curvature and corrects optimization strength from code density, adapting both throughout learning without labels or reference runs. At $\sim 96\%$ sparsity, reference-free S$^2$-JEPA improves frozen encoder and sparse projector accuracy over fixed-sparse training by up to $14.4$ and $14.5$ points, and exceeds its dense counterpart on CIFAR-100 and STL-10, while retaining $97.2\%$ of its accuracy on ImageNet-100. On ImageNet-1K, it improves encoder accuracy by $10.0$ points over fixed-sparse training at the same $95\%$ sparsity, with gains consistent across ResNet and ViT backbones and four optimizers. Pretrained on CIFAR-100, S$^2$-JEPA improves mean transfer accuracy across five datasets by $8.7$ points over fixed-sparse training, matches dense transfer accuracy, and outperforms dense JEPA codes in nearest-neighbor retrieval while using $12\times$ less storage. On the full ImageNet-1K gallery, its codes enable $11.4\times$ faster exact search on CPU and $3.1\times$ faster on GPU, with a $10\times$ smaller index.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ba4f15a8-7d

---

### 13. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring

- **ArXiv ID**: [2612.29444v1](https://arxiv.org/abs/2612.29444v1)
- **作者**: Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan...
- **发布时间**: 2026-12-18
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.29444v1](https://arxiv.org/pdf/2612.29444v1)
- **相关度评分**: 10/10

#### 英文摘要

Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outputs from recent anchors using latent-state and timestep geometry, calibrates this predictor from pre-call forecast errors, and reanchors once accumulated exposure indicates that further prediction is unreliable. It adds no neural evaluation on skipped steps and leaves the native schedule and solver unchanged. Its routing signal tracks the reuse error more closely than those of prior caches (Spearman $ρ{=}0.95$ against each method's own error, versus at most $0.50$, and $0.61$ against a common error, versus at most $0.36$). Across four world-model families and seven benchmarks, DARC is faster and more energy-efficient than prior caches on every family, reaching 2.4-3.0$\times$ end-to-end speedup with 59-70\% lower energy on the edge-class Jetson AGX Thor and up to 3.8$\times$ across five GPU platforms, with near-reference quality. When all caches are tuned to the same speed, DARC stays closest to the unaccelerated model on all seven benchmarks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c6867ee5-ca

---

### 14. OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation

- **ArXiv ID**: [2612.29445v1](https://arxiv.org/abs/2612.29445v1)
- **作者**: Tahira Kazimi, Connor Dunlop, Shubhankar Borse, Munawar Hayat, Fatih Porikli...
- **发布时间**: 2026-12-18
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.29445v1](https://arxiv.org/pdf/2612.29445v1)
- **相关度评分**: 10/10

#### 英文摘要

Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events unfold simultaneously: models may entangle distinct behaviors, assigning the effects of one event to the objects involved in another. For example, a scene depicting "smoke rising from an incense stick and honey dripping from a spoon" may instead show smoke emerging from the spoon. To address this, we introduce OctoPhys, a novel framework for disentangling concurrent physical events via an orthogonality objective that discourages interference between independent events and an alignment objective that promotes physically plausible dynamics for each event. Our experiments across VideoPhy2, OctoPhysBench, and Physics-IQ, covering both single and multiple physical events, show that OctoPhys substantially improves physical plausibility over the base model and outperforms existing approaches. We also release OctoPhysBench, a benchmark for evaluating the physical plausibility of generated videos depicting multiple concurrent physical events.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2a52fe29-f9

---

### 15. What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models

- **ArXiv ID**: [2612.29446v1](https://arxiv.org/abs/2612.29446v1)
- **作者**: Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan...
- **发布时间**: 2026-12-18
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.29446v1](https://arxiv.org/pdf/2612.29446v1)
- **相关度评分**: 10/10

#### 英文摘要

In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver's most frequent answer serves as a self-defined "golden label". This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding signal be trusted? We identify two failure modes: Proposer bias, where question rewards favor invalid or unhelpful tasks, and Solver bias, where agreement-based supervision reinforces shared errors as self-generated ground truth. Across seven checkpoints on POPE and HallusionBench, unanimous errors account for 14.5% to 76.7% of wrong majority answers, while entropy-targeted question rewards can further increase invalid questions. We propose a grounded learning curriculum that separates what to trust from what to learn. A frozen detector grounds candidate questions in visual evidence and constructs supported answer sets in place of Solver consensus. The Solver learns from the full supported set, while the Proposer earns credit only when matched trial updates yield greater Solver progress on separate probe images. No task-specific QA labels, teacher model, or answer judge are used, preserving the self-evolving setting while grounding its signals in visual evidence. On eleven standard benchmarks, our curriculum raises Qwen3.5-9B's average accuracy from 75.58% to 78.61%, with the largest gains on CV-Bench (+4.85) and MMBench (+4.80), and consistently improves Qwen2.5-VL-7B (+2.88) and Qwen3-VL-8B (+2.60). Evidence-grounded targets drive most of the gain, outperforming majority-vote targets by 2.43 points, while a learned Proposer adds a consistent 1.30-point gain over a frozen one.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 413d0179-14

---
