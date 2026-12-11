# OCR arXiv Daily Pro — 2026-12-11

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-10 09:10 - 2026-12-11 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 68da134d-5c

---

## 📄 论文详情

### 1. WordPin: Putting Words Back on the Page for VLM-Based Document OCR

- **ArXiv ID**: [2612.16237v1](https://arxiv.org/abs/2612.16237v1)
- **作者**: Jaeyeon Kang, Kibeom Hong
- **发布时间**: 2026-12-10
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.16237v1](https://arxiv.org/pdf/2612.16237v1)
- **相关度评分**: 10/10

#### 英文摘要

VLM-based OCR systems transcribe documents into clean, layout-aware text, but the resulting transcript is unanchored, as word locations are discarded during generation. Many uses of a transcript, including verification, redaction, and evidence highlighting, require the position of every word on the page. We formulate the recovery of these positions as text-as-query grounding, in which each transcript word serves as a query that localizes its own box. The central difficulty of this formulation is repetition, as a document repeats many words and identical words share both their text and their glyphs, so their scores are nearly tied. We present WordPin, a single VLM-agnostic model that grounds a whole page in one forward pass and breaks these ties by exploiting each word's surrounding context at three widening scopes. Local context lets each query absorb its transcript neighbors, a page-adjacency walk (PAW) propagates placements between neighboring words along a learned reading-order map, and a training-free adjacency-guided assignment (AGA) settles each remaining duplicate by preferring one-to-one assignments in which consecutive words land on adjacent boxes. Across five document domains, WordPin attains 98.2% word accuracy, remains within half a point of that on repeated words, and grounds a page 320x faster than prompting the VLM directly.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e990182f-41

---

### 2. Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter

- **ArXiv ID**: [2612.16433v1](https://arxiv.org/abs/2612.16433v1)
- **作者**: Jiaxuan Luo, Xiangxi Shi, Yingxin Jia, Wenqi Zheng, Yuanyuan Tan...
- **发布时间**: 2026-12-10
- **分类**: cs.CV, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.16433v1](https://arxiv.org/pdf/2612.16433v1)
- **相关度评分**: 10/10

#### 英文摘要

Public graphical user interface (GUI) agent benchmarks almost never test pixel memory, remembering how a visual item looked once off screen, so scores cannot tell when costly screenshots beat text. A task tests pixel memory only when a visual item cannot be reopened and no text recorded at the time suffices. Auditing 5,152 tasks across 14 benchmarks, we find that every visual item outside MemU-Bench can be reopened; even within MemU-Bench, none of its five unrecoverable visual tasks keeps a pixel advantage over frontier task-blind captions. Still, a published screenshot memory (DualMem) beats captions on AndroTMem. We show this gain reflects trajectory context rather than item pixels, with annotated earlier screens adding nothing over nearby steps. By contrast, on our paired suite of unrecoverable visual items, drawn or photographed, screenshots far outscore optical character recognition (OCR) and unrelated screens, and DualMem's retrieved screenshots overtake captions on visual items. Task-blind captions fail on subtle differences unless frontier models list measurable attributes, and once the source screen shows 12 products, even detailed frontier captions costing more tokens than the screenshot trail it by about 20 points for frontier and open readers alike. The lead over OCR holds for live agents in an Android emulator. Testing pixel memory requires unrecoverable visual items on realistically dense screens, revealed as relevant only off screen, with OCR, attribute-listing caption, and neighbour controls.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 07279eb0-d9

---

### 3. DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection

- **ArXiv ID**: [2612.17277v1](https://arxiv.org/abs/2612.17277v1)
- **作者**: Qianqi Yan, Richard Y. Chen, Chi Zhang, Daniel Cociorva, Xin Eric Wang
- **发布时间**: 2026-12-11
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.17277v1](https://arxiv.org/pdf/2612.17277v1)
- **相关度评分**: 10/10

#### 英文摘要

Generative AI has turned document forgery from a craft into a commodity: an amount, a date or a name can be rewritten in the page's own font while every other pixel stays untouched. We argue that measuring forensics in the generative era requires twins: a forged page that differs from a genuine page only by the edits. We present DocTwin, a paired and factorized dataset and evaluation framework built on this principle with 32k/3.7k/7.6k train/val/test samples. DocTwin spans six public corpora of receipts, invoices, multilingual forms and technical documents and three attack scopes, from one spliced field through coupled, semantically consistent edits to a whole regenerated page. One unified evaluation harness asks state-of-the-art vision detectors, general MLLMs and forensics-tuned MLLMs the same questions on the same items: whether the page was altered and which field was, so the two model families can be compared directly on detection and localization. Across twelve zero-shot models, generative document forgery is unsolved: vision detectors are near chance at the page level, and the strongest MLLM flags one genuine page in three. Training on DocTwin lifts both families. A compact vision detector trained on it reaches 0.87 AUC against 0.77 for the best zero-shot model Claude Opus 5, at a fifth of its false-alarm rate (6% against 33%); fine-tuning on the same pages lifts Qwen3-VL-8B from 41% to 75% localization accuracy, above every zero-shot MLLM. As training data, DocTwin carries further than an existing generative training set: at equal size, a detector trained on DocTwin transfers to AIForge-Doc, an outside dataset forged with two unseen generators, while one trained on AIForge-Doc's own training split is at chance on DocTwin.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3d231db8-fd

---

### 4. RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration

- **ArXiv ID**: [2612.17201v1](https://arxiv.org/abs/2612.17201v1)
- **作者**: Huiguo He, Ruixiang Ji, Jiantao Zhang, Cheng Da, Changqian Yu...
- **发布时间**: 2026-12-11
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.17201v1](https://arxiv.org/pdf/2612.17201v1)
- **相关度评分**: 10/10

#### 英文摘要

Color historical document restoration aims to recover legible content while preserving the original appearance of aged manuscripts. Progress faces two obstacles. On the data side, paired clean and degraded images do not exist, and rule-based synthesis cannot reproduce the diverse color degradations of real documents. On the model side, existing methods fail to exploit the radical-level structure of complex Chinese characters, so their restorations often lack fidelity. To this end, we present RealHDR, a framework that uses AIGC models to synthesize realistic degradations for color historical document restoration. On the data side, AIGC-based Realistic Degradation Synthesis (AIGC-RDS) adds diverse degradations, removes unreliable edits by quality screening, and restores intact-region consistency by damage-preserving color correction, yielding RealDeg-11K with 11,046 training pairs and a 1,000-pair synthetic test set. For the model side, a Radical-Aware Diffusion Transformer (RA-DiT) jointly models degraded-document context, target content, and character structure as in-context visual conditions. Since radical features are character-level and position-agnostic, a Spatially Aligned Radical Encoder (SARE) anchors each IDS-supervised feature to its target-character center, grounding it in the restoration region. We further curate RealHDR-Bench, a real-world benchmark of 340 genuinely damaged crops whose target characters are verified through historical literature. AIGC-RDS reduces FID by 47.7% over rule-based synthesis, and experiments on synthetic and real-world data show that RealHDR sets a new state of the art. Code and dataset resources are available at https://github.com/hehuiguo/RealHDR.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e62ecc91-67

---

### 5. DR-Detect: Distributionally Robust Optimization for Machine-Generated Text Detection

- **ArXiv ID**: [2612.16010v1](https://arxiv.org/abs/2612.16010v1)
- **作者**: Zhe Luo, Di Wu, Xuezheng Liu, Miao Hu, Guocong Quan
- **发布时间**: 2026-12-10
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.16010v1](https://arxiv.org/pdf/2612.16010v1)
- **相关度评分**: 10/10

#### 英文摘要

The growing use of large language models to create social media content highlights the need for machine-generated text detectors that remain effective across varying distributions. However, existing training-based detectors often struggle to generalize beyond their training distribution, with substantial performance drops under distribution shift. To address this limitation, we propose DR-Detect, a detection method based on Constrained Distributionally Robust Optimization (CDRO). CDRO models the worst-case risks for human-written and machine-generated text within separate KL uncertainty sets to formulate a constrained robust risk minimization objective. We optimize this objective by combining KL-constrained inner maximization with primal--dual updates to improve generalization and robustness under distribution shift. To evaluate generalization under such shifts, we construct M3GT-Bench, which spans four languages, six domains, and eight model families, with generation, polishing, and rewriting tasks evaluated across five text-length settings and four types of attack. Experiments on M3GT-Bench demonstrate improved generalization across diverse distribution shifts, with DR-Detect achieving an absolute improvement of 14.3% in average TPR@5% over the strongest baseline.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 18d81995-d0

---

### 6. SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering

- **ArXiv ID**: [2612.17180v1](https://arxiv.org/abs/2612.17180v1)
- **作者**: Naixuan Huang, Huihui Fang, Ziyuan Yang, Si Yong Yeo, Zhiqi Shen
- **发布时间**: 2026-12-11
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.17180v1](https://arxiv.org/pdf/2612.17180v1)
- **相关度评分**: 10/10

#### 英文摘要

Surgical scene understanding is essential for training junior surgeons and supporting decision-making in surgical robotics. Advances in multimodal large language models (MLLMs) have driven the development of surgical video question answering (VQA). However, existing methods typically map a video-question pair directly to an answer through a single black-box forward pass, leaving visual evidence selection, evidence auditing, and reasoning hidden within opaque internal representations. Post-hoc explanations may expose plausible evidence after prediction, but they neither verify whether a correct answer is grounded in faithful evidence nor allow audited evidence to guide answer generation. To address this problem, we propose SEAL (Surgical Evidence Auditing pipeLine), an explicit evidence-bottleneck pipeline that decomposes the video-to-answer process into three auditable stages. First, we transform the original visual representations of surgical video clips into structured semantic evidence and task-specialized feature groups. Next, a question-aware evidence auditing module audits this evidence at both the semantic and feature levels, assessing the relevance, reliability, and feature utility of each piece of evidence for the current question and generating an inspectable structure cue. Finally, the VLM generates answers under the joint guidance of the visual clip and the audited structure cue. The structure cue is produced before the answer and directly participates in answer generation. Experiments on CataractVQA and PSI-AVA show that SEAL consistently improves overall performance, outperforming the strongest fine-tuned baselines by up to 7.74 percentage points in Overall Accuracy and 11.48 percentage points in Overall F1, while remaining effective across different answer models and input modalities, demonstrating its applicability to different surgical datasets and question taxonomies.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 73ccac50-01

---

### 7. Mitigating Numerical Hallucinations in LVLMs via Counting-Sensitive Visual Enhancement

- **ArXiv ID**: [2612.16722v1](https://arxiv.org/abs/2612.16722v1)
- **作者**: Yaying Chen, Kelu Yao, Zhenxin Qin, Junxiao Xue, Chenghui Lv...
- **发布时间**: 2026-12-10
- **分类**: cs.CV, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.16722v1](https://arxiv.org/pdf/2612.16722v1)
- **相关度评分**: 10/10

#### 英文摘要

Large Vision-Language Models (LVLMs) rely on visual counting across many vision-language tasks, such as chart understanding, geometric reasoning, and multi-step visual reasoning. However, LVLMs still suffer from numerical hallucinations, generating quantities that are inconsistent with the visual input. Existing studies have primarily focused on mitigating object hallucinations, but they cannot effectively address the more complex numerical hallucinations that require quantity aggregation beyond object recognition. In this work, our attention analysis suggests that visual counting is not reducible to object recognition, but requires quantity aggregation from count-relevant visual evidence in middle-to-late layers. Motivated by this finding, we propose a training-free framework that identifies count-relevant image regions and enhances the LVLM's attention toward them. Specifically, we define the Counting-Relevant Sensitive (CRS) score with SAM-derived instance masks to identify attention heads most sensitive to counting cues, thereby localizing key counting evidence. We further introduce Counting-Sensitive Visual Enhancement (CSVE) to enhance the LVLM's attention to these regions during inference. Experiments across counting benchmarks and LVLM architectures show that CSVE can improve counting accuracy without additional training.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d4127b2e-1f

---

### 8. RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries

- **ArXiv ID**: [2612.17004v1](https://arxiv.org/abs/2612.17004v1)
- **作者**: Lin Wang, YiJun Jiang, JunYe Chen, Yan Mo, YeYu Su...
- **发布时间**: 2026-12-11
- **分类**: cs.AI, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.17004v1](https://arxiv.org/pdf/2612.17004v1)
- **相关度评分**: 10/10

#### 英文摘要

A language-model agent that plays a real-time game can make two kinds of mistakes. It can choose a bad action, or it can believe that an action happened when the game actually did something else. Cross-episode learning makes the second kind worse, because a rule distilled from misattributed outcomes carries the error into every later episode. We present RSIGames-Play, an open-source framework that connects games through two-function adapters, grounds every action claim in a receipt from the game, and learns rules across episodes only from receipt-backed, paired evidence. Its receipt-grounded execution (RGE) contract stamps each snapshot with a session, a revision, and an expiry, re-checks each intent at the execution boundary, persists it before dispatch, releases it only on a matching terminal receipt, and keeps ambiguous outcomes as unknown. A learning interface accepts a proposal only if it cites completed receipts and pre-declares a two-arm comparison, and it returns supported, refuted, or unknown. We examine the evidence at a pinned commit. In the real-time boss game CAIRNFALL, a learner starting from empty knowledge wrote a 17-rule controller that won 28 of 30 sealed-seed games (Wilson 95% interval [0.79, 0.98]), and all three SHA-256 commitments match. An archive of 62 episodes (1,050 native steps) replays exactly. A receipt-derived rule predicts lava deaths on 53 unseen seeds with no false positives, but its first paired test in play stays at ceiling, because the adapter already gives the agent the same information. After the pinned commit, GPT-6.2 Sol played 15.16 hours of GTA VI story mode through the same contract without human intervention, reported here as an unranked showcase. We grade every claim by reproducibility level, from artifact hashes through native replay to live re-execution.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 61383738-48

---

### 9. Code as Pixels: Language Model Programs for Better Image Diffusion

- **ArXiv ID**: [2612.17346v1](https://arxiv.org/abs/2612.17346v1)
- **作者**: Hongyang Du, Yunfei Xie, Cheng Wan, Xiaoyan Cong, Shihang Gui...
- **发布时间**: 2026-12-11
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.17346v1](https://arxiv.org/pdf/2612.17346v1)
- **相关度评分**: 10/10

#### 英文摘要

Traditional computer graphics separates building a scene's layout and geometry from rendering it into pixels. By contrast, diffusion and flow-matching models dominate image generation and editing, yet struggle with text, layout, and structure. Natural language prompts cannot specify exact glyphs, counts, or spatial coordinates. Prior work steers generation in latent space via inversion, velocity editing, or attention manipulation, yet entangled latent representations remain hard to control. We argue that precise control belongs instead in explicit pixel space, and introduce Code as Pixels, a training-free framework that guides image diffusion with language model programs. At an intermediate step, we decode the one-step clean latent estimate for a coding agent to inspect and edit pixels, then re-encode and denoise only the modified region. In single-round text-to-image generation, Code as Pixels sets open-source state of the art on six of seven benchmarks, surpassing Qwen-Image and Nano-Banana-Pro overall. Within three refinement rounds, it enables frozen text-to-image models to perform single-turn and drift-free multi-turn editing without fine-tuning, surpassing Nano-Banana-2 and GPT-Image-2. Scaling test-time compute further lifts frozen MiniMax-H3-Image past proprietary Nano-Banana-3. Code as Pixels thus pairs deterministic code for precise control with diffusion for realistic generation and editing.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d24d06da-b6

---

### 10. Finding and Reading the Right Evidence: Choquet Fusion and Question-Gated Evidence Spotlighting for Domain-Specific Question Answering

- **ArXiv ID**: [2612.17191v1](https://arxiv.org/abs/2612.17191v1)
- **作者**: Nasser Alkhulaifi
- **发布时间**: 2026-12-11
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.17191v1](https://arxiv.org/pdf/2612.17191v1)
- **相关度评分**: 10/10

#### 英文摘要

We describe our solution to the IEEE CIS challenge on domain-specific question answering, where every team uses the same 32-billion-parameter language model on one GPU within one hour. Once retrieval placed the deciding passage in the context, the remaining errors were judgement errors: confusing look-alike papers, answering from the gist instead of the sentence that answers, and slipping in arithmetic. We address them with three inspectable mechanisms: a Choquet integral that fuses the model's own relevance judgement with a hybrid lexical-dense score and a document prior; a question-type gate that repeats the six evidence sentences closest to an explanatory question just before it; and a deterministic verifier that recomputes recognised arithmetic expressions in the answer. Changes were adopted only under decision rules written before their outputs were read, in blind tests on held-out questions. The spotlight increased correct answers from 14 to 16 out of 25 in-sample organiser questions and from 55 to 59 out of 69 held-out explanatory questions (one-sided exact sign test, $p=0.21$). A retrieval-only ablation found that Choquet fusion and its additive counterpart achieved the same top-one and top-five retrieval counts, so we claim interpretability, not accuracy, for its non-additive form. We also report six rejected variants.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 59bafc0c-66

---

### 11. INSIGHTS: a High-Density, Multi-Metropolitan-Scale Aerial LiDAR Dataset for Transportation Digital Twins

- **ArXiv ID**: [2612.17098v1](https://arxiv.org/abs/2612.17098v1)
- **作者**: Jeffrey Liu, James Kuczynski, Richard Gervin, Emma McDaniel, John Aldridge
- **发布时间**: 2026-12-11
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.17098v1](https://arxiv.org/pdf/2612.17098v1)
- **相关度评分**: 10/10

#### 英文摘要

High-density airborne LiDAR can support transportation digital twins by providing detailed three-dimensional measurements of road networks, pedestrian infrastructure, bridges, rail corridors, roadside assets, terrain, vegetation, and the surrounding built environment. We present $\textbf{INSIGHTS}$, the $\textbf{In}$frastructure $\textbf{S}$ystems $\textbf{I}$nsights through $\textbf{G}$eospatial-sensing for $\textbf{H}$olistic $\textbf{T}$ransportation $\textbf{S}$olutions dataset, a high-density airborne LiDAR resource developed by MIT Lincoln Laboratory and sponsored by the U.S. Department of Transportation Advanced Research Projects Agency - Infrastructure (ARPA-I). INSIGHTS covers approximately $1.6 \times 10^3~\text{km}^2$ across the Salt Lake City and Denver metropolitan regions and surrounding transportation corridors, with more than 140 billion points across 82,429 tiles. The release includes three complementary products: processed LiDAR point clouds with SpatioTemporal Asset Catalog (STAC) and GeoParquet indexes, GIS-derived surface labels for mapped transportation surfaces, and a 1.08$\text{km}^2$ manually annotated semantic segmentation subset with transportation-oriented surface and roadside infrastructure classes. These products support geospatial analysis, weakly supervised learning, semantic segmentation, and transportation digital twin workflows. The LiDAR corpus is research-grade: local geometry is millimetric, but documented georegistration, inter-sortie consistency and noise limitations require user-side assessment.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f7896d4e-ce

---

### 12. FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation

- **ArXiv ID**: [2612.16979v1](https://arxiv.org/abs/2612.16979v1)
- **作者**: Siyu Yan, Yifan Chang, Jie Zhang, Shuaiqi Cheng, Jieying Li...
- **发布时间**: 2026-12-10
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.16979v1](https://arxiv.org/pdf/2612.16979v1)
- **相关度评分**: 10/10

#### 英文摘要

Scientific figures should accurately convey concepts, equations, data, and their relationships in a form that readers can understand and authors can revise. Constructing such figures requires choosing how to draw each component and revising it while keeping the surrounding layout and relationships coherent. Common generate-then-reconstruct pipelines produce whole-figure raster drafts with text-to-image models before recovering editable objects, making scientific detail and cross-stage consistency difficult to preserve. We introduce FigArchitect, a harness in which a general-purpose multimodal model constructs and revises a persistent graphical scene. A hierarchical contract links scientific requirements to regions, components, and relationships. Using the current scene, rendered previews, and runtime diagnostics, the model selects native drawing, Python charts, or optional asset tools and decides whether to patch objects or rebuild components. The scene directly yields a native editable figure without whole-image generation or raster-to-vector reconstruction. We complement benchmark scores with publication-form and readability assessments to identify practical barriers to paper use. With Qwen3.8 Flash, FigArchitect improves Overall scores over direct SVG generation by 11.7% and 14.1% on CraftBench and FigureBench. It also outperforms the flagship Codex--Astra agent on both benchmarks while cutting estimated API cost by approximately 93%, from \$1.852 to \$0.121 per figure. DeepSeek also improves over direct generation. In a blinded study of 120 tasks, three reviewers give FigArchitect the best mean rank among six systems. These results show how state-dependent tool use and rendered feedback enable low-cost multimodal models to construct high-quality, editable scientific figures.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: fb901402-9b

---

### 13. Combinatorial grammar without lexical conservation in the Voynich codex

- **ArXiv ID**: [2612.17262v1](https://arxiv.org/abs/2612.17262v1)
- **作者**: Per E. Kummervold
- **发布时间**: 2026-12-11
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.17262v1](https://arxiv.org/pdf/2612.17262v1)
- **相关度评分**: 10/10

#### 英文摘要

The early-fifteenth-century Voynich manuscript (Yale University, Beinecke MS 408) contains roughly 38,000 words written in an undeciphered script across botanical, astronomical, anatomical and recipe folios. Although five scribal hands and two statistical dialects have been distinguished, computational analyses remain divided because word-frequency scaling and character entropies resemble natural language whereas decipherments fail. Here, an analysis of a locked single-codex partition leaving 125 of 226 indexed pages (55.3%) unopened shows that the script reduces to eleven functional sign classes governed by a shared two-dimensional transition graph, yet its scribes systematically overwrite the remaining word-distinguishing slots to satisfy physical page layout. Unsupervised distributional clustering retains 91.9% of within-word spelling predictability at eleven classes (88.1% blind test), and a 24-link planar topology accounts for 98.3% of recurring vocabulary on unseen validation pages (97.8% blind test), unifying all five scribes along one routing gradient (P = 2.2 x 10^-9). Across page-top headroom, wrapped right margins (38.5-fold enrichment versus 0.97-fold across 108,836 medieval Latin manuscript words), vertically alternating left margins and pre-drawn illustration outlines, scribes alter or truncate load-bearing word positions without contextual recoverability, and word-boundary memory resets across every line break in all five hands. These findings indicate rule-governed visual composition rather than conservation of an encoded linguistic text.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9c27c3c2-96

---

### 14. Axiom@mReDDIT2026: A Cost-Sensitive Learning Approach to Multilingual Regret Detection and Domain Identification

- **ArXiv ID**: [2612.17253v1](https://arxiv.org/abs/2612.17253v1)
- **作者**: Md. Ajwad Hossain
- **发布时间**: 2026-12-11
- **分类**: cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.17253v1](https://arxiv.org/pdf/2612.17253v1)
- **相关度评分**: 10/10

#### 英文摘要

This paper describes the Axiom team's system submission for Task 3 - mReDDIT at the HASOC 2026 shared task. We model the problem as two decoupled sequence classification tasks utilizing language-specific foundational encoders: XLM-RoBERTa for English and MuRIL for Tulu. To address the severe class imbalance inherent in the dataset, where instances of ``No Regret'' heavily outnumber ``Action'' and ``Inaction'', we introduce a cost-sensitive learning approach via a dynamically weighted Cross-Entropy loss function. Furthermore, we concatenate post titles with body texts to maximize contextual signals within our sequence windows. Our proposed methodology achieved highly competitive results, securing a 3rd place overall finish on the English track with a Regret Macro F1 of 0.8335, alongside a 7th place overall finish on the Tulu track (Regret Macro F1: 0.5591). Finally, we provide a token-level error analysis to highlight the linguistic boundaries where the model struggles to differentiate between high-arousal negative emotion and actual regret. Code is available on \href{https://github.com/Ajwad07/mReddit2026_Axiom}{GitHub}.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: bc81e3f9-96

---

### 15. MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search

- **ArXiv ID**: [2612.17347v1](https://arxiv.org/abs/2612.17347v1)
- **作者**: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel...
- **发布时间**: 2026-12-11
- **分类**: cs.CV, cs.AI, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.17347v1](https://arxiv.org/pdf/2612.17347v1)
- **相关度评分**: 10/10

#### 英文摘要

Multimodal large language models (MLLMs) are now capable of leveraging external search tools for visual question answering. However, existing multimodal deep research systems still exhibit shallow multimodal reasoning. Current benchmarks typically rely on a single image, after which retrieval and reasoning proceed largely in the textual domain. Likewise, most data generation pipelines remain text-centric, using images primarily as retrieval cues rather than integral components of reasoning. This setup fails to capture challenges such as cross-image evidence aggregation, visual disambiguation, and reasoning over distributed visual context. To quantify these limitations, we introduce MI-MMSearch, a benchmark of 339 questions spanning 1-image, 2-image, and 3-image settings. Our tasks require joint reasoning over interconnected visual and textual evidence distributed across multiple images and external knowledge sources, preventing reliance on single-image or text-only shortcuts. The evaluations of state-of-the-art multimodal search agents on our benchmark reveals significant performance degradation as image cardinality increases, exposing failures in cross-image grounding, planning, and multimodal tool use. These findings highlight the need for deeper integration of visual evidence in future MLLM-based research agents.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7b4be8f6-00

---
