# OCR arXiv Daily Pro — 2026-12-31

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-30 09:10 - 2026-12-31 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1f89d6d0-40

---

## 📄 论文详情

### 1. FinixDoc 2.0: Reliable Parsing and Evidence-Grounded Understanding of Financial Documents

- **ArXiv ID**: [2612.47992v1](https://arxiv.org/abs/2612.47992v1)
- **作者**: Guoliang Xu, Pengyue Lu, Zhuoran Zhao, Yunfei Du, Hang Wang...
- **发布时间**: 2026-12-30
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.47992v1](https://arxiv.org/pdf/2612.47992v1)
- **相关度评分**: 10/10

#### 英文摘要

Misreading content or mismatching evidence in financial documents---where numbers and clauses carry strict business meanings---can distort analytical conclusions. Effective processing must therefore faithfully preserve the original content and structure while grounding downstream judgments and calculations in traceable source evidence. We propose FinixDoc 2.0, which combines the document parsing model FinixDoc-VL with Agentic FinixDoc, an agent execution framework for complex financial document understanding, balancing reliable parsing with evidence-grounded comprehension. In version 2.0, FinixDoc-VL strengthens post-training and targets repetitive generation in full-page transcription. On FinixDocBench, the 0.8B-parameter FinixDoc-VL achieves an overall score of 86.57 (out of 100), ranking first among the compared models. For inference performance, we apply a speculative decoding strategy for acceleration, achieving a 3.54$\times$ speedup over autoregressive decoding. To enhance hard-case training and speed up model iteration, offline case evaluation and online parser are organized into a recursive self-improvement pipeline that trades tokens for accuracy, enabling co-evolution between online and offline stages. In addition, built upon FinixDoc-VL's transcription outputs, Agentic FinixDoc links every cited passage and numerical value used in calculations to its location in the source document, and verifies citations upon answer submission so that both conclusions and computation steps are auditable and traceable. We release a complex financial document benchmark covering ultra-long insurance policy terms and massive cash-value tables. Compared with other general-purpose agent architectures, Agentic FinixDoc balances answer accuracy and evidence completeness on this benchmark.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6cf0f398-ae

---

### 2. OCR Without Neural Nets

- **ArXiv ID**: [2612.47867v1](https://arxiv.org/abs/2612.47867v1)
- **作者**: Xingsong Ye, Yanglin Huang, Pinxuan Chen, Yuanjie Chen, Zhixian Li...
- **发布时间**: 2026-12-30
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.47867v1](https://arxiv.org/pdf/2612.47867v1)
- **相关度评分**: 10/10

#### 英文摘要

Deep learning has transformed optical character recognition (OCR), yet much of the process by which a machine reads remains hidden inside a black box. OCR Without Neural Nets is an ambitious experiment in making the entire act of reading open to inspection. We return to classical image processing to explore how far we can take a simple visual intuition. The shapes of characters and the spaces between them provide clues to both what we are reading and where one character ends and the next begins. With fonts as its only training data, our reader outperforms Tesseract on 16 of 35 tasks across three public benchmarks, while Tesseract leads overall. The value of an explicit model extends beyond its accuracy. We can trace a transcription back to the image and test competing explanations for an error. We release the full implementation and a browser demo so that anyone can study how the system works and build on it.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: b47b606b-62

---

### 3. PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction

- **ArXiv ID**: [2612.48894v1](https://arxiv.org/abs/2612.48894v1)
- **作者**: Tangtangfang Fang
- **发布时间**: 2026-12-31
- **分类**: cs.CV, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.48894v1](https://arxiv.org/pdf/2612.48894v1)
- **相关度评分**: 10/10

#### 英文摘要

Structured reconstruction of born-digital scientific documents requires semantic judgment over reading order, tables, equations, and citations, even though most target content already resides in the source. Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup. We study a model-agnostic output interface that separates these responsibilities: the model expresses decisions over provenance-scoped handles (referencing source lines, inspected table grids, host-compiled expressions, and revision-bound citation candidates), while a deterministic host runtime materializes and verifies the document. We instantiate this interface in PaperGlass on scientific PDFs targeting self-contained, reflowable HTML, where real-browser inspection directly verifies rendered mathematics, link navigation, and narrow-viewport layout. With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion. Both backends reach zero-false-positive citation F1 (98.2% and 97.9%), 100% cross-page join F1, table TEDS above 96%, and zero page-level horizontal overflow across all tested viewports. In a controlled formula serialization study, switching from direct MathML to host-compiled LaTeX cuts mean output tokens per session by 61.4% on Qwen4-35B-A3B and 66.1% on Qwen3.8 Flash Next. Code and evaluation artifacts are available at https://github.com/xiaoran007/PaperGlass.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: dd5f1603-07

---

### 4. SLTC: A Provenance-Labelled Corpus of Sri Lankan Tamil and an Analysis of Variety Bias in Tamil Web Data

- **ArXiv ID**: [2612.48813v1](https://arxiv.org/abs/2612.48813v1)
- **作者**: Luxshan Thavarasa, Krishnakumar Lainitha, Sivasuthan Sukumar, Piratheepan Mathivathanan, Jubeerathan Thevakumar
- **发布时间**: 2026-12-31
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.48813v1](https://arxiv.org/pdf/2612.48813v1)
- **相关度评分**: 10/10

#### 英文摘要

Tamil is an official language in Sri Lanka, Singapore and Tamil Nadu, India, but most Tamil resources are built from Indian text, and large corpora give both Sri Lankan and Indian Tamil one language code. We call this the Indian-Tamil default. To measure it, we present SLTC, a corpus of Sri Lankan Tamil with 295.9M words from 119 sources. It covers regional, community and Sri Lankan Tamil diaspora news, and parliamentary, official, religious and heritage text, and records each document's source. We report three findings. First, Sri Lankan and diaspora sites supply 9-12% of Tamil words in three multilingual web corpora (FineWeb2, HPLT v2, GlotCC), close to Sri Lanka's speaker share, yet none labels this text. Second, quality filters, which discard text that a reference language model finds unusual, remove Sri Lankan news 3.0-5.6 times as often as Indian news when we re-implement them with 4-gram reference models. Third, in news writing the two varieties differ modestly overall. The difference is near-categorical for most words that name shared referents, such as police and hospital, and in four families of conventions: loan spelling, word-initial vowels, formal vocabulary and grammatical markers. A classifier separates the varieties on unseen outlets after names, institutions and these words are masked (macro-F1 0.97), although a topic effect is not ruled out. We release our corpus, SLTC, with a tokenizer, a spell checker and a word completer trained on it.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6f0d9f6d-c9

---

### 5. BVV-TKN: Corpus-Free Synthesis of Specialized Multilingual BPE Tokenizers

- **ArXiv ID**: [2612.48750v1](https://arxiv.org/abs/2612.48750v1)
- **作者**: Andrey Bochkov
- **发布时间**: 2026-12-31
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.48750v1](https://arxiv.org/pdf/2612.48750v1)
- **相关度评分**: 10/10

#### 英文摘要

Published language model tokenizers encode structural information acquired during large-scale vocabulary construction. We investigate whether this information can be reused to synthesize multilingual byte-level Byte Pair Encoding (BPE) tokenizers without access to the original training corpora or additional frequency-based tokenizer training. We analyze 19 published tokenizer artifacts representing 13 distinct canonical byte vocabularies. Their union contains 591,902 unique byte sequences, whereas only 37,405 occur in every examined vocabulary. We show that vocabulary aggregation can eliminate intermediate sequences required for binary byte-level construction and evaluate a deterministic UTF-8 prerequisite recovery procedure. We introduce BVV-ASM, a budget-constrained synthesis method combining normalized cross-tokenizer rank evidence, event-driven dependency scheduling, and optional script-balanced vocabulary allocation. A specialized tokenizer containing 130,816 ordinary entries achieves 4.678 macro bytes per token on held-out Russian, English, and Chinese Wikipedia documents, compared with 4.505 for the strongest evaluated source tokenizer. This corresponds to a 3.68\% reduction in normalized token cost. Relative to unbalanced synthesis, specialization reduces target-language token cost by 7.95\% while increasing cost by 2.08\% across forty additional languages. We additionally construct an executable 581,816-entry BPE tokenizer from a recovered inventory of 585,741 entries, realizing 99.33\% of its candidate vocabulary. On the primary test set, ordered BPE exceeds the exact same-vocabulary minimum token count by 1.20\%. These results demonstrate the feasibility of reusing published tokenizer structure for specialized vocabulary synthesis.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a311bed6-35

---

### 6. Infographics as a Visual Language: Learning through Context and Reconstruction

- **ArXiv ID**: [2612.48212v1](https://arxiv.org/abs/2612.48212v1)
- **作者**: Jinrui Yang, Xueqing Deng, Yuanze Lin, Zhuohao Li, Steve Yves...
- **发布时间**: 2026-12-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.48212v1](https://arxiv.org/pdf/2612.48212v1)
- **相关度评分**: 10/10

#### 英文摘要

Advances in multimodal models have improved chart understanding and image generation, yet it remains unclear how well these models capture the relationships that make an infographic meaningful. Infographics communicate through a visual language in which numerical values, text, and graphical elements complement and constrain one another. We introduce CoReL (Contextual Reconstruction Learning), a data construction and pretraining recipe for learning infographic visual language through contextual reconstruction. CoReL organizes learning around three complementary tasks---Numerical Reasoning, Numerical Rendering, and Contextual Synthesis---that connect numerical meaning, visual expression, and contextual compatibility. We build InfoContext, a training corpus of 1.7M images containing 49M annotated regions, including 27M numerical-text bounding boxes and 22M graphical bounding boxes. We introduce InfoContext-Bench, a human-annotated benchmark spanning the three tasks. Both resources will be made publicly available. We apply CoReL to an existing unified understanding-and-generation model through element-masked reconstruction and evaluate its performance across the three tasks. This objective requires the model to comprehensively capture the visual context, particularly the relationships among the visible visual components, the text, and the masked region. Experiments reveal substantial limitations in existing public models, whereas our model consistently achieves stronger performance across all three tasks. Beyond element reconstruction, numerical-reasoning pretraining with CoReL further improves downstream chart question answering on both BAGEL and Qwen, with consistent gains across benchmarks. These results establish contextual reconstruction as an effective framework for learning infographic visual language, with benefits extending from element completion to reasoning across chart elements.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8d99a7fb-a9

---

### 7. The Plankton Imaging Format (PIF): A Common Format, Library and Toolkit for Harmonizing Image Data across Instruments and Deployments

- **ArXiv ID**: [2612.49013v1](https://arxiv.org/abs/2612.49013v1)
- **作者**: Ankita Vaswani, Christina Hübers, Simon-Martin Schröder, Joelle Habib, Ole Johannsen...
- **发布时间**: 2026-12-31
- **分类**: cs.CV, cs.DB
- **PDF**: [https://arxiv.org/pdf/2612.49013v1](https://arxiv.org/pdf/2612.49013v1)
- **相关度评分**: 10/10

#### 英文摘要

To investigate plankton and particle dynamics in terms of species diversity, ecosystem health, and carbon fluxes, a variety of in situ imaging systems and benchtop instruments have been developed and deployed worldwide, with billions of images generated to date. However, each device generates data with its own format and metadata information, hindering integrative global mapping and monitoring efforts. To overcome this bottleneck, we propose the Plankton Imaging Format, PIF. PIF comprises a metadata schema that meets the demands of marine and freshwater biodiversity- and biogeochemistry analyses, along with a physical file format that allows scalable processing on high performance computing systems. To facilitate the adoption of PIF, we ship it with a thoroughly documented, comprehensive harmonization library, piflib. We invite the community to engage and jointly develop it further towards broad consensus and streamlined integrative analyses, including comprehensive global mapping and monitoring.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d158612b-19

---

### 8. PAMPA: Photos And Multilingual Polygon Annotations

- **ArXiv ID**: [2612.48898v1](https://arxiv.org/abs/2612.48898v1)
- **作者**: Noé Y. Flandre, Ananthu Aniraj, Roberto Interdonato, Hugo Riffaud de Turckheim, Sara Beery...
- **发布时间**: 2026-12-31
- **分类**: cs.CV, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.48898v1](https://arxiv.org/pdf/2612.48898v1)
- **相关度评分**: 10/10

#### 英文摘要

Vision-language models (VLMs) are gaining traction across many computer vision applications, including remote sensing (RS). However, most existing geocoded text datasets used for RS-VLMs stem from either captions of very high resolution imagery or land cover maps, limiting their vocabulary and geographic coverage. We introduce PAMPA, an open, multilingual release of 118M geolocated texts describing the Earth's surface. Its first component is a corpus of 99.9M sentences in 88 languages tied to 2.60M OpenStreetMap polygons, drawn from websites, Wikipedia and Wikivoyage articles along with mappers' descriptions. All sentences carry two land-use relevance labels from two small language models, chosen on a human-annotated benchmark, together with an English translation when not already in English and an embedding when the sentence is relevant for land use. Its second component describes 8.9M geotagged photos from eight online platforms through 17.8M captions from two vision-language models, along with their embeddings. On a spatially held-out set, text predicts EUNIS habitats and ESA WorldCover classes better than baselines that ignore the text in most settings considered. We also find that sentences labeled as relevant for land use carry more signal than others while translating text barely impacts performance. PAMPA is designed as a training dataset for geospatial VLMs with a broader open vocabulary and geographic coverage than existing datasets.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f32719c1-f4

---

### 9. Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse Representations

- **ArXiv ID**: [2612.48794v1](https://arxiv.org/abs/2612.48794v1)
- **作者**: Tz-Huan Hsu, Jimmy Lin
- **发布时间**: 2026-12-31
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.48794v1](https://arxiv.org/pdf/2612.48794v1)
- **相关度评分**: 10/10

#### 英文摘要

Visual document retrieval is dominated by dense retrievers that map textual queries and page images into a shared embedding space for semantic matching. While learned sparse retrievers may offer greater search efficiency and require less storage than their dense counterparts, a substantial gap in one-shot retrieval effectiveness remains. Motivated by prior findings that more capable agents can narrow the effectiveness gap between lexical and dense retrieval in textual agentic search, we ask: Is learned sparse retrieval with inverted indexes sufficient for agentic search over visual documents? We extend Piika, a BM25-based search agent for text, to retrieve page images from an inverted index of learned sparse representations and to crop them for fine-grained inspection. We show that Piika with GPT-6.1-Terra and V-SPLADE-Efficient is competitive with strong one-shot dense baselines on ViDoRe v1 and surpasses them on the more challenging ViDoRe v2 and out-of-distribution query sets. Piika achieves its largest gains over one-shot V-SPLADE-Efficient on sets containing non-English queries, where the effectiveness gap between sparse and dense retrieval is widest. Overall, our results suggest that learned sparse retrieval with inverted indexes is sufficient for effective agentic search over visual documents.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a27da687-08

---

### 10. Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory

- **ArXiv ID**: [2612.48768v1](https://arxiv.org/abs/2612.48768v1)
- **作者**: Konstantinos Sarantinos, Gregory Sarantinos
- **发布时间**: 2026-12-31
- **分类**: cs.LG, cs.CL, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.48768v1](https://arxiv.org/pdf/2612.48768v1)
- **相关度评分**: 10/10

#### 英文摘要

Language models keep their weights fixed after pretraining and cannot absorb new documents on their own. Continued fine-tuning and weight editing risk overwriting earlier skills and leave traces after deletion, and standard retrieval systems store readable text beside large dense indexes and external rerankers. Here we separate query routing and native reranking from payload storage to test how much performance comes from neural weights and how much comes from the surrounding index. Simeron Recall pairs Haar-rotated spherical codes, keyed lexical Bloom filters and frozen-model reranking with two interchangeable stores, an authenticated compressed vault and a phase-locked binary weight bank. Within linear weight superposition, Bussgang sign quantization lets wider binary weights outperform higher-precision banks at every fixed byte budget. Evaluated on SQuAD, Wikipedia, six official BEIR benchmarks, long-context retrieval and a million stored facts, the two backends expose a sharp storage boundary. Replacing the binary bank with the compressed vault preserves retrieval and question-answering accuracy in a much smaller file, while outperforming weighted SQLite full-text stores on four open embedders in both accuracy and same-CPU server latency with zero plaintext leaks. Prompt-bucketed reranking runs faster than gigabyte cross-encoders on compiled GPUs, though generic relevance prompts hurt counter-argument retrieval on ArguAna. Default bucketed writes and CPU scans remain slower than unencrypted single-row updates and larger graph indexes, and reranking dips slightly on an older seven-billion model.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: b366e599-b6

---

### 11. Dutch ModernBERT: Pretraining, Design Ablations, and Text-and-Data-Mining Opt-Out Filtering

- **ArXiv ID**: [2612.48583v1](https://arxiv.org/abs/2612.48583v1)
- **作者**: Yeb Havinga
- **发布时间**: 2026-12-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.48583v1](https://arxiv.org/pdf/2612.48583v1)
- **相关度评分**: 10/10

#### 英文摘要

We present dmbert, four 1,024-token Dutch ModernBERT encoders (230M and 317M parameters) pretrained from scratch in JAX/Flax for ~162B tokens on either Dutch CulturaX or an opt-out-filtered Dutch FineWeb-2 subset that excludes domains with machine-readable text-and-data-mining (TDM) reservations and redacts personal-data patterns. Pre-registered 230M ablations show that a minimal recipe---15% single-token masking, a two-pass warmup-stable-decay schedule, and float32 attention logits with a $10^{-4}$ masked-token z-loss for bfloat16 stability---matches or outperforms more complex span-denoiser mixtures, multi-head denoisers, low-masking cooldowns, instruction-masked decay phases, and corpus rehydration on downstream fine-tuning. At 230M parameters, training on opt-out-filtered FineWeb-2 rather than CulturaX lowers NLI, QA, and NER scores by 1.7--3.0 points (roughly half from corpus choice and half from opt-out filtering); scaling on the exact same filtered corpus to 317M recovers nearly the entire gap, yielding an openly accessible Dutch encoder with no measurable training-document memorization.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6111eb72-43

---

### 12. Self-Supervised Variational Diffusion with Temporal Tucker Modeling for Hyperspectral Image Restoration

- **ArXiv ID**: [2612.48503v1](https://arxiv.org/abs/2612.48503v1)
- **作者**: Li Pang, Suyuan Liu, Deyu Meng, Xiangyong Cao
- **发布时间**: 2026-12-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.48503v1](https://arxiv.org/pdf/2612.48503v1)
- **相关度评分**: 10/10

#### 英文摘要

Hyperspectral image (HSI) restoration aims to recover spatial structures and spectrally faithful signatures from measurements affected by noise, missing observations, and spatial degradation. Existing supervised methods often generalize poorly across sensors and corruption distributions, while model-based approaches rely heavily on manually designed priors with limited expressive ability. Diffusion-based HSI restoration provides a promising alternative, but existing methods remain limited in modeling complex hyperspectral corruption and in fully exploiting the regularization imposed by diffusion sampling and HSI-specific priors. To address these limitations, we propose VITTA, a self-supervised variational diffusion framework with temporal Tucker modeling for HSI restoration. Specifically, VITTA couples a likelihood step and a prior step within the reverse diffusion process. In the likelihood step, a two-factor probabilistic model characterizes complex HSI corruption, and the inferred non-Gaussian uncertainty is projected into Gaussian observation channels to provide reliability-aware measurement conditioning. Complementarily, the prior step employs a Temporal Tucker Prior Module to estimate the clean endpoint under joint spatial, spectral, and reverse-step regularization. The resulting likelihood and prior information are then integrated through reliability-guided conditional diffusion sampling to progressively restore the HSI. Theoretically, we establish moment-preserving approximation guarantees and recursive error bounds, verifying the feasibility of the proposed progressive recovery process. Extensive experiments demonstrate that our proposed method outperforms state-of-the-art methods on various tasks including HSI denoising, band completion and pansharpening. Code is available at https://github.com/LiPang/VITTA

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3fb3a8c5-8c

---

### 13. "No Errors Found": Review Verdicts Shift the Threshold at Which Large Language Models Flag Medical Errors

- **ArXiv ID**: [2612.48673v1](https://arxiv.org/abs/2612.48673v1)
- **作者**: Nahid Hossain, Md Faisal Kabir
- **发布时间**: 2026-12-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.48673v1](https://arxiv.org/pdf/2612.48673v1)
- **相关度评分**: 10/10

#### 英文摘要

Large language models (LLMs) are proposed as a second check for errors in clinical notes, and health systems that keep patient data on site need open-weight models. Benchmarks omit the author, signature and review status that accompany a note in deployment. In a controlled experiment, only an uninformative metadata header varied; text, task and model were fixed. Signal detection theory separated discrimination (telling erroneous from correct text) from the criterion (readiness to flag), and a factorial design separated verdict from reviewer. Across 19 open-weight configurations, 4,182 examination-derived texts and 2.55 million responses, approval made all 16 responsive configurations less willing to flag errors; suspected-error headers did the opposite. In 11 of 16, approval changed more decisions than identical reruns, which changed up to 15% even under greedy decoding. In the 10 discriminating configurations, approval raised the criterion by 0.18 (95% confidence interval 0.13 to 0.24) with discrimination statistically equivalent, and "no errors found" lowered sensitivity by 4.6 percentage points. Balanced accuracy rose slightly, so accuracy-based evaluation would reward the shift. The verdict, not the signature, drove it in free text, Fast Healthcare Interoperability Resources (FHIR), JavaScript Object Notation (JSON) and Health Level Seven (HL7) version 2 alike, even when attributed to software. Two obvious fixes fell short: the system message offered no isolation, and an ignore instruction removed only 42% of the approval shift. Shown a prior verdict, a detector is least vigilant where an error already passed one check, so upstream review verdicts should be withheld from it.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: cf4620b6-ee

---

### 14. AnthroVLA: Towards Human-Like Whole-Body Intelligence

- **ArXiv ID**: [2612.49157v1](https://arxiv.org/abs/2612.49157v1)
- **作者**: Xuchuan Chen, Zekun Qi, Yintianrun Zhang, Ruixi Yu, Dairu Liu...
- **发布时间**: 2026-12-31
- **分类**: cs.RO, cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.49157v1](https://arxiv.org/pdf/2612.49157v1)
- **相关度评分**: 10/10

#### 英文摘要

Humanoid loco-manipulation systems have steadily improved in task success, yet on real robots their motion often remains jerky, pauses between action chunks, and deviates from the planned trajectory during locomotion. Humans, in contrast, show whole-body intelligence (WBI): spatially, they coordinate the whole body to accomplish a task, and temporally, they move smoothly and continuously. We present AnthroVLA, a humanoid loco-manipulation system aimed at human-like WBI. Since a task constrains the body only through hand-object contact and foot placement, its high-level policy, System 1 (S1), predicts only the poses of the wrists and ankles and is pretrained on about 50,000 hours of egocentric human video. Its whole-body tracker, System 0 (S0), is trained once on over 4,000 hours of human motion and generates human-like motion for the rest of the body. Because a walking robot predicts each action chunk in a body frame that keeps moving while the chunk is executed and continued, anchored real-time chunking (A-RTC) executes each chunk in the frame in which it was predicted and transitions to the next without pausing. We show that this requires localization to be consistent between training and deployment, not accurate, so that leg odometry suffices. On a Unitree G1, AnthroVLA completes four loco-manipulation tasks, learned from 200 robot and 1,000 human demonstrations each, with a mean success rate of 82.5% and chains all four in one episode. Its motion is smoother than human teleoperation of the same robot, and A-RTC transitions between chunks as smoothly as within them, whereas common execution schemes jump about ten times more in simulation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c4540f69-09

---

### 15. Weight-Space 3D Object Localization on Real-World NeRFs

- **ArXiv ID**: [2612.49149v1](https://arxiv.org/abs/2612.49149v1)
- **作者**: Azeez Abdikarim, Simon Matern, Olaf Hellwich
- **发布时间**: 2026-12-31
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.49149v1](https://arxiv.org/pdf/2612.49149v1)
- **相关度评分**: 10/10

#### 英文摘要

We extend weight-space learning to 3D object localization in real-world scenes. We focus on a triplane-based NeRF (Tri-MipRF) because it trains quickly, reconstructs scenes with high quality, and stores axis-aligned feature planes (mipmaps) that preserve spatial locality. Adapted image-based encoders can use these mipmaps to predict 3D bounding boxes directly from the weights of the implicit neural representation. To study this at scale, we fit 12,491 Tri-MipRF models to real-world Objectron scenes. Our best supervised weight-space reader encodes each feature plane with a separate ImageNet-initialized ResNet-50, concatenates the three embeddings with a class "query", and predicts the box with a single head. Across three seeds it reaches $0.301\pm0.002$ mean 3D IoU on 2,514 test scenes, with 60.2% of predictions above 0.25 IoU and 14.4% above 0.50. We compare this direct readout with two ways of using the fitted field itself. Render-and-detect runs MediaPipe, the image-based 3D detector released with Objectron, on 2 to 32 rendered views. On the 1,288 test scenes in the four supported categories, our reader takes 11.5 ms per scene. At four views, render-and-detect achieves higher mean 3D IoU (0.351 versus 0.301) but takes 450 ms, 39 times as long as reading the planes. At 32 views it takes about 3 s. At every view budget we test, our reader places more boxes above 0.25 IoU than render-and-detect, though fewer above 0.50. Query-and-detect instead samples the field's density on a dense grid and trains a PointNet to localize the object from those points. Our reader beats PointNet on every accuracy metric at a similar speed. The field's MLP weights also support localization, although adding an MLP reader to a shared plane encoder yields little change in mean IoU. These results quantify the tradeoff between fast localization from stored feature planes and tighter boxes from rendered views.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: b15291e9-8e

---
