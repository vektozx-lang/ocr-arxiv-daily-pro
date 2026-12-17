# OCR arXiv Daily Pro — 2026-12-17

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-16 09:10 - 2026-12-17 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f0a65d68-b6

---

## 📄 论文详情

### 1. GlyphTune: Controlling Stroke Deformation for Chinese Semantic Typography

- **ArXiv ID**: [2612.26518v1](https://arxiv.org/abs/2612.26518v1)
- **作者**: Kunchong Shi, Jing Zhang
- **发布时间**: 2026-12-16
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.26518v1](https://arxiv.org/pdf/2612.26518v1)
- **相关度评分**: 10/10

#### 英文摘要

Scene-level Chinese semantic typography requires strokes to depict objects while retaining the structural cues for character recognition. We present GlyphTune, a vector optimization framework that couples reference-based geometric regularization with diffusion-based semantic guidance on shared editable Bezier paths. Structure-Preserving Deformation Regularization (SPDR) combines point-, skeleton-, and region-level geometric regularization to regulate control-point placement, stroke-core coverage, and regional foreground occupancy, respectively. Path-Selective Score Distillation (PSSD) uses supplied role--stroke associations to select and independently render path subsets for role-conditioned masked distillation, restricting each local branch's direct gradients to its selected paths. Joint optimization with scene-level diffusion guidance produces editable SVG components. Ablations support complementary roles for core coverage and occupancy control and show an incremental role-level alignment gain from PSSD. GlyphTune achieves the highest mean scene- and role-level image--text alignment scores among the evaluated methods and improves OCR accuracy over ScDiff by 7.40 percentage points. The code of GlyphTune is available at the following address: https://github.com/JingVIPLab/GlyphTune.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c6e66072-5c

---

### 2. Quantifying the Violin Channel of Minima to Assess Potential Length Reduction

- **ArXiv ID**: [2612.27155v1](https://arxiv.org/abs/2612.27155v1)
- **作者**: Philémon Beghin, Anne-Emmanuelle Ceulemans, François Glineur
- **发布时间**: 2026-12-17
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27155v1](https://arxiv.org/pdf/2612.27155v1)
- **相关度评分**: 10/10

#### 英文摘要

Historical instruments of the violin family have undergone various morphological modifications since the Baroque period. The most common are reductions in width and length, carried out to conform to dimensional standards that emerged during the 18th century. Identifying such alterations is of major interest for organology, yet length reduction in particular remains difficult to detect: the modifications are subtle, instruments have aged and deformed over centuries, and no quantitative geometric method has so far been proposed for this purpose. This paper introduces a data-driven approach for the geometric characterisation of length reduction, based on the channel of minima (the shallow groove running along the contour of violin plates). A regularised smoothing spline is fitted to the raw channel points extracted from photogrammetric 3D models, and the distance between the fitted curve and the plate contour is computed as a function of arc length along the channel. The resulting distance profiles reveal a characteristic convergence of the channel towards the plate contour near the extremities of reduced instruments, consistent with the geometric consequence of material removal. Several scalar features are derived from these profiles and their distributions are examined across a corpus of 25 violins and violas from the Musical Instruments Museum (MIM, Brussels). While the profiles provide a visually compelling geometric signature of length reduction, the overlap between reduced and non-reduced instruments prevents clear automatic discrimination.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0994b37b-64

---

### 3. Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering

- **ArXiv ID**: [2612.27085v1](https://arxiv.org/abs/2612.27085v1)
- **作者**: Dai Ba Nguyen, Tin Van Huynh, Kiet Van Nguyen, Ngan Luu-Thuy Nguyen
- **发布时间**: 2026-12-17
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.27085v1](https://arxiv.org/pdf/2612.27085v1)
- **相关度评分**: 10/10

#### 英文摘要

Question answering systems increasingly cite the passages they read, yet few resources can check whether each statement is supported by the sentences it cites, and none exists for Vietnamese. We present ViOMuRe, to the best of our knowledge the first Vietnamese benchmark for citation-grounded question answering over multiple documents. It pairs every answerable question with sentence-level gold evidence and includes two no-answer regimes, in which the model should abstain. ViOMuRe contains 5,452 LLM-generated items in six domains. All scores are computed on a human-audited gold set of 188 items (121 answerable items from 53 question clusters, 29 distractor-only and 38 no-context items), and the remaining items form a silver release for development and training. Our results also suggest that the LLM verifier we tested is not sufficient on its own for such items, because it missed most errors that require reasoning across passages. Evaluating 13 models, we find that correct answers often do not cite their support statement by statement. Exploratory analyses suggest that, for the most accurate models, this is mainly a matter of where citations are placed, which an instruction to cite every statement largely corrects, whereas more of the failures of less accurate models are unsupported or missing citations. Citation scores therefore depend on both the citation rule and the prompt, and we recommend that benchmarks report both. The data, labels and code will be released when the article is accepted.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 5a53d844-3c

---

### 4. From Macro to Micro: Intent-Aware Micro-Assessment Generation

- **ArXiv ID**: [2612.26970v1](https://arxiv.org/abs/2612.26970v1)
- **作者**: Aashish Pandey, Ram Dantu
- **发布时间**: 2026-12-17
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.26970v1](https://arxiv.org/pdf/2612.26970v1)
- **相关度评分**: 10/10

#### 英文摘要

Complex assessment questions often combine multiple concepts and skills, limiting the granularity of instructional feedback and competency evaluation. This paper introduces an intent-aware micro-assessment generation framework that formulates question decomposition as a selective, fixed-cardinality set-control problem. The framework evaluates generated sets across five interpretable dimensions: intent preservation, conceptual coverage, atomicity, redundancy, and semantic drift. These signals govern targeted refinement, adaptive stopping, and best-set selection without requiring gold-standard decompositions or additional model training. Experiments on 400 university assessment questions generate 1,200 micro-assessments using Llama-3.1-70B-Instruct and embedding-based semantic evaluation. The framework accepts 79.25% of initial sets without refinement, requiring an average of 1.30 generator invocations and 9.60 documented total LLM invocations per source question. Among flagged sets, atomicity improves from 0.62 to 0.81, while semantic drift decreases from 0.46 to 0.32. Compared with matched no-feedback resampling, feedback-guided selection yields higher descriptive atomicity and lower redundancy, although the composite difference is not statistically significant (p = 0.061). Method-blind human evaluation yields an overall quality score of 4.2 out of 5, while post hoc Bloom taxonomy and proficiency annotations achieve 92% and 89% agreement with human labels, respectively. External validation on the BREAK dataset provides evidence of structural transferability. The proposed framework establishes an interpretable quality-control architecture for constrained language generation and selective decomposition refinement under weak supervision.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1892cbc2-98

---

### 5. The Finite Convex Geometry of Text Embeddings

- **ArXiv ID**: [2612.26809v1](https://arxiv.org/abs/2612.26809v1)
- **作者**: Ryunosuke Abe, Takatomi Kubo, Kazushi Ikeda
- **发布时间**: 2026-12-16
- **分类**: cs.LG, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.26809v1](https://arxiv.org/pdf/2612.26809v1)
- **相关度评分**: 10/10

#### 英文摘要

How is linearly readable semantic information organized within embedding spaces, and which aspects are shared across models? Linear decodability alone does not characterize geometric organization, and even identical predictive behavior leaves coordinate ambiguity in learned representations. We focus on convex combinations, which commute with affine transformations and readouts while preserving mixture coefficients. This motivates geometric analysis via affine readouts within models and testing whether independently fitted models share convex structure without estimating coordinate alignment. Using archetypal analysis, we construct finite convex representations with a small set of archetypes estimated within the data's convex hull from embedding geometry alone. In multiple embedding models, this convex approximation largely preserves classification performance and relative score structure across labels. Although individual archetypes are selective for specific labels, almost all documents are represented by convex mixtures of archetypes with different predicted labels. These mixtures outperform discrete assignment to a single archetype and reflect continuous inter-label structure. In cross-model comparisons, matching independently fitted archetypes solely via mixture coefficients on shared documents reveals geometric correspondence among strongly matched pairs and shared relative readout score profiles across labels. Transferring mixture coefficients onto matched archetypes of another model predicts its relative scores, thus extending this correspondence to the document level. These results suggest that the organization of linearly readable semantic information is reflected in the finite convex geometry of text embeddings, and that this structure is partly shared across models. Finite convex representation thus offers a geometric framework for analyzing the shared semantic structure.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f1e4f9fb-a3

---

### 6. SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages

- **ArXiv ID**: [2612.27083v1](https://arxiv.org/abs/2612.27083v1)
- **作者**: Avyav Kumar Singh, Alejo López-Ávila, Jose Luis Cantarero Delgado, Carlos Moral-Rubio, Rodrigo Agerri...
- **发布时间**: 2026-12-17
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.27083v1](https://arxiv.org/pdf/2612.27083v1)
- **相关度评分**: 10/10

#### 英文摘要

Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs, the safe twin keeps the alarming wording of the harmful one, which probes OR, while in the other half the harmful twin keeps an ordinary wording to probe UR. We evaluate 23 models on 181,723 answers, labelled by two LLM judges whose verdicts we combine with a stacked classifier calibrated to 1,122 human labels. We show that OR and UR trade off across models (Spearman's $ρ=-0.76$ in high-resource languages), i.e., models that refuse least are the ones that comply most with harmful requests (34.0% against 12.1% for the eight models with the lowest and highest OR). In low-resource languages, models refuse harmful requests less often (52.5% against 62.2%), partly due to incoherent answers, while coherent answers comply more often with harmful requests, fully or partially (41.9% against 36.7%). Overall, scoring only one side favours models that fail the other side.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f582608c-24

---

### 7. Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis

- **ArXiv ID**: [2612.27231v1](https://arxiv.org/abs/2612.27231v1)
- **作者**: Shilong Zhang, Shoufa Chen, Yatai Ji, Hui Ding, Wei Peng...
- **发布时间**: 2026-12-17
- **分类**: cs.CV, cs.AI, cs.MM
- **PDF**: [https://arxiv.org/pdf/2612.27231v1](https://arxiv.org/pdf/2612.27231v1)
- **相关度评分**: 10/10

#### 英文摘要

The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean latents with pretrained representations mitigates this tension. We further argue that improving the representations of noisy latents is the key to pushing the reconstruction-diffusability frontier. Guided by this insight, we design noisy semantic learning, which uses a semantic denoiser to align noisy latents with pretrained representations. We identify and overcome four obstacles (information hacking, high-noise bias, clean-target confusion, and channel imbalance), unlocking its potential to shift the trade-off. Moreover, we establish a principle for choosing and even combining representation targets: a target that excels at an understanding task (e.g., text, motion, faces, or hands) helps improve the corresponding diffusability. With these designs, our NoLA (Noisy Latent Alignment) VAEs substantially raise the reconstruction-diffusability upper bound for both images and videos against community-released VAEs. The approach also extends naturally to other modalities such as speech.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8cecd10d-ca

---

### 8. Cardea: Learning How Much Robot Policies Should Rely on Imagination

- **ArXiv ID**: [2612.27229v1](https://arxiv.org/abs/2612.27229v1)
- **作者**: Xiuyu Yang, Haoyu Zhen, Yuncong Yang, Junyi Cao, Xueyang Yu...
- **发布时间**: 2026-12-17
- **分类**: cs.RO, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27229v1](https://arxiv.org/pdf/2612.27229v1)
- **相关度评分**: 10/10

#### 英文摘要

Joint video-action models, or world action models, generate an imagined future with each action chunk, which their actions attend to. The joint-modeling policy always fully relies on it and the video-free policy never does, yet neither is best on every task. We present Cardea, which learns how much to rely on the imagined future in each state. An imagination gate scales the attention from action tokens to the imagined future and leaves the future itself unchanged. Its two ends recover the two fixed policies exactly, and training only at these ends yields plausible actions at every gate in between. A lightweight gate policy, learned from task success on top of the frozen model, then sets the gate before each action chunk. On RoboTwin 2.0, Cardea reaches a success rate of 63.8% on seven hard tasks, outperforming the best endpoint policies (59.7%) and best-of-three fixed gate oracle (61.3%). On a real robot, Cardea (45%) also outperforms both fixed policies (25.0% and 30.0%). Moreover, the learned gates reveal how the reliance on the imagined future changes as the state evolves. Code and models will be released at https://orangesodahub.github.io/Cardea/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a7d57178-05

---

### 9. OpenVGL: Multi-view Pre-training Enables Efficient Visual Geometry Learning

- **ArXiv ID**: [2612.27228v1](https://arxiv.org/abs/2612.27228v1)
- **作者**: Zhongxiao Cong, Alan Z. Song, Andrew Owens, Shubham Tulsiani
- **发布时间**: 2026-12-17
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27228v1](https://arxiv.org/pdf/2612.27228v1)
- **相关度评分**: 10/10

#### 英文摘要

Feed-forward visual geometry models have steadily improved by training on ever-larger 3D-labeled datasets, with recent systems using millions of annotated sequences. However, such data is costly to obtain, and often proprietary, making these systems difficult to reproduce and study. We hypothesize that generalizable visual geometry prediction need not rely on large-scale 3D supervision, i.e., multi-view representations can be learned from abundant videos without 3D annotations, and then adapted for 3D prediction with a modest amount of labeled data. Specifically, we pre-train a multi-view transformer on millions of clips from existing video datasets using dense correspondence prediction as the sole objective, and find that the learned features match or outperform those from other pre-training objectives across several downstream tasks e.g. scene flow and robot action prediction. We then adapt this backbone using only 50K publicly available 3D-labeled sequences, and the resulting model, OpenVGL, matches or outperforms state-of-the-art models trained on millions of 3D-labeled sequences. OpenVGL thus provides a fully open and efficient recipe for visual geometry learning, which we hope allows the community to better study and improve these models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 50334e8b-a3

---

### 10. MOSAIC: Benchmarking Late-Bound Robotic Manipulation

- **ArXiv ID**: [2612.27226v1](https://arxiv.org/abs/2612.27226v1)
- **作者**: Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong, Maulik Bhatt...
- **发布时间**: 2026-12-17
- **分类**: cs.RO, cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27226v1](https://arxiv.org/pdf/2612.27226v1)
- **相关度评分**: 10/10

#### 英文摘要

Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet more history is not better. Irrelevant past events distract execution while driving up GPU memory use and latency. To this end, prior methods commonly compress the entire history, which is lossy and drops fine details before the task is known. To study this problem, we introduce MOSAIC, a benchmark that pairs a shared history and starting state with different later instructions, along with ground-truth annotations of the relevant events. We further introduce ReWAM, a sparse-retrieval framework for world-action modeling, with three baselines (ReWAM-Native, ReWAM-Sup, and ReWAM-Agent). Each baseline retains detailed visual history in memory and reads a few task-relevant chunks at inference. Experiments show that full-history conditioning works for simple tasks, whereas temporal, relational, and trajectory tasks benefit from selective recall. Controlled interventions further separate failures in finding past evidence from failures in using it, while sparse access keeps inference latency nearly constant over long histories.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 04b8efbf-53

---

### 11. NanoRelive: Interactive Video Replay in Real Time

- **ArXiv ID**: [2612.27224v1](https://arxiv.org/abs/2612.27224v1)
- **作者**: Yue Chen, Xingyu Chen, Kaicheng Yu, Gerard Pons-Moll, Yuliang Xiu
- **发布时间**: 2026-12-17
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27224v1](https://arxiv.org/pdf/2612.27224v1)
- **相关度评分**: 10/10

#### 英文摘要

Interacting with a captured video requires faithful visual feedback as users change the camera, revisit moments, and edit objects. We present NanoRelive, a framework for real-time video replay across diverse real-world scenes. Our key insight is to store the world in an editable scene proxy and compact scene tokens, making high-fidelity replay a lightweight refinement task after each interaction. A shared scene builder predicts geometry, constructs a Gaussian proxy analytically, and aggregates source observations into compact scene tokens. These tokens provide global context in fewer tokens, while the rendered proxy guides one-step synthesis. Joint image and geometry supervision adapts the shared representation for generation while preserving geometric capabilities. Editing the Gaussian proxy provides object control through the same refinement interface. Across static and dynamic tasks, NanoRelive synthesizes novel views at 43 FPS, with 20.9x the rendering throughput and 43% less peak GPU memory than InSpatio 1.5.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ad9d9621-64

---

### 12. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation

- **ArXiv ID**: [2612.27215v1](https://arxiv.org/abs/2612.27215v1)
- **作者**: Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour...
- **发布时间**: 2026-12-17
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.27215v1](https://arxiv.org/pdf/2612.27215v1)
- **相关度评分**: 10/10

#### 英文摘要

Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher on self-rollouts, they rely on additional distillation stages and trade sample diversity for quality. To tackle these, we introduce Causal Parallel Decoding Distillation (Causal PDD), a single-stage distillation framework that achieves superior quality and diversity by matching the chunk-wise trajectory of a causal teacher and the window-wise distribution of a bidirectional teacher. To bound the attention cost over long horizons while preserving distant details, we introduce a learnable KV compressor and selector that compress older frames and retrieve relevant history. Across text-to-video, camera-controlled image-to-video with viewpoint revisits, and depth-conditioned video-to-video generation, our method achieves state-of-the-art performance and long-horizon consistency in real time. Project Page: https://research.nvidia.com/labs/genair/causal-pdd

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 74b3b0c2-e8

---

### 13. Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness

- **ArXiv ID**: [2612.27210v1](https://arxiv.org/abs/2612.27210v1)
- **作者**: Jiacheng Cui, Xinyue Bi, Jiacheng Liu, Xiaohan Zhao, Zhiqiang Shen
- **发布时间**: 2026-12-17
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27210v1](https://arxiv.org/pdf/2612.27210v1)
- **相关度评分**: 10/10

#### 英文摘要

Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output cannot be verified or corrected except by generating again. We explore an alternative paradigm: code as an executable visual representation (CEVR) implemented through an Image-to-Code-to-Image framework, in which coding agents generate images through structured scene construction, physical rendering, and iterative refinement. Despite its interpretability, editability, and verifiability, code-based image generation exhibits a substantial photorealism gap. We argue that much of this realism gap is a harness gap. To bridge it, we introduce a photographic agentic harness integrating three essential components: a physical world, a photographic camera, and a critical eye. The harness enables physically grounded scene construction, photographic rendering, and feedback-driven code refinement, without generative models or external assets. Across four frontier coding agents and 12,790 real photographs from ten ImageNet-1K scene categories, CEVR reduces KD-DINOv2 by 41-61% and CMMD by 4-17% relative to a Canvas2D harness. Although a realism gap remains, our findings highlight the potential of CEVR and establish agentic harness design as a promising direction for photorealistic image generation. Code is available at https://github.com/Jiacheng8/CEVR.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9086d6a6-7e

---

### 14. LidarCity: LiDAR Simulation in a Procedurally Generated World

- **ArXiv ID**: [2612.27206v1](https://arxiv.org/abs/2612.27206v1)
- **作者**: Anastasiia Lelekova, Alexandra Ovsyannikova, Anastasiia Leskova, Daniil Baryshev, Maksim Petukhov...
- **发布时间**: 2026-12-17
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27206v1](https://arxiv.org/pdf/2612.27206v1)
- **相关度评分**: 10/10

#### 英文摘要

We present LidarCity, a novel approach for LiDAR generation that harnesses frontier LLMs to automatically construct procedural simulators. Existing approaches to LiDAR generation typically rely on end-to-end generative models, which require large training budgets, extensive tuning, and have unclear failure modes. In contrast, LidarCity uses LLM agents to tune a procedural generator, which then creates new scenes without any further LLM inference. Our approach mimics how humans build simulators: (1) real driving sequences are reconstructed as 3D scenes, (2) high-quality assets are extracted from these reconstructions, and (3) the procedural generator is automatically tuned for each region. To produce a LiDAR scan, we generate a static scene with the tuned procedural model, insert animated dynamic assets, and perform raycasting. We validate our results on the KITTI-360 and Waymo Open datasets and demonstrate that our approach achieves competitive results while being significantly faster at inference time and using less than 4% of the training data. Our source code and video visualizations are available at https://zyrianov.org/lidarcity.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1d31cf65-93

---

### 15. Perceptually Uniform Sliders for 3D Editing

- **ArXiv ID**: [2612.27192v1](https://arxiv.org/abs/2612.27192v1)
- **作者**: David Serrano-Lozano, Duygu Ceylan, Yannick Hold-Geoffroy, Iliyan Georgiev, Javier Vazquez-Corral...
- **发布时间**: 2026-12-17
- **分类**: cs.GR, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.27192v1](https://arxiv.org/pdf/2612.27192v1)
- **相关度评分**: 10/10

#### 英文摘要

Instruction-based methods let users edit 3D assets from a text prompt but return a single edited asset, leaving users no control over how strongly the instruction is applied. We present perceptually uniform sliders for 3D editing, a training-free method that turns a 3D asset and a text instruction into a continuous sequence of assets, where equal slider steps produce equal perceptual change. Our method has two parts. First, an image-guided editor builds the maximum-strength endpoint. We lift the edited render of the asset to 3D and merge with the input, so that only the regions touched by the edit are regenerated. Second, we recast 3D morphing as a slider rather than interpolation. Each intermediate asset is generated independently and anchored to both endpoints. Reproducing both endpoints exactly preserves object identity and removes jumps between adjacent steps. Because each intermediate asset is generated independently of its neighbors, stops can be placed at perceptually uniform intervals. We further introduce the first benchmark for continuous 3D editing, where our sliders show improved uniformity and monotonicity over existing methods, while achieving the highest edit fidelity among compared 3D editors. Finally, our sliders are composable, meaning several instructions can be combined, and can be easily ported to other 3D generators.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a8cc563c-1e

---
