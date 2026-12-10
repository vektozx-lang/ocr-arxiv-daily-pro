# OCR arXiv Daily Pro — 2026-12-10

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-09 09:10 - 2026-12-10 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f738e1ed-e2

---

## 📄 论文详情

### 1. CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement

- **ArXiv ID**: [2612.14922v1](https://arxiv.org/abs/2612.14922v1)
- **作者**: Tianyu Huang, Haowei Li, Kaikai Pang, Nannan Teng, Zhiwei Wang...
- **发布时间**: 2026-12-09
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.14922v1](https://arxiv.org/pdf/2612.14922v1)
- **相关度评分**: 10/10

#### 英文摘要

CzurDoc is a two-stage multitask, multimode system for document preprocessing, designed to assist downstream optical character recognition (OCR) and provide page images for reading and retention. DocPriorNet jointly predicts inverse UV coordinates, illumination, finger segmentation masks and image-level appearance classes from 512x512 inputs. A common coordinate transform aligns these priors with RGB sampled from the original image. CMUNet combines shared low-level processing, mode conditioning at all scales and sparse mixture-of-experts modules to support different rendering objectives. Task-specific teachers provide supervision; geometry and appearance teachers undergo pretraining and refinement with frozen quality proxies fitted to human-reviewed ordinal labels before their outputs are distilled to students. On Wild-OmniDocBench, using CzurDoc improves the overall scores of all tested OCR systems under the reported evaluation protocols. In particular, PaddleOCR-VL-1.8 with CzurDoc achieves an overall score of 91.81 under the OmniDocBench v1.5 evaluation protocol, ranking first among the publicly reported methods compared under this protocol. Internal PSNR and SSIM measure fidelity to teacher references, while selected RealDAE examples assess appearance qualitatively on unseen data. These complementary evaluations distinguish recognition benefits from rendering quality. This report describes the architecture, inference and training of the released Small model.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0ae7a160-c2

---

### 2. UniTabBank: A Large Scale Multi-Lingual, Multi-Layout, Multi-Type, Multi-Format Dataset for Table Detection

- **ArXiv ID**: [2612.14386v1](https://arxiv.org/abs/2612.14386v1)
- **作者**: Ajoy Mondal, Saumya Mundra, Avijit Dasgupta, C. V. Jawahar
- **发布时间**: 2026-12-09
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.14386v1](https://arxiv.org/pdf/2612.14386v1)
- **相关度评分**: 10/10

#### 英文摘要

Tables play a key role in conveying structured data across documents. Accurate table detection is crucial for downstream tasks such as structure recognition and information extraction. However, current datasets lack diversity in format, language, and layout, limiting their generalization to real-world scenarios. This underscores the need for well-annotated datasets that are multilingual, layout diverse, document agnostic, and format rich. To address these limitations, we introduce UniTabBank, a large-scale and diverse table detection dataset designed to reflect realistic use cases. UniTabBank is characterized by five key attributes: (i) Multi-Lingual: supporting 28 languages, including Arabic, English, and Hindi; (ii) Multi-Layout: encompassing both single-column and multi-column documents; (iii) Multi-Type: covering a wide range of document genres, such as annual reports, books, newspapers, and magazines; (iv) Multi-Format: comprising scanned documents, photographed pages, and PDFs; and (v) Scale and Annotation Quality: consisting of 55,443 document page images with 82,114 accurately annotated table instances, providing both scale and annotation precision. Additionally, we introduce UniTabDet, a YOLO-based model for table detection, which outperforms state-of-the-art methods on eight out of nine table detection benchmarks. Cross-benchmark evaluation highlights the strong generalization capability of UniTabBank compared to existing benchmarks. The dataset and models are publicly available.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: bb296503-8c

---

### 3. Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models

- **ArXiv ID**: [2612.14284v1](https://arxiv.org/abs/2612.14284v1)
- **作者**: Riddhiman Sherlekar
- **发布时间**: 2026-12-09
- **分类**: cs.AI, cs.CL, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.14284v1](https://arxiv.org/pdf/2612.14284v1)
- **相关度评分**: 10/10

#### 英文摘要

A document pipeline can save on inference by routing each PDF. If its text extracts cleanly, plain text extraction and a small language model (SLM) can handle it; if not, it goes to OCR, a vision-language model (VLM) or a larger model. The routing signal has to be computed before inference and cost little next to the inference it saves. A natural choice is how structurally complex a document looks. We test whether that signal predicts whether cheap text extraction will lose content. We build a five-tier rubric on which annotators judge, from the visible layout alone, how hard a document will be for automated extraction, and double-annotate 90 born-digital PDFs from five document families (weighted Cohen's kappa = 0.56 on a first independent pass). MSRI (Multimodal Structural Richness Index), a closed-form layout score computed with pdfplumber in a median 0.8 s per document on a CPU, reaches leave-one-out kappa = 0.38, statistically tied with XGBoost (0.33) and a raw layout-box count (0.37); a 3B zero-shot VLM scores 0.06 and runs about 280 times slower on a 139-page filing. In a pre-registered experiment we then measure how much text pdfplumber loses against a Docling reference checked on 30 sampled pages. Neither MSRI nor the human ratings predict it. Spearman's rho with 4-gram sequence loss is -0.22 for MSRI (95% CI -0.43 to -0.003; the upper bound reaches zero after a disclosed markup correction) and -0.06 for the human tiers. SEC 10-K filings, rated among the most complex, lose 2.5% to 7.4% of their word sequence; arXiv papers lose a median of 51%, mostly because on 32 of 47 the extractor drops the spaces between words, a failure found at every complexity tier. Since text lost at extraction never reaches the model, we argue that a router should choose the extraction path from a direct quality signal before it chooses between small and large language models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6c225c57-83

---

### 4. Multi-Reference Steering of Frozen Image Generators via Learned Feedback and Spatial Composition

- **ArXiv ID**: [2612.14843v1](https://arxiv.org/abs/2612.14843v1)
- **作者**: Mahdi Safari, Mostafa Shamsi, Zahed Rahmati
- **发布时间**: 2026-12-09
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.14843v1](https://arxiv.org/pdf/2612.14843v1)
- **相关度评分**: 10/10

#### 英文摘要

Reference photos let a user say exactly which objects should appear in a generated image, yet generators given several photos often drop an object or replace it with a generic look-alike. We steer a frozen flow-matching generator with the differences between its own predictions with and without each photo, and build two methods on this idea. Learned feedback uses a recurrent graph to strengthen often-missed photos early and respond to individual previews. Without layout instructions, a blind reviewer found all four training photos matched on 13/20 new seeds versus 2/20 without steering. The controller raises the mean match score of the worst-reproduced photo from 0.51 to 0.74. Across 29 requests, restarting low-scoring runs at step 20 raised human-rated successes from 19 to 27; early stopping would add 23% to the controller's backbone calls. Single-photo composition needs no training: no query sees multiple photos, subtracting two predictions with the same text isolates each photo's effect, and spatial masks place each effect in one scene. In a blind human evaluation it succeeds in seven of eight cases, against none for a published layout-aware composition method; on sixteen new photos it matches the unmodified model and always keeps the requested scene. With a short layout instruction, the unmodified model scores 0.931 and both methods 0.935, so learned feedback helps most without a layout. Our analysis writes the velocity of learned feedback exactly as the photos' separate effects plus a joint remainder and bounds how each correction spreads.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d9aa1a7f-25

---

### 5. What and How: A Content-Style Dual-View Framework for Machine-Revised Text Detection

- **ArXiv ID**: [2612.14875v1](https://arxiv.org/abs/2612.14875v1)
- **作者**: Zhe Luo, Di Wu, Xuezheng Liu, Chunyu Guo, Guocong Quan
- **发布时间**: 2026-12-09
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.14875v1](https://arxiv.org/pdf/2612.14875v1)
- **相关度评分**: 10/10

#### 英文摘要

The widespread adoption of large language models (LLM) has led to a proliferation of machine-revised text-such as polished, expanded, or rewritten text-across diverse domains, posing serious threats to information integrity and credibility. In response, a variety of detection methods have been developed to differentiate between human-written text (HWT) and machine-revised text (MRT). However, most existing methods predominantly rely on likelihood- or distribution-based statistical features to capture LLM fingerprints, resulting in detectors that are overly sensitive to surface vocabulary preferences and fluency patterns. Consequently, these models often degrade substantially under distribution shifts, particularly when transferred to new domains or tasks. To address this issue, we design a novel Content-Style Dual-view Framework (CSDF) that jointly leverages Content ("what is written") and Style ("how it is written"), enabling more accurate detection across diverse domains and tasks. The two views are naturally complementary: the content view extracts semantic features from the representation space, while the style view captures generation preferences from the distribution space. Specifically, (1) in the content view, we propose Hierarchical Content Modeling (HCM) and Content Preference Perception (CPP) to capture multi-granularity content features and characterize differences between HWT and MRT; (2) in the style view, we introduce Style Preference Learning (SPL) to capture style patterns from both HWT and MRT, which are then combined with content features to enable robust detection. We conduct experiments across four domains, eight model families, and four types of machine-operated texts. Using only 500 sample pairs and less than 10 minutes of training, CSDF achieves an average absolute improvement of 17.93 percentage points on texts modified by mainstream closed-source models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c6527981-6f

---

### 6. Sketch First, Details Later: Reliability-Guided Self-Supervised Cross-View Geo-Localization

- **ArXiv ID**: [2612.15437v1](https://arxiv.org/abs/2612.15437v1)
- **作者**: Hongrui Yin, Hongyang Zhang, Ziyi Wang, Man On Pun
- **发布时间**: 2026-12-10
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.15437v1](https://arxiv.org/pdf/2612.15437v1)
- **相关度评分**: 10/10

#### 英文摘要

Self-supervised cross-view geo-localization aims to learn cross-view representations without using paired training data. Existing synthesis-assisted methods leverage a synthetic view to initialize cross-view correspondence and further train on real images with self-supervised or semi-supervised approaches. However, the inconsistent reliability within synthetic views is overlooked. While the spatial layout of roads and buildings is relatively stable, local appearance is often distorted by synthesizer-induced artifacts. The direct use of synthetic views introduces noisy supervision, which biases the initial representation and reduces the quality of subsequent pair mining. To address this, we propose RSGeo, a reliability-guided self-supervised framework with two training stages. Firstly, Structure-Centric Training captures reliable coarse spatial structures in synthetic views, and discriminative and view-consistent regions in panoramas, providing structure-centric cross-view representations. Furthermore, Progressive Discriminant Learning gradually expands the panorama-satellite pair training set while alleviating noisy supervision from incorrect pairs, allowing the model to learn fine-grained discriminative features from real satellite images. Experiments on CVUSA and CVACT show that RSGeo outperforms existing self-supervised methods and demonstrates stronger generalization ability.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e1a01a1a-fa

---

### 7. What's in a Sign Token? Designing Motion Tokens for Multilingual Sign Language Generation

- **ArXiv ID**: [2612.15280v1](https://arxiv.org/abs/2612.15280v1)
- **作者**: Alexandre Symeonidis-Herzig, Ozge Mercanoglu Sincan, Richard Bowden
- **发布时间**: 2026-12-10
- **分类**: cs.CV, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.15280v1](https://arxiv.org/pdf/2612.15280v1)
- **相关度评分**: 10/10

#### 英文摘要

Token-based Sign Language Generation (SLG) translates text into discrete codes of 3D sign motion with a language model, so the tokens bound what it can sign. Detailed tokens keep the handshapes and facial expressions that carry meaning but are hard to predict from text, whereas coarse tokens are easy to predict but lose this detail. We argue that a good sign token is not the one that reconstructs motion best, but one a language model can predict from text. We present LaCRoS, whose tokens split into a coarse code, written by the language model and aligned with the words of the sentence, and two refining levels added by a small decoder. The alignment uses the input embeddings of the language model, so it needs no glosses or separate text encoder, and one model serves American, Chinese, and German Sign Language. With the same language model, 3D pose data, and back-translation models, LaCRoS outperforms prior tokenizers on How2Sign, CSL-Daily, and Phoenix-2014T, and participants of a user study judge its signing closer to the reference in 74% of comparisons. Ablations support our premise, as more refining levels improve reconstruction but lower generation. To our knowledge, we also present the first controlled scaling study of token-based SLG, where generation improves up to three billion parameters and pre-training on 1.55 million clips adds further gains.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 668b40ec-02

---

### 8. Cooperation Bench: Tools Are Easy, People Are Hard

- **ArXiv ID**: [2612.15271v1](https://arxiv.org/abs/2612.15271v1)
- **作者**: Razvan-Gabriel Dumitru, Tu Trinh, Edgar Arakelyan, Kelvin Luu, Rohit Agarwal...
- **发布时间**: 2026-12-10
- **分类**: cs.AI, cs.CL, cs.MA
- **PDF**: [https://arxiv.org/pdf/2612.15271v1](https://arxiv.org/pdf/2612.15271v1)
- **相关度评分**: 10/10

#### 英文摘要

An agent can get every tool call right and still fail the job. Large language model (LLM) agents are starting to take on office work for enterprises, such as reading mail, updating records, and drafting documents, yet existing benchmarks mostly grade whether an agent can handle its tools. This work is done with other people, and that is the hard part: asking the colleague who knows, waiting for the one who decides, and telling those who are affected. We introduce Cooperation Bench, a benchmark that grades these three things in tasks where an employee is away and leaves one request behind. The agent takes over the employee's accounts and has to finish the job with live colleagues who take a few minutes to reply and hold information the agent can learn only by asking. The workplace does not stand still, as the clock runs at real speed and new messages arrive while the agent works. Cooperation Bench has 75 tasks, 25 public and 50 private, set in one simulated property-management company with 11 office services and 287 tools. The work is long, with a median of 217 tool calls and up to 2,449 in runs that pass, and 5,557 in the longest run of all. We evaluate twenty-two models from twelve providers over three runs per task, and the best model solves only 38.7% of the tasks reliably. Models fail in three ways: they do not ask, they do not wait, and they do not tell. In 69 of the 75 tasks, not asking is the most common of the three. The two leading models score almost the same and fail differently, with Claude Fable 5.2 mostly not asking and GPT-6.2 Astra mostly not telling. We release the 25 public tasks on Hugging Face at https://huggingface.co/datasets/ScaleAI/cooperation-bench.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 89d944d9-18

---

### 9. OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs

- **ArXiv ID**: [2612.15217v1](https://arxiv.org/abs/2612.15217v1)
- **作者**: Gary Hahn, Samuel Hildebrand, Patience Yockey, Ethan Holland, Aaron Werth...
- **发布时间**: 2026-12-10
- **分类**: cs.LG, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.15217v1](https://arxiv.org/pdf/2612.15217v1)
- **相关度评分**: 10/10

#### 英文摘要

Before LLM-based agents can safely operate and configure operational technology (OT) devices, we need to measure their baseline knowledge about those devices from their training data alone. Existing benchmarks use closely related methodology or apply to a similar domain, but none of those reviewed combine closed-book recall of actionable OT device facts (settings, commands, point maps) with an oracle-RAG control condition. This study presents the OTKnow benchmark, consisting of 486 questions sourced from vendor and regulatory documentation across protective relays/meters, programmable logic controllers (PLCs), nuclear safety instrumentation and control, and drones. We ran the evaluation across eleven models, grouped into three tiers (small open-weight, mid, frontier), and under closed-book and oracle-RAG (the correct supporting passage supplied directly with each question) conditions. Closed-book accuracy for the best-performing models reaches 44-57% for all domains except PLC, which reaches 85%. The oracle-RAG condition improves accuracy, reaching 86-97% for every model overall. This shows that even small open-weight models can be competitive with frontier models when given the correct context. Because many OT environments are air-gapped and involve sensitive data, this finding supports small open-weight models that can be run locally as a practical option for OT agent deployments. However, the oracle-RAG results do not measure the accuracy of a particular retrieval implementation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0fed4c65-3d

---

### 10. H2RBoxGeo: Weakly Supervised Rotated Box Learning for Cross-View Object Geo-Localization

- **ArXiv ID**: [2612.15206v1](https://arxiv.org/abs/2612.15206v1)
- **作者**: Bo Lv, Le Wu, Xinwang Xiao, Guoqi Wang, Yingying Zhu
- **发布时间**: 2026-12-09
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.15206v1](https://arxiv.org/pdf/2612.15206v1)
- **相关度评分**: 10/10

#### 英文摘要

Cross-View Object Geo-Localization (CVOGL) aims to localize a query-specified target by establishing object-level correspondence between the query target and its corresponding instance in a geo-referenced reference image. Existing methods usually represent object locations with horizontal bounding boxes (HBBs). However, many objects in remote sensing images exhibit diverse geometric layouts, for which HBBs provide limited geometric representations and often fail to accurately capture object locations and spatial extents, thereby restricting localization precision. Furthermore, due to the high annotation cost of oriented bounding boxes (OBBs) and segmentation masks, existing CVOGL datasets and methods remain predominantly focused on HBB-based localization. To address this gap, we formulate HBB-to-OBB CVOGL, a weakly supervised localization task that aims to learn OBB representations across views using only HBB annotations. To facilitate research on this problem and support standardized evaluation, we construct the CVROGL dataset and establish a corresponding benchmark. We further propose H2RBoxGeo, a weakly supervised framework for learning OBB localization from HBB-only supervision. Extensive experiments on CVROGL show that, despite using only HBB annotations, H2RBoxGeo learns effective OBB representations and achieves state-of-the-art performance across most OBB localization metrics, demonstrating that accurate localization can be achieved under low-cost HBB supervision.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 721a38c4-25

---

### 11. AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction

- **ArXiv ID**: [2612.15179v1](https://arxiv.org/abs/2612.15179v1)
- **作者**: Haoxuan Li, Ziya Erkoç, Sebastian Schwarz, Lei Li, Angela Dai...
- **发布时间**: 2026-12-09
- **分类**: cs.CV, cs.GR
- **PDF**: [https://arxiv.org/pdf/2612.15179v1](https://arxiv.org/pdf/2612.15179v1)
- **相关度评分**: 10/10

#### 英文摘要

Vision-language model (VLM) agents have recently been applied to 3D reconstruction. Instead of a point cloud or a radiance field, they produce structured scenes of separate, editable objects, enabling applications in content creation, digital twins, simulation, and robotics. Existing evaluations use synthetic environments or isolated objects and assess only one or two aspects, typically the rendered appearance or the geometry error, whereas a usable reconstruction must also be correct in other aspects, such as objects and their arrangement. We introduce AgentReconArena, a comprehensive benchmark for agentic structured 3D reconstruction on real ScanNet++ captures. It scores five complementary aspects, covering geometry, object matching, layout, visual fidelity and physical stability, and complements the perceptual aspects with human and VLM studies. Using AgentReconArena, we study the two factors that shape reconstruction quality: the base VLM and the harness. We compare base models within the same default harness and decompose existing agentic 3D systems into reusable harness components that we evaluate individually and in combination. AgentReconArena clearly separates the base models and shows the strengths and weaknesses of each one across the five aspects. It also attributes harness gains to individual components, identifies the components that effectively improve the aspects they target, and finds that their combination improves every aspect over the default harness. By making five complementary aspects of structured reconstruction measurable and attributing progress to the base model or to individual harness components, AgentReconArena provides a foundation for understanding and advancing agentic 3D reconstruction.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 560700fa-8b

---

### 12. RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing

- **ArXiv ID**: [2612.15158v1](https://arxiv.org/abs/2612.15158v1)
- **作者**: Taiquan Chen, Chunshi Wang, Yawei Luo
- **发布时间**: 2026-12-09
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.15158v1](https://arxiv.org/pdf/2612.15158v1)
- **相关度评分**: 10/10

#### 英文摘要

Autoregressive video diffusion enables continuous generation with a fixed-size key-value (KV) cache, yet long rollouts still suffer from identity drift and quality degradation. Recent sink-based approaches retain opening frames as persistent anchors and remap their temporal positions within a sliding window. However, retaining these frames does not ensure that they are used. At the far end of the window they are attended far less than the frames near the current chunk, and moving them closer affects each temporal Rotary Position Embedding (RoPE) band differently. We introduce RePhase Forcing, a training-free framework for selective temporal rephasing. For a given cache layout, it automatically selects bands for rephasing from frame-wise attention responses, within a range set by the temporal scale of the cache. During denoising, it shifts the encoded sink positions closer to current queries only within these selected bands, strengthening long-range anchoring while preserving relative inter-frame spacing. Requiring no parameter updates or additional KV-cache budget, RePhase Forcing improves subject consistency across minute-long and multi-minute generation while maintaining competitive motion dynamics, and achieves the highest VBench-Long Total score among training-free methods on Self Forcing. Applied without modification to Causal Forcing and LongLive, it brings consistent gains on both. Project page: https://ubinaroy.tech/RePhase-Forcing/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9914732f-8c

---

### 13. MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing

- **ArXiv ID**: [2612.15402v1](https://arxiv.org/abs/2612.15402v1)
- **作者**: Ruoxi Liu, Philipp Koehn
- **发布时间**: 2026-12-10
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.15402v1](https://arxiv.org/pdf/2612.15402v1)
- **相关度评分**: 10/10

#### 英文摘要

Cross-lingual representation alignment aims to improve large language model (LLM) performance in low-resource languages by encoding semantically equivalent inputs similarly across languages. This approach is motivated by the observed correlation between performance gaps relative to English and differences in middle-layer representations. Common alignment objectives, such as distance-based and contrastive losses, reward complete match between the representations of parallel sentences without explicitly distinguishing task-relevant differences from language identity. In a controlled steering experiment where we decompose cross-lingual representation differences into language and performance components, we find that steering along the full representation difference not only erodes output-language identity, but also yields smaller performance gains compared to steering along the estimated performance component. In practice, obtaining such a language agnostic alignment signal through decomposition is difficult, and often relies on the assumption that language-specific information can be separated from task-relevant content by a fixed linear transformation. We instead ask if we can *learn* the alignment signal directly through *probing*. We propose MAPP (Multilingual Alignment through Performance-gap Probing), which trains nonlinear probes on multilingual parallel middle-layer representations using machine translation performance gaps as supervision, then uses their scores in new domains to guide LLM alignment. Across three tasks, MAPP yields larger performance gains than the distance-based and contrastive alignment baselines while preserving output-language identity.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 37250e6e-be

---

### 14. HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs

- **ArXiv ID**: [2612.15368v1](https://arxiv.org/abs/2612.15368v1)
- **作者**: Lin Yao
- **发布时间**: 2026-12-10
- **分类**: cs.CL, cs.LO
- **PDF**: [https://arxiv.org/pdf/2612.15368v1](https://arxiv.org/pdf/2612.15368v1)
- **相关度评分**: 10/10

#### 英文摘要

Newly open-sourced research-level Lean 4 formalizations from Google DeepMind, OpenAI, Anthropic, and Teorth move neural theorem proving beyond self-contained competition problems, yet raw repositories remain unstratified, partially tainted by unfinished proofs, and flattened into isolated files. We introduce HyperLean, a unified multi-corpus Lean 4 AND-OR proof hypergraph, stratified dataset index, and hypergraph-guided training framework spanning 72 repository builds (17.24M declarations and 164.3M proof-premise records). We construct frozen whole-paper splits (train, val, test, and live-audited open_conjectures) with full provenance, domain, hop-depth, difficulty, and uniform sorry/axiom taint tags, releasing both a strictly leak-free training graph and a complete research graph. Over this hypergraph, we study controlled topological dependency-cone supervised fine-tuning on Qwen3-8B under a four-stage canonical Lean 4 kernel and declaration-signature verification gate, demonstrating substantial multi-hop composition gains over flat supervision without degrading bare no-premise proving, alongside a leak-free interactive hypergraph tool interface for active lemma extraction.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1a7c2245-df

---

### 15. StreamJIT: Duplex inference for Timely Proactive Video Interaction

- **ArXiv ID**: [2612.15490v1](https://arxiv.org/abs/2612.15490v1)
- **作者**: Xuyi Yang, Xiaohan Wang, Wenhao Zhang, Chenlong Wang, Ziyu Xu...
- **发布时间**: 2026-12-10
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.15490v1](https://arxiv.org/pdf/2612.15490v1)
- **相关度评分**: 10/10

#### 英文摘要

Proactive streaming video interaction requires systems to continuously execute monitoring requests and respond promptly when target events occur. Existing methods leave answer generation on the post-trigger critical path, while event coverage alone does not establish whether notification timing and frequency satisfy the monitoring request. To address these limitations, we propose StreamJIT (Just-in-Time), which decouples answer preparation from notification delivery to enable low-latency responses and accurate proactive notifications. Its duplex architecture advances perception and candidate answer generation in parallel on shared visual features, moving part of answer computation before triggering while maintaining continuous observation. A temporal notification module learns when to deliver these candidates through request-level sequence supervision, treating valid notification times for each event as alternatives while jointly constraining event coverage, response timing, and notification counts. We further introduce JIT-Respond and request fulfillment rate (RFR) to evaluate complete request fulfillment across single-occurrence, recurring-event, and no-event monitoring scenarios. On JIT-Respond, StreamJIT achieves an RFR of 38.96%, compared with 15.58% for its Qwen3-VL-4B-Instruct backbone baseline. This work highlights the effectiveness of duplex architecture for streaming video models, paving the way for future bounded-memory streaming systems.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 5e482e95-01

---
