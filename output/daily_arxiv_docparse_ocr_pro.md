# OCR arXiv Daily Pro — 2026-12-15

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-14 09:10 - 2026-12-15 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 054cb05e-ba

---

## 📄 论文详情

### 1. Agentic-DocVQA: From Tool Use to Reliable and Evidence-Grounded DocVQA

- **ArXiv ID**: [2612.21446v1](https://arxiv.org/abs/2612.21446v1)
- **作者**: Hiuyi Cheng, Xudong Xie, Teng Yihua, Nuo Xu, Jihao Wu...
- **发布时间**: 2026-12-14
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.21446v1](https://arxiv.org/pdf/2612.21446v1)
- **相关度评分**: 10/10

#### 英文摘要

Document Visual Question Answering (DocVQA) requires multimodal large language models (MLLMs) to locate and reason over information distributed across document pages and heterogeneous visual elements, including text, tables, charts, and figures. Despite recent advances, complex DocVQA requires more than direct image interpretation: agents must identify relevant pages and regions, select tools to extract and process evidence, preserve the provenance of intermediate observations, and control execution before answering. We introduce \textbf{Agentic-DocVQA}, a training-free, single-agent framework that organizes tool-augmented document understanding through four complementary mechanisms: \textbf{Explore}, which enables hierarchical document exploration and model-driven page selection; \textbf{Orchestrate}, which coordinates heterogeneous tools according to question requirements; \textbf{Ground}, which maintains a source-linked evidence ledger and supports evidence-answer consistency checking; and \textbf{Control}, which regulates execution through tool-call validation, duplicate suppression, budget management, and answer finalization. Together, these mechanisms establish a structured execution process without requiring additional specialized agents or model training. Experiments across three MLLMs and five DocVQA benchmarks show that Agentic-DocVQA consistently outperforms direct-answer baselines, achieving an average improvement of 5.0\% across all 15 model-benchmark combinations. These results demonstrate the effectiveness of systematically organizing agent execution for DocVQA.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a9dc597f-9d

---

### 2. Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding

- **ArXiv ID**: [2612.21852v1](https://arxiv.org/abs/2612.21852v1)
- **作者**: Jiajun Pan, Qi Zhu, Xiaoling Gu, Jinpeng Chen, Haobo Wang...
- **发布时间**: 2026-12-14
- **分类**: cs.AI, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.21852v1](https://arxiv.org/pdf/2612.21852v1)
- **相关度评分**: 10/10

#### 英文摘要

Multimodal Document Understanding (MDU) requires grounding answers in documents spanning hundreds of pages with dense text and complex layouts. Current approaches, ranging from one-shot retrieval to iterative RAG, struggle to navigate this massive information space, often falling into a Paradox of Path Length: extending cross-modal reasoning chains to bridge semantic gaps leads to information dispersion and the propagation of local retrieval failures. To address this, we propose ATOM, a training-free framework for inference-time trajectory planning that reformulates MDU as an action trajectory optimization problem. To tackle information dispersion, ATOM introduces three Memory-Centric Atomic Actions (Retrieve, Read, Reason) that crystallize scattered evidence into a persistent unified memory. To mitigate propagated misguidance, we design a Visual-Semantic Lookahead Planner (VSLP). By simulating future steps in a latent belief space, VSLP evaluates intermediate actions via a hybrid value function, allowing the agent to prioritize promising trajectories and reduce further investment in low-value continuations. Extensive experiments on four benchmarks show that ATOM attains the best average accuracy under both tested backbones. Notably, average gains across the tested backbones (+3.81% on GLM and +3.62% on Qwen) indicate broad effectiveness across these backbones. The code is available at https://github.com/SuDIS-ZJU/ATOM.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2bd5baab-1e

---

### 3. YoDAN: Non-autoregressive Handwritten Paragraph Recognition with Line-level Queries

- **ArXiv ID**: [2612.22602v1](https://arxiv.org/abs/2612.22602v1)
- **作者**: Denis Coquenet
- **发布时间**: 2026-12-15
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.22602v1](https://arxiv.org/pdf/2612.22602v1)
- **相关度评分**: 10/10

#### 英文摘要

The handwritten text recognition task is traditionally handled by a line-level two-stage pipeline, combining a segmentation stage and a recognition stage. A recent trend has focused on end-to-end page-level recognition by relying on autoregressive decoding strategies. While the former approach involves limited context and language modeling, the latter is prone to long inference times. This paper focuses on paragraph text recognition as a compromise. We propose YoDAN (You Decode All-at-once Network) that recognizes the whole text from a paragraph image through a non-autoregressive prediction stage, reaching a favorable trade-off between recognition performance and prediction time than the state-of-the-art approaches. The model associates a set of queries to each text line. The queries of all lines are processed all together in a single transformer decoding stage to drastically reduce the inference time while benefiting from the whole context. The proposed method reaches an average character error rate of 2.43\% across 6 datasets, the best among CTC-based approaches. It trails the most accurate autoregressive approach (DAN, 1.88\%) by 0.55 CER points, while being 172 times faster. Source code and trained models will be released upon acceptance.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4fd04638-75

---

### 4. Code-Switching Ability Emerges From Bilingual Pre-Training

- **ArXiv ID**: [2612.22901v1](https://arxiv.org/abs/2612.22901v1)
- **作者**: Dries Rooryck, Sara Kangaslahti, Nihal V. Nayak, Wilka Carvalho, David Alvarez-Melis
- **发布时间**: 2026-12-15
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.22901v1](https://arxiv.org/pdf/2612.22901v1)
- **相关度评分**: 10/10

#### 英文摘要

Bilingual speakers routinely code-switch, alternating between languages within one utterance. Multilingual language models also display the ability to code-switch, despite mixed-language text making up a tiny fraction of their pre-training distribution. How code-switching comes about in language models is not well understood. In this paper, we present the first controlled study of how code-switching emerges in language models during bilingual pre-training. We pre-train English-German bilingual language models on controlled corpora without mixed-language documents, and show that these models can code-switch coherently in outputs and outperform smaller models trained only on code-switched text. We characterize this surprising form of compositional generalization with respect to model size, dataset size, and language imbalance. We find that code-switching performance plateaus more rapidly with more data than with larger model size. Furthermore, more data in a given language consistently improves the performance when switching into that language and has language-dependent effects on switching out of that language. We finally compare bilingual training to introducing code-switched data, which moderately improves modeling ability while allowing models to distinguish human-acceptable code-switching from ablated versions. Overall, these findings provide a comprehensive understanding of how code-switching is learned in language models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d3349027-b5

---

### 5. HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining

- **ArXiv ID**: [2612.22742v1](https://arxiv.org/abs/2612.22742v1)
- **作者**: Yuhan Chen, Wenxuan Yu, Kunyang Huang, Guofa Li, Wenbo Chu
- **发布时间**: 2026-12-15
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.22742v1](https://arxiv.org/pdf/2612.22742v1)
- **相关度评分**: 10/10

#### 英文摘要

Single-image deraining aims to remove rain streaks of varying shapes and orientations while preserving scene textures and structural details. However, existing methods rely primarily on implicit feature representations and often struggle to capture both the geometric characteristics of rain streaks and their higher-order spatial dependencies. To address this challenge, we propose HGS-Former, a single-image deraining framework that integrates Hodge-filtered simplicial complex reasoning with two-dimensional (2D) Gaussian splatting. Specifically, multi-scale anisotropic Gaussian primitives explicitly represent the positions, shapes, orientations, opacities, and colors of rain streaks, from which rain-layer priors are generated through differentiable rendering. Outgoing and incoming triangle interactions model higher-order dependencies among these primitives, while Hodge decomposition separates edge flows into exact and coexact components. The resulting topological responses are incorporated into geometry-aware attention. These priors further guide an encoder-decoder network that jointly models spatial- and frequency-domain features. The network combines Gaussian-guided channel attention with multi-scale rain-layer fusion to suppress rain streaks. The rain-free image is then reconstructed by subtracting the fused rain layer and applying a learned residual correction. Experiments on four public benchmark datasets show that HGS-Former achieves the highest PSNR among the compared methods and the best or tied-best SSIM, while maintaining competitive perceptual quality. These results highlight the benefits of combining explicit geometric representations with topological reasoning for single-image deraining.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a759f56a-88

---

### 6. AE3-TL: Faster and More Exact Page-Level Table Extraction with a Real-Time Detection Transformer

- **ArXiv ID**: [2612.22892v1](https://arxiv.org/abs/2612.22892v1)
- **作者**: Usman Khan
- **发布时间**: 2026-12-15
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.22892v1](https://arxiv.org/pdf/2612.22892v1)
- **相关度评分**: 10/10

#### 英文摘要

Page-level table extraction recovers every table on a document page, together with its grid structure, cell text, caption and footer. On PubTables-v2, our re-run of the previous best model's released weights (POTATR) gets 85% of tables exactly right on pages with up to 20 cells, but only 40% on pages with more than 250 (exact match columns of Table 8, Appendix C). We present AE3-TL, which pairs the D-FINE real-time detection transformer with a relation head for captions and footers. Starting from an ImageNet backbone, it is trained on table crops and then on full pages, in about 200 H100-hours. Under the official scorer (v0.2.0), AE3-TL improves on POTATR on all six table metrics (GriTS, exact match and TEDS, each for structure and content), with paired 95% bootstrap intervals above zero. Exact table match rises from 64.5% to 73.7% overall (+9.2 points, 95% CI [8.4, 10.1]), from 85% to 87% on pages with up to 20 cells, and from 40% to 59% on pages with more than 250 cells. Per-page processing, including post-processing, is 3.0x faster on the same GPU. Code is available at https://github.com/apexe3/ae3-table-extract and weights at https://huggingface.co/APEXE3HQ/ae3-tl.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3883ea2b-fb

---

### 7. Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy

- **ArXiv ID**: [2612.22942v1](https://arxiv.org/abs/2612.22942v1)
- **作者**: Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh
- **发布时间**: 2026-12-15
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.22942v1](https://arxiv.org/pdf/2612.22942v1)
- **相关度评分**: 10/10

#### 英文摘要

We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming a video-generation pipeline and a simulation-trained VLM-based policy. With ten demonstrations, it learns new tasks and adapts to layouts where all baselines fail. Keeping dense track supervision during action learning improves both forecasting accuracy and task success.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9a029464-02

---

### 8. ALiCE: Asymmetric Encoders for Composed Image Retrieval in Locked Spaces

- **ArXiv ID**: [2612.22649v1](https://arxiv.org/abs/2612.22649v1)
- **作者**: Patrick Poirson, Chuong Huynh, Rohan Mahadev, Rui Deng, David Xue...
- **发布时间**: 2026-12-15
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.22649v1](https://arxiv.org/pdf/2612.22649v1)
- **相关度评分**: 10/10

#### 英文摘要

Composed Image Retrieval (CIR) searches a large image collection using a reference image and a natural-language modification, but practical systems face an asymmetric deployment constraint: documents can be encoded offline, while queries must be served online under tight latency. We propose ALiCE (Asymmetric Locked-image Composed Embeddings), a framework that decouples expensive offline indexing from latency-sensitive online query encoding. ALiCE fixes a strong pretrained vision encoder to define the document embedding space and learns a multimodal query encoder that maps a reference image and modification instruction into this space. Crucially, the query and document vision backbones need not match: the document index can be built once with a large encoder, while online queries are served by a substantially smaller encoder. To preserve fine-grained compositional cues in a single retrieval vector, we introduce Document-informed Attention Sliced Wasserstein Pooling (ASWP+), which combines global and distributional summaries and is initialized from precomputed document embeddings. Against BGE-VL-B/L baselines retrained with the same MegaPairs data, frozen document encoders, and training protocol, ALiCE improves CIRCO mAP@5 by 7.2 points at both scales. More importantly, with the PE-Core-G document index fixed, replacing the Giant query encoder with a Tiny encoder reduces query FLOPs by more than 10x while changing CIRCO mAP@5 by only 0.34 points. The same trend holds on PinPoint, including its explicit hard negatives. These results show that a strong offline document space can retain retrieval quality while the online query path remains lightweight.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2fac3648-30

---

### 9. 4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling

- **ArXiv ID**: [2612.22564v1](https://arxiv.org/abs/2612.22564v1)
- **作者**: Zheng Jiang, Dongyu Chen, Rui Zhu, Yiming Chen, Houde Qian...
- **发布时间**: 2026-12-14
- **分类**: cs.CL, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.22564v1](https://arxiv.org/pdf/2612.22564v1)
- **相关度评分**: 10/10

#### 英文摘要

Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a single view or scripting a detached motion: an agent must reconstruct an observed 3D scene and then evolve that same world toward a new goal. A scene that looks right from the opening camera can fall apart once motion begins, and an animation that reaches its target can still contradict the observed structure or its own history. Existing benchmarks largely test static procedural modeling, replay of motion already present in the input, or text-only simulation without visual grounding. We introduce 4DCodeArena, a benchmark of 158 tasks (79 image-conditioned and 79 video-prefix tasks) spanning seven scene domains and six task families. Given a visual reference and a goal-focused English specification, an agent works in an isolated container for up to four hours to build an editable Blender scene and render its evolution. Video tasks additionally require reconstructing the full observed prefix in 3D and continuing across the observation boundary while preserving identities, motion phases, and prior state changes. A sealed verifier scores each submission on 4,233 graded atomic checks that separate World Construction from World Transition, combining deterministic Blender program checks with a fixed multi-view visual judge. Evaluating frontier model-harness systems reveals a wide capability gap between the strongest and weakest agents. Weaker systems often produce animations that run but rest on collapsed 3D layouts, while contact-rich physical causality remains the hardest dimension for every system. Even the strongest agents rarely deliver fully defect-free worlds, leaving substantial headroom for future work.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ceadbac9-4e

---

### 10. Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark

- **ArXiv ID**: [2612.22551v1](https://arxiv.org/abs/2612.22551v1)
- **作者**: Anton Sokolov
- **发布时间**: 2026-12-14
- **分类**: cs.CR, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.22551v1](https://arxiv.org/pdf/2612.22551v1)
- **相关度评分**: 10/10

#### 英文摘要

An AI agent that works on a task for hours reads far more than it was asked, and compressing that material decides what evidence it can still see. Tokens removed against a task score, the usual evaluation, does not say which evidence was lost or on what material. Each case carries a gold set naming the evidence an answer must rest on; cases range from short documents to long public records of a coding agent at work. We hold every compressor to about the same savings, let agent command-line tools answer in one turn from the compressed material, and score the evidence that survived compression separately from the answer, by a lexical rule and by blind language-model judges, with two human raters reviewing the judges' verdicts on a sample. At the same savings the share of evidence kept ran from none to all of it, and which method kept most depended on where the evidence sat: marker-based filters kept marked logs and code, record-aware preservation kept structured records, no method kept more than about two thirds of the facts spread through prose, and positional truncation kept most of it in long agent records where the decisive names recur. A workload taxonomy with six predictions was frozen before a second batch of runs under two model tiers; analyzed together with the first, the method order reproduced under all four answering configurations on the cases both batches share; one prediction held as written, two held on answer quality but not on retention, one was inconclusive and two did not hold. A model-written summary of the agent records added names the records never contained, and a learned token pruner kept few phrases verbatim yet, by the lexical answer score, let the agent answer almost as well. The protocol, cases, gold sets, frozen predictions and the record of every run are released, so that others can measure their own compressors on their own material in the same terms.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6fa491f9-b2

---

### 11. Diagnosing Silent Depth Failures on Transparent Objects

- **ArXiv ID**: [2612.22514v1](https://arxiv.org/abs/2612.22514v1)
- **作者**: Yajan Adhikari
- **发布时间**: 2026-12-14
- **分类**: cs.CV, cs.RO
- **PDF**: [https://arxiv.org/pdf/2612.22514v1](https://arxiv.org/pdf/2612.22514v1)
- **相关度评分**: 10/10

#### 英文摘要

Depth cameras that return nothing on glass are easier to deal with than cameras that return a plausible-but-wrong depth. To what degree commodity depth cameras fall into the latter category on transparent objects, we introduce GlassBench, a scoring system that identifies correct, missing and confidently wrong pixels, and quantifies and contextualizes confidently wrong depth values. In our GlassBench experiment, 4,510 real images from 3 RealSense cameras (datasets ClearGrasp and TransCG) have a non-trivial fraction of glass pixels marked "confidently wrong", and at least 99.8% of these are in the wrong direction: too far, a result the same as when the camera is instead focused on the far surface. This is exactly the behaviour an optician would expect a depth sensor to have on glass - we only provide the frequency of this happening, and a metric that distinguishes the two from "missing depth". For example, in the time-of-flight L515, 68.6% of the depth values returned on glass turn out to be wrong. A depth-completion network cuts the fraction of wrong values on its own test scenes. The baseline results remove around 14.6% of the wrong pixels from ClearGrasp D435 images and 28.6% from the 52-scene TransCG test split: we also provide some motivation here for why depth alone cannot possibly yield significantly higher performance. Using RGB as an input for depth proposal was able to remove more erroneous pixels, though our baseline implementation failed to clear the bar we set for it in the first place; we document this failure in detail with a formal specification of evaluation protocol.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 107ccf3a-2f

---

### 12. The Metacognitive Anatomy of Multi-Turn Failures in LLMs

- **ArXiv ID**: [2612.22939v1](https://arxiv.org/abs/2612.22939v1)
- **作者**: Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara...
- **发布时间**: 2026-12-15
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.22939v1](https://arxiv.org/pdf/2612.22939v1)
- **相关度评分**: 10/10

#### 英文摘要

Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-assessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and how such monitoring relates to the occurrence of MT failures, remains poorly understood. Existing diagnoses primarily rely on anecdotal or text-based analyses, revealing little about when or why such issues emerge. We present the first systematic study of how behavioral and internal signatures of metacognition and MT failures manifest and co-evolve across conversational trajectories. Adapting from established paradigms in psychology, we elicit 8 types of metacognitive judgments from LLMs in MT contexts, and relate these to models' internal representations and to the onset of specific MT failure modes. Across several models and MT tasks spanning 10+ domains, we find that: (a) LLMs' metacognitive judgments are weak and domain-bound from the very first turn, although the outcomes they concern can be linearly decoded from pre-judgment hidden states. Only a small fraction of this signal lies along directions models verbalize, suggesting a bottleneck in expression rather than an absence of monitoring-relevant information. (b) MT failure modes are likewise linearly decodable within domains, and their verbalizable signatures accumulate across post-failure turns. (c) MT failures can be preceded by degradation of the verbalizable metacognitive signal, though such coupling is failure mode-specific. Together, our findings challenge the sufficiency of behavioral evaluation for understanding MT failures and LLM metacognition, and identify internal geometries that present promising targets for improving both.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ae11fe45-d4

---

### 13. Does PROF Fix What It Claims? A Diagnostic Evaluation of Process Consistency Filtering in RLVR

- **ArXiv ID**: [2612.22800v1](https://arxiv.org/abs/2612.22800v1)
- **作者**: Mehreen Hossain Chowdhury, Sumaiya Ahmed Rani, Jannatul Fardus Rakhi, Syed Rifat Raiyan
- **发布时间**: 2026-12-15
- **分类**: cs.LG, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.22800v1](https://arxiv.org/pdf/2612.22800v1)
- **相关度评分**: 10/10

#### 英文摘要

We present an independent reimplementation of PROF-GRPO (Ye et al., 2025), a process-reward filtering method for RLVR in mathematical reasoning, and evaluate it with diagnostics beyond average accuracy: pass@k against a base-model anchor, paired bootstrap tests, and cross-family Reasoning-Answer Consistency (RAC) judging. On MATH-500, our baseline GRPO run does not measurably improve pass@1 over the base model (p=0.88; 95% CI [-1.4, +1.2] pp). PROF-filtered training reliably outperforms this baseline (+2.9 pp, p<0.001), but the comparison cannot show that PROF mitigates entropy collapse: the collapse signature is a pass@1 gain paid for with a pass@k loss, and our baseline has no gain to pay with. A 50-step bf16 pilot shows why the baseline does not learn: gradients flow and entropy moves, yet up to 70% of rollout groups have zero reward variance and contribute no gradient, which points to effective batch size rather than a broken pipeline. Two RAC judges from different model families disagree on the sign of the PROF-GRPO gap and are nearly uncorrelated (r=0.12), and one has a pronounced length bias. Average accuracy hides all of this. We argue that pass@k against a base-model anchor, paired significance tests, and multi-judge faithfulness scores should accompany accuracy claims for RLVR methods.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6341ded6-38

---

### 14. TEMPO-P: Evidence-Aware Temporal Path Optimization for Ordered Multimodal Event Retrieval in Video

- **ArXiv ID**: [2612.22770v1](https://arxiv.org/abs/2612.22770v1)
- **作者**: Minh-Huy Tran, Minh-Khoi Nguyen, Van-Thinh Vo, Anh-Quan Nguyen-Tran, Duy-Tan Nguyen...
- **发布时间**: 2026-12-15
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.22770v1](https://arxiv.org/pdf/2612.22770v1)
- **相关度评分**: 10/10

#### 英文摘要

Ordered multimodal event retrieval asks for one video and one keyframe per event of a query, in the order in which the events are described, where each event may be characterized by visual content, on-screen text or speech. Existing temporal alignment methods score events by visual similarity only, so an event defined by a caption or a spoken phrase cannot be represented, and they align per-event candidates, so one weakly retrieved event can discard the correct video. We propose TEMPO-P, which builds candidate videos as a union over events and modalities, scores every keyframe with visual and graded OCR/ASR evidence in a single event score, selects a temporally ordered, compact path by an exact dynamic program that is linear in the number of candidate keyframes, and distributes a limited submission budget over the best videos. We evaluate it on five organizer queries of the Ho Chi Minh City AI Challenge and on 36 queries written by six laboratory teams after all parameters were fixed and without access to system outputs. TEMPO-P matches the DANTE-style visual-only dynamic programming baseline on purely visual queries (R@1 0.42 for both), reaches R@1 0.38 on queries containing an event defined only by on-screen text, and outperforms our previous per-event retrieval pipeline (R@1 0.36 vs.\ 0.11), although this comparison does not isolate the contribution of individual components. Component ablations reduce R@1 to 0.25 without textual scoring, 0.22 without dense scoring, and 0.28 without candidate union; removing budget allocation leaves R@1 unchanged but lowers R@10 from 0.47 to 0.39. Error analysis on multi-event queries identifies first-event localization as a recurring failure mode, while separate single-event tests show that unrecognized OCR/ASR cues remain a limitation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1eb4da6c-ea

---

### 15. Adaptive Multimodal Video Retrieval under Resource Constraints for Known-Item Search

- **ArXiv ID**: [2612.22728v1](https://arxiv.org/abs/2612.22728v1)
- **作者**: Son Q. D. Phan, Hoang-Quan Nguyen, Hong Phuc Nguyen Ho, Minh-Nguyen Chu, Tien Dung Nguyen...
- **发布时间**: 2026-12-15
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.22728v1](https://arxiv.org/pdf/2612.22728v1)
- **相关度评分**: 10/10

#### 英文摘要

Interactive known-item search seeks an exact video moment under time and hardware constraints. Visual retrieval alone can miss text, speech, and actions, while additional models increase memory use and latency. We present two retrieval strategies over shared visual, caption, OCR, and ASR indexes. Hardware Adaptive Multimodal Retrieval (HAMR) supports CPU and GPU configurations with optional vision-language reranking. LLM Managed Sparse Dense Retrieval (LMSDR) uses a hosted language model to rewrite queries, select channels, and set fusion weights while retaining one local dense encoder. Offline evaluation on TKIS, QA, and TRAKE queries from the Ho Chi Minh City AI Challenge 2026 shows task-dependent effectiveness--latency trade-offs: CPU Lite achieves synthetic KIS MRR of 0.334 versus 0.328 for GPU, while reranking improves audited KIS and TRAKE at increased latency. Our team, MLIoT_GPUOverHeat, scored 79.1/86 points in the qualifying round and received an overall assessment of Good in the final round across 35 TKIS, QA, TRAKE, and VKIS queries.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 41ddfcda-cc

---
