# OCR arXiv Daily Pro — 2026-12-09

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-08 09:10 - 2026-12-09 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4e6e7aca-85

---

## 📄 论文详情

### 1. Stockmark-OCR: Failure-Driven Render-as-Annotation Synthesis with Verifiable Preference and Policy Optimization for Complex Japanese Documents

- **ArXiv ID**: [2612.12515v1](https://arxiv.org/abs/2612.12515v1)
- **作者**: Shi Chen, Hayato Aida, Makoto Morinaga, Kosuke Arima
- **发布时间**: 2026-12-08
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.12515v1](https://arxiv.org/pdf/2612.12515v1)
- **相关度评分**: 10/10

#### 英文摘要

We present Stockmark-OCR, a 0.8B-parameter end-to-end structured OCR model for complex Japanese documents. Mixed vertical and horizontal writing, non-local reading orders induced by multi-column layouts and two-page spreads, a very large mixed character set, and handwriting make Japanese documents a weak spot of existing document parsing models. We address this with two methods. The first is failure-driven render-as-annotation synthesis: a data engine describes pages as code and renders them, so that block classes, bounding boxes, reading order, and text are all taken directly from the rendering process. This natively covers vertical typesetting, tate-chu-yoko, warichu, furigana, two-page spreads, and synthetic handwriting; what to synthesize is decided by the model's failure patterns, and a difficulty grading supports curriculum learning on about 600K synthetic pages. The second is verifiable preference and policy optimization: using the text layer of born-digital PDFs as a verifiable reference, which removes the need for human transcription of real pages, we first perform Verifiable Preference Optimization with DPO on on-policy preference data, correcting the model's greedy decoding path with its own good samples, and then Verifiable Policy Optimization with DAPO, optimizing online a composite verifiable reward that explicitly encodes typical failures of Japanese documents such as missed text, text swallowed into figures, local repetition, and spread-order errors. Stockmark-OCR achieves an Overall score of 93.58 and a text edit distance of 0.0579 on OmniDocBench-JASyn, both the best among all compared models. It obtains the lowest CER (0.0628) on the real vertical-document benchmark VJRODa, and a 1-CER of 0.8849 on JaWildText handwriting OCR, the highest among end-to-end document parsing models with up to 3B parameters.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: bc29e183-b7

---

### 2. HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration

- **ArXiv ID**: [2612.12446v1](https://arxiv.org/abs/2612.12446v1)
- **作者**: Zhiming Hu, Angela Ye, Ran Zhang, Tristan Ty Aumentado-Armstrong, Samrudhdhi B. Rangrej...
- **发布时间**: 2026-12-08
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.12446v1](https://arxiv.org/pdf/2612.12446v1)
- **相关度评分**: 10/10

#### 英文摘要

Diffusion-based image restoration models produce visually compelling results but systematically hallucinate text, generating characters that appear sharp and legible yet are factually incorrect. As text fidelity emerges as a key requirement for real-world image restoration, this failure mode poses a fundamental barrier to wide deployments of diffusion-based models: a model that replaces degraded-but-faithful text with sharp-but-wrong text misleads users and erodes trust. Recent text-aware models mitigate this by feeding text extracted from intermediate outputs or low-resolution (LR) images into the prompt, but they provide no mechanism to detect or correct the hallucinations that still commonly arise. In this work, we present a systematic study on how to improve text restoration during denoising, demonstrating that standard global conditioning alone is inadequate and that optical character recognition (OCR) confidence scores reliably predict word-level correctness. Grounded in these findings, we propose HalluciText, a training-free framework consisting of two complementary interventions: (i) Confidence-Weighted Classifier-Free Guidance (CW-CFG), which concentrates guidance energy on text regions weighted by OCR confidence to improve text recall; and (ii) VLM-Guided Test-Time Guidance (V-TTG), which leverages a vision-language model (VLM) to identify hallucinated regions and corrects them towards a faithful reference, improving text precision. Both operate solely on the noise prediction or latent representation, making them agnostic to the diffusion backbone and text spotting model. We demonstrate the effectiveness of HalluciText on state-of-the-art (SOTA) text-aware models, achieving up to 4.42 points of improvement in end-to-end text recognition F1 on several datasets without degrading image quality.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 684e9d4c-de

---

### 3. Securing LLM-Based Resume Parsing Systems from Adversarial Document Threats

- **ArXiv ID**: [2612.13226v1](https://arxiv.org/abs/2612.13226v1)
- **作者**: Sai Yashwant, Siddhartha Jain, Shreyash Gupta, Aswin Samayapurathan, Shubham
- **发布时间**: 2026-12-08
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.13226v1](https://arxiv.org/pdf/2612.13226v1)
- **相关度评分**: 10/10

#### 英文摘要

Resume parsing systems increasingly combine local text extraction, optical character recognition (OCR), vision models, and large language models (LLMs) to transform heterogeneous documents into structured candidate profiles. This capability creates an untrusted-document boundary: an uploaded resume can contain instructions directed at an LLM, machine-readable text concealed from human reviewers, Unicode and encoding evasions, multilingual adversarial content, or sensitive personal data. We present SECURERESUME, a finalized multi-layer architecture that places container validation, hidden-content analysis, normalized prompt-injection screening, language-aware controls, personally identifiable information (PII) redaction, and post-extraction guardrails around the generative model. The system accepts PDF, Word, text, rich-text, and image inputs; supports native-text, OCR, and vision routing; and defines security policies for 14 languages. On 120 prompt-injected and 67 clean resumes, the final evaluation reports 85.83% injection recall, 100% precision, a 14.17% false-negative rate, and a 0% false-positive rate. Hidden-content blocking reaches 69.39% for camouflaged text and 86.84% for small-font text, while PII recall is 100% for email, 99.53% for phone numbers, and 98.68% for LinkedIn identifiers. In the 161-document field-accuracy evaluation, the security gate passes 157 resumes and blocks four: two with detected hidden keywords and two false-positive alarms. The security-enabled configuration achieves 87.64% field accuracy, 92.08% precision, and a 7.52% hallucination rate, compared with 87.45%, 91.18%, and 8.45%, respectively, with controls disabled. The results demonstrate that representation-aware, defense-in-depth controls can materially reduce adversarial-document risk while retaining high structured-extraction precision.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: abf9a5ee-5e

---

### 4. IntentSum: User Intent Summarization from GUI Trajectories with Lightweight Text Models

- **ArXiv ID**: [2612.13160v1](https://arxiv.org/abs/2612.13160v1)
- **作者**: Yirui Zhan, Ji Deng, Jun Gao
- **发布时间**: 2026-12-08
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.13160v1](https://arxiv.org/pdf/2612.13160v1)
- **相关度评分**: 10/10

#### 英文摘要

Summarizing user intent from historical GUI interactions is a key capability for building personalized user memory, enabling applications such as proactive recommendation and personalized assistance. But existing approaches often rely on computationally expensive multimodal models. Yet, many GUI trajectories contain useful intent cues in textual UI elements, while user actions help identify the most relevant information. Thus we introduce \textbf{IntentSum}, which combines local optical character recognition (OCR) with a small text encoder--decoder to infer the goal fully offline. Its action-guided OCR differencing records newly visible or updated text after an interaction on the same page. With only 247M parameters, FLAN-T5-base (247M) achieves an average relative BiFact F1 improvement of 4.1\% over larger baselines. End-to-end inference takes 1.014 seconds per trajectory on a single RTX A6000, making IntentSum 2.5$\times$ faster than the 7B baseline. The source code is available at: https://github.com/marlcplhra/IntentSum.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 355ed69a-38

---

### 5. Ambient Scribing as a Contrast Agent for Clinical Documentation

- **ArXiv ID**: [2612.13360v1](https://arxiv.org/abs/2612.13360v1)
- **作者**: Naren Akash, Ratna Kumar Natta, Shriti Raj, Mohit Jain, Gaurav Mojasia...
- **发布时间**: 2026-12-08
- **分类**: cs.HC, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.13360v1](https://arxiv.org/pdf/2612.13360v1)
- **相关度评分**: 10/10

#### 英文摘要

AI ambient scribes transcribe the conversation between physician and patient and generate a clinical note from it. Most studies of these systems come from the United States and Europe and focus on the generated note. We investigate how an ambient scribe becomes part of the clinical documentation process in a setting with high patient volumes, multilingual and code-mixed consultations, and partly handwritten records, conditions found in many hospitals in the Global South. We developed an ambient scribe supporting eleven Indian languages and deployed it for eighteen weeks in outpatient departments of two tertiary hospitals in India, where 134 physicians recorded 8,818 consultations. We analysed usage logs and interviewed fifteen physicians, examining their accounts thematically and through an inventory of the changes they made to their practice. Like a contrast agent in medical imaging, the scribe made visible parts of the documentation process that are otherwise hard to see. Because it captured only what was said aloud, it showed how much of the note came from other sources, including silent examinations, assistants, and records that patients carried. The scribe automated one part of this process, and physicians redistributed the remaining work across people and channels. It also added work of its own, such as waiting for, checking and restructuring the draft, and the meaning of code-mixed statements could change between the conversation and the note. Physicians changed what they said aloud, when they recorded and which consultations they used the scribe for, and many of those we interviewed narrowed their use or stopped. We discuss implications for designing and evaluating ambient scribes as one part of the documentation process, including support for sources beyond the conversation, visible provenance for each statement, and evaluations that account for the work the system adds.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 09510ee8-16

---

### 6. YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video

- **ArXiv ID**: [2612.13112v1](https://arxiv.org/abs/2612.13112v1)
- **作者**: Tiago Caldeira, Majid Khonji, Jorge Dias, Pedro U. Lima
- **发布时间**: 2026-12-08
- **分类**: cs.AI, cs.RO
- **PDF**: [https://arxiv.org/pdf/2612.13112v1](https://arxiv.org/pdf/2612.13112v1)
- **相关度评分**: 10/10

#### 英文摘要

Open road maps often lack the attributes that drivers and route planners rely on, such as the speed limit, or carry values that are out of date. A wrong limit misleads the speed warning of a navigation app and the free-flow travel time of an autonomous vehicle's planner alike. We present YoJo (You Only Jev Once), a low-cost and simple method that verifies and corrects these attributes from driving video with Jev, a typed decision model: it is asked a fixed set of questions with declared options and returns a probability for every option, so one call per frame answers every question. It needs a camera, a phone GPS and no training: adapting it to a new city means editing a list of questions. OCR acts as a second reader of signs, and a cascade uses the confidence to accept a reading, pass it to OCR or return unknown. Each reading is placed on an OpenStreetMap way, and where a confident reading, OCR and the driven speed agree against the map, the method proposes a correction that a person confirms before the map is edited. On four own drives in Abu Dhabi, by day and night, all 33 readings of speed-limit signs above 0.6 confidence are correct against hand labels, no other sign is read as a limit above 0.9, and above 0.9 confidence the reading agrees with an independent OCR reader on 23 of 24 readable signs. The comparison with the map found wrong speed limits on three drives, among them a street signed 80\,km/h that the map tagged 60, and a person confirmed each before a correction was proposed. Two public driving videos serve as an additional check. The API fees of the model are 0.00014\,USD per frame. The code and the map data are public, and the own drives will be released with them to reproduce every result.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c5e58708-63

---

### 7. Homework in the Wild: Revealing the Perception-Reasoning Imbalance in Multimodal Foundation Models

- **ArXiv ID**: [2612.13392v1](https://arxiv.org/abs/2612.13392v1)
- **作者**: Fan Gao, Yahui Liu, Zhaoxing Zhang, Jiyang Qi, Jiahui Yang...
- **发布时间**: 2026-12-08
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.13392v1](https://arxiv.org/pdf/2612.13392v1)
- **相关度评分**: 10/10

#### 英文摘要

Recent multimodal large language models (MLLMs) can solve Olympiad-level reasoning problems from clean images yet struggle to read basic symbols and spatial relations in human-legible photographs. We term this mismatch between advanced reasoning and fragile visual perception the Perception-Reasoning Imbalance. To investigate this imbalance, we introduce Homework in the Wild (HIW-100), a benchmark comprising 100 homework problem groups that pair naturally captured student photographs with corresponding digital versions. Across 15 frontier MLLMs, accuracy drops by 21.0-60.0 percentage points on photographs, with a mean drop of 33.9 points. Extended reasoning, using token budgets up to 96K or provider-specific maximum reasoning settings, does not close this gap: the best observed wild-image accuracy is 69.0%, and some models regress by up to 13.0 points. Error analysis identifies perceptual errors in 87.8% of 288 audited clean-correct/wild-incorrect responses, involving glyph recognition, spatial relation binding, and separation of printed content from student annotations. Attention analysis, together with image rotation correction and handwriting removal, provides further evidence for these perceptual failures. Motivated by these findings, we develop a self-alignment method that trains a model on its own verified clean-image solutions paired with synthetically degraded views. This approach improves wild accuracy by 7.0-9.0 points and reduces the clean-wild gap by 23.7%-31.6%, alongside a 2-3-point decline in clean-image accuracy. Together, our benchmark, diagnostic analyses, and self-alignment method provide a systematic approach to identifying and reducing perceptual failures in real-world multimodal reasoning.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 09660552-88

---

### 8. A standardized schema for automated meta-analysis of white-matter tracts literature

- **ArXiv ID**: [2612.13658v1](https://arxiv.org/abs/2612.13658v1)
- **作者**: Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli
- **发布时间**: 2026-12-09
- **分类**: q-bio.NC, cs.CL, q-bio.QM
- **PDF**: [https://arxiv.org/pdf/2612.13658v1](https://arxiv.org/pdf/2612.13658v1)
- **相关度评分**: 10/10

#### 英文摘要

Coordinated communication between cortical regions relies on white matter (WM) structural connectivity, which makes up half of human brain volume and is vital for understanding development, aging, and disease. Advances in diffusion MRI (dMRI) and tractography allow in vivo mapping of major WM tracts across individuals. However, rapid literature growth and a lack of standardized reporting hinder automated information extraction. To address this, we developed a schema-based, LLM-driven WM extraction framework featuring a harmonized tract vocabulary derived from atlases, pipelines (e.g., TractSeg), and biomedical ontologies (Uberon, SNOMED CT). Evaluated on a manually annotated dataset of PubMed articles on dementia, our framework significantly improved tract extraction F1 scores by up to 18% across four of five LLMs (all q < 0.001). This demonstrates that vocabulary-guided LLM extraction can scale WM research synthesis, advancing large-scale meta-analysis.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 66230a29-6a

---

### 9. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

- **ArXiv ID**: [2612.13678v1](https://arxiv.org/abs/2612.13678v1)
- **作者**: Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser
- **发布时间**: 2026-12-09
- **分类**: cs.CV, cs.AI, cs.GR
- **PDF**: [https://arxiv.org/pdf/2612.13678v1](https://arxiv.org/pdf/2612.13678v1)
- **相关度评分**: 10/10

#### 英文摘要

Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We argue that a control representation should (i) encode multiple factors (such as identity, location, motion, timing, stacking order, and camera movement) in a unified control space that can be used to supervise a video generator, and (ii) be easy for users and LLM agents to author and revise predictably. We introduce Program2Video, which controls video with compact visual programs written in our domain-specific language (DSL), from which a compiler computes the motion. The compiled program is rasterized into a control video that can be previewed and edited before a video model is invoked. Heterogeneous controls compile into one shared vocabulary and can be combined, and users edit the programs directly, either as text or through an interactive control UI. For training, we extract keyframes from augmented professional motion-graphics templates, whose deterministic execution gives the exact geometry and timing of every entity, and fine-tune a pretrained video diffusion transformer with low-rank adapters. Trained solely on motion graphics, the model follows these programs more closely than existing controls, including on realistic videos and editing. On realistic and motion-graphics benchmarks with exact spatiotemporal references, Program2Video achieves better geometric and temporal accuracy than multiple baselines and commonly used input representations, which a user study and a VLM judge additionally confirm. On Physics-IQ Verified, it lifts the base model Wan 2.2 by +12 pts. Code and benchmarks will be released upon acceptance. Project webpage at https://program2video.github.io/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 00d235c9-e0

---

### 10. EventPilot: Event Cameras for Dynamic Driving Reasoning and Planning

- **ArXiv ID**: [2612.13599v1](https://arxiv.org/abs/2612.13599v1)
- **作者**: Dongyue Lu, Guian Fang, Ao Liang, Wei Chow, Lingdong Kong...
- **发布时间**: 2026-12-09
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.13599v1](https://arxiv.org/pdf/2612.13599v1)
- **相关度评分**: 10/10

#### 英文摘要

Driving decisions are governed by how agents and the ego vehicle move and how the scene evolves. Event cameras capture these dynamics with microsecond latency and high dynamic range, even at night and under glare, where frames degrade. Existing event-language data, however, focus on scene content and coarse motion categories, cover few scenes and adverse conditions, and derive their answers from RGB frames via language models, so their questions are biased toward frame-visible content and offer limited evidence on the role of events in motion reasoning and planning. We present EventPilot, a large-scale benchmark for dynamic driving reasoning and planning with events grounded solely in physical and geometric truth. Across eight real and simulated driving datasets, its 1.76M question-answer pairs over 21 types query metric motion, closing speed, time-to-collision, and future trajectories under matched clean, degraded, and real adverse frames. Built on this benchmark, EventPilot-VLM integrates events into a pretrained VLM through gated local event injection, binding fine-grained motion to its corresponding image region while preserving pretrained visual semantics and token layout, alongside compact global temporal tokens for scene-level dynamics, enabling single-stage training with no separate alignment. Our model achieves state-of-the-art performance across all conditions over general, driving, and event-based VLMs. Compared against an identical RGB-only model, events yield substantial gains on degraded frames, real adverse scenes, and barely visible targets, while lowering open-loop planning error without ego status, showing that event streams recover both agent and ego dynamics where frames fail.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1c7253e7-6f

---

### 11. The Block Boundary Curse: How Block Diffusion Language Models Bring Back the Reversal Curse

- **ArXiv ID**: [2612.13531v1](https://arxiv.org/abs/2612.13531v1)
- **作者**: Zhicheng Zheng, Cheng Zhang, Shengping Yu, Tianxiang Zhao
- **发布时间**: 2026-12-09
- **分类**: cs.CL, cs.AI, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.13531v1](https://arxiv.org/pdf/2612.13531v1)
- **相关度评分**: 10/10

#### 英文摘要

Block diffusion language models enable KV caching and variable-length generation by replacing full-sequence bidirectional attention with fixed-size blocks that are bidirectional internally but autoregressive across them. We show that this cross-block autoregression brings the reversal curse back when a fact spans two blocks, which we call the block boundary curse. After fine-tuning three block diffusion models, reverse accuracy on the same facts drops from 68-82% within a block to at most 0.8% across blocks. Under block-causal training, no loss predicts an earlier block from later text. Reordering fixes add this loss, but models complete partly masked targets from visible fragments. By contrast, mask-based fixes let earlier blocks attend forward, but in two-stream training with clean and noisy copies, later clean blocks already read the entity and echo it back. We propose FoldBlock, a fine-tuning method that mixes unchanged documents with single-stream reverse views. Each reverse view has no clean copy and folds a subsampled, shuffled set of later sentences before a heavily masked target block. Inference adds no parameters and keeps the native block-causal mask, decoder, and prefix KV cache. On six benchmarks, FoldBlock raises overall reverse recall from 0.8-5.3% to 55.7-63.1%, beating all native-mask baselines while keeping forward recall.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ed2c862e-80

---

### 12. Hidden evaluation choices in high-resolution anomaly localization

- **ArXiv ID**: [2612.13523v1](https://arxiv.org/abs/2612.13523v1)
- **作者**: Tinon Turja Majumder, Mohammad Forhad Hossain, Mohammad Nurul Huda
- **发布时间**: 2026-12-09
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.13523v1](https://arxiv.org/pdf/2612.13523v1)
- **相关度评分**: 10/10

#### 英文摘要

Fabric inspection cameras record frames thousands of pixels wide, while anomaly detectors take inputs of a few hundred pixels, so every system decides how to cut frames and what to fit the detector's memory bank on. We show that these choices change measured defect localization by amounts comparable to the choice of detector, and give cheap checks that expose them. The main case is RAW-FABRID, a whole-roll dataset that releases original frames, masks and crop positions. Its released crops leave 7.39% of the marked defect pixels outside every crop; restoring that coverage raised pixel average precision (AP) by 0.022 to 0.032 for three detectors, on each of seven held-out rolls. Cutting frames into 256-pixel tiles lowered the AP of a Wide-ResNet-50 PatchCore-style detector by 0.024 (95% interval 0.016 to 0.035), on every roll and across five bank refits; the loss concentrated where tile edges crossed defects and fell to 0.010 with 512-pixel tiles. On 21 OLP fabric categories, tiling lowered AP by 0.011 on average, on 17 of 21 fabrics (interval including zero). Fitting each pipeline's bank on its own layout removed a DINOv2 detector's apparent tiling gain of about 0.2 AP, and the remaining difference changed sign with how the bank was built. Tiling saved time only for DINOv2; for Wide-ResNet-50 it took as long or 10% longer. On AITEX and TSFabrics the effect was small or unstable. We provide a label-only coverage audit, rules for when to tile, and a reporting checklist for crop, tiling and memory-bank choices.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 73706cfb-f2

---

### 13. What Memory Do World Models Need?

- **ArXiv ID**: [2612.13504v1](https://arxiv.org/abs/2612.13504v1)
- **作者**: Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- **发布时间**: 2026-12-09
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.13504v1](https://arxiv.org/pdf/2612.13504v1)
- **相关度评分**: 10/10

#### 英文摘要

Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into compact states but can lose fine detail and spatial consistency. Training-free history selection retains detailed observations, yet may discard information needed on a later revisit. These strategies offer complementary strengths: long-term summarization and detailed observation, respectively. However, combining them uniformly increases computational cost and can create competition for attention between overlapping representations of the same history. We therefore propose AptMem, an Adaptive Memory scheme that tailors each attention head's history using long-range summaries, visual detail, or both. In AptMem, the Summary Codec learns a compact key-value (KV) summary of long-range context, while the Exemplar Selector retains representative original KV entries for visual detail. At each attention computation, each head reads its assigned memory form -- exemplars, summaries, or both -- allowing different heads to draw on these complementary forms of history selectively. To select the memory structure for each attention head, we propose Response-based Head Allocation alongside Summary Codec training. For each head, we measure how exemplar-only, summary-only, and joint memory change its attention response relative to full history. These response errors and each memory form's KV storage guide candidate assignments, evaluated using whole-model response error and video quality with the backbone frozen. On WBench, AptMem achieves higher aggregate quality than the evaluated memory-reduction baselines and comparable quality to full-history KV. Separate profiling shows lower latency and peak GPU memory than full-history KV.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c1b4264e-a9

---

### 14. Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale

- **ArXiv ID**: [2612.13449v1](https://arxiv.org/abs/2612.13449v1)
- **作者**: Nicola Cogotti
- **发布时间**: 2026-12-09
- **分类**: cs.IR, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.13449v1](https://arxiv.org/pdf/2612.13449v1)
- **相关度评分**: 10/10

#### 英文摘要

We evaluate Noesis, a production deterministic-first retrieval system, on the four regimes where enterprise RAG actually runs: multi-turn conversations, cross-domain synthesis across separately maintained knowledge bases, numerical reasoning over financial documents, and grounded single-shot enterprise work. Current RAG and GraphRAG systems still produce confabulated values at rates exceeding 10% on real enterprise queries. Our headline results: (i) a 4B model on local hardware passes 125/125 on an enterprise certification battery over three production corpora, with zero confabulated values; (ii) the production system nearly doubles cross-domain bridge discovery over flat retrieval at the 2B edge class, with the advantage largest exactly where on-premises deployments operate; (iii) on a 1,000-question public multi-hop benchmark, the production configuration -- local 35B on the agentic path -- is the best of four path x model cells (85.15% content accuracy), matching the companion paper's frontier-API cell (84.95%) at zero per-token cost; zero of 4,000 answers are classified ungrounded; (iv) on two held-out corpora never seen -- enterprise SEC filings and research papers -- the same 4B system reaches 83.3% correct-or-partial, nine times the bare 4B (9.2%) and 6.3 points above flat retrieval, with zero confabulated values. Verifiability on the adversarial TAT-QA sample: 89% of correct answers traceable to source, versus 56% for conventional retrieval. All measurements come from one deployment across seven domains, with no per-domain tuning.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e23f535d-bb

---

### 15. OfficeRL: Training Office-Editing Agents via Verified Task Synthesis

- **ArXiv ID**: [2612.13448v1](https://arxiv.org/abs/2612.13448v1)
- **作者**: Mingxuan Li, Jingbo Zhou, Le Zhang, Dejing Dou, Hua Wu
- **发布时间**: 2026-12-09
- **分类**: cs.AI, cs.CL, cs.HC
- **PDF**: [https://arxiv.org/pdf/2612.13448v1](https://arxiv.org/pdf/2612.13448v1)
- **相关度评分**: 10/10

#### 英文摘要

Large language model (LLM) agents show promise for improving productivity in knowledge work, where editing documents, spreadsheets, and presentations is a routine activity. Prior work has focused largely on application-specific tasks such as generating slides and performing spreadsheet calculations. How to systematically train agents through reinforcement learning (RL) to make precise, user-specified edit actions across applications remains underexplored. A central challenge is to translate the intended effects of diverse Office operations into conditions that can be verified reliably in the saved file. We present OfficeRL, to our knowledge the first open RL environment for training Office-editing agents with verifiable rewards across Word, Excel, and PowerPoint. We unify editing tasks across the three applications by encoding the expected effects of Office operations as 675 executable rules over Office Open XML (OOXML) files. Then we use a synthesis pipeline that combines rules to create multi-goal editing tasks for documents retrieved from Common Crawl or generated by LLMs. A deterministic scorer applies the relevant rules and whole-file integrity checks to each submitted document. We train Qwen3.5-9B on these tasks in OfficeRL using group-relative RL (DPPO-TV). The resulting model, OfficeRL-9B, outperforms its base model on four external professional benchmarks (SpreadsheetBench Verified, PPT-Eval, WordEval, and OmegaUse-OfficeVal) and surpasses the larger Qwen3.5-35B-A3B on each benchmark's primary metric. Relative to Qwen3.5-9B, it improves the success rate on PPT-Eval by 20.0 percentage points and the pass rate on SpreadsheetBench Verified by 18.8 points. We openly release all assets at https://github.com/baidu-frontier-research/OfficeRL.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c336cc47-6a

---
