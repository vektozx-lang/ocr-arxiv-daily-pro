# OCR arXiv Daily Pro — 2026-12-01

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-11-30 09:10 - 2026-12-01 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

## 📄 论文详情

### 1. SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation

- **ArXiv ID**: [2611.40413v1](https://arxiv.org/abs/2611.40413v1)
- **作者**: Haoyue Peng, Yuan Liu, Fanliang Hu, Lei Huang, Wenli Cai
- **发布时间**: 2026-11-30
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2611.40413v1](https://arxiv.org/pdf/2611.40413v1)
- **相关度评分**: 10/10

#### 英文摘要

Multimodal retrieval-augmented generation (MRAG) degrades when coarse retrievers pass visually similar distractors, redundant pages, and unpruned forms to strong readers. Existing 2B-8B rerankers perform coarse ordering only without calibration, while visual citation frameworks restrict scope to documents or couple grounding to heavy autoregressive decoding. We propose SieveVL-0.8B, a unified 0.873B evidence sieve (23.68M trainable parameters across unfrozen visual.merger, language-model LoRA, a Yes-No-initialized support head, and a bilinear pointer head) that executes candidate reranking, intra-page region localization, and hierarchical six-strip pruning in decoupled, non-autoregressive forward passes before a frozen 27B reader. Trained under a six-stratum listwise-citation objective with stripped image titles, one frozen SieveVL-0.8B (Main) checkpoint reaches 58.98% 27B accuracy on MRAG-Bench (+1.85 pp over CLIP, 95% CI [+0.07, +3.67]; ahead of a 2.44 times larger ACL 2026 canonical selector and an 8B reranker in point accuracy at 1.51-3.13 times lower latency, reversing CLIP's no-gold distraction drop by +3.02 pp) and outperforms the 2B baseline on 5/6 metrics across all 374 Visual-RAG Section 5.1 pools (62.57% Hit@5; 19.09% Recall@10), cuts 50.9%-84.5% of reader visual tokens across XFUND, MP-DocVQA, and zero-shot English FUNSD given OCR/layout boxes (96.43% Band Hit@1; 0.0% wrong-field recovery), and attains 0.8755 ANLS and 81.83% isolated answer-page accuracy on the 5,019-question ICDAR RRC MP-DocVQA hidden test server (2026-11-26 snapshot, numerically placing #5). Furthermore, its null-anchored listwise calibration variant (Null-Cal) enables zero-tuning $τ=0$ abstention on MRAG-Bench (57.58% accuracy, -12.5% visual tokens) and reaches 0.8714 Top-2 ANLS on MP-DocVQA val.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 2. Priced, not passed: what accounting agents actually lose in a SPED-native audit environment

- **ArXiv ID**: [2611.41804v1](https://arxiv.org/abs/2611.41804v1)
- **作者**: Caio Theodoro, Matheus Theodoro
- **发布时间**: 2026-12-01
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2611.41804v1](https://arxiv.org/pdf/2611.41804v1)
- **相关度评分**: 10/10

#### 英文摘要

Agent evaluations usually score tasks as passed or failed, while economic errors are priced asymmetrically in currency. malha generates a synthetic Brazilian company's complete fiscal year---NF-e XMLs, double-entry journal, trial balances, rendered scanned source documents, and statutory ECD and EFD-Contribuições filings---injects defects from a frozen taxonomy, re-derives downstream artifacts for consistency, and prices an agent's audit in expected statutory loss under Lei 8.218/1991. The oracle recomputes artifact evidence rather than trusting agent output. Three studies are reported. v1 rows are exploratory because the pre-correction filesystem exposed defect metadata in world.json. In corrected v2/v2.1, deterministic-first architecture, a read-only SQL index, a fail-closed ledger, and scan pixels improve hybrid agents over the original malha_rules floor, but a stronger deterministic floor, ocr_rules_book4, remains cheaper than every measured agent. v2.2 regenerates the pool with a defect-independent scan inventory, adds stateless transcription floors and a rules-plus-agent hybrid, and is explicitly exploratory because its oracle guard failed even though every registered cell completed. On that pool, earlier scan claims did not replicate, the hybrid's apparent mean advantage is fragile and driven by many false positives, and a VLM-transcriber-plus-rules pipeline is cheaper than the hybrid. On a subtle-wording slice, the registered H5 contrast favors the text agent, but the margin is dominated by one delivery-stamp date-format class rather than semantic wording; without that class the contrast is not resolved. Overall, malha does not show agents exceeding strong deterministic automation. Separate 8B SFT/GRPO results are diagnostic only.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 3. AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding

- **ArXiv ID**: [2611.41129v1](https://arxiv.org/abs/2611.41129v1)
- **作者**: Yiming Xu, Eric López, Artemis Llabrés, Maximiliano Hormazábal, Ernest Valveny...
- **发布时间**: 2026-11-30
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2611.41129v1](https://arxiv.org/pdf/2611.41129v1)
- **相关度评分**: 10/10

#### 英文摘要

Long document understanding remains challenging for Vision-Language Models (VLMs) due to the need to locate relevant information across dozens of pages with diverse content types like text, tables, and figures. Existing embedding-based retrieval methods can miss relevant pages when the query-evidence relation is compositional. Embedding-free approaches avoid this by feeding all pages to VLMs, but incur high inference cost. Neither exploits the inherent hierarchical structure of documents for efficient navigation. In this paper, we propose AdaNav, an adaptive tree-based navigation framework for visual question answering in long documents. AdaNav constructs a multimodal document tree that hierarchically organizes sections, pages, and visual elements, enabling structured navigation without embedding retrieval models. We design the navigator to adapt the retrieval granularity to the question ensuring that content queries navigate from sections to pages in a coarse-to-fine manner. To support this, we build a multi-agent system with a question router and specialized navigators that differ in their action spaces, enabling traversal of the multimodal tree at the appropriate granularity. Experiments on MMLongBench-Doc demonstrate that AdaNav outperforms existing open-source VLM-based agent systems by over 5% accuracy without requiring embedding models. Compared to embedding-free approaches, AdaNav retrieves fewer pages through tree-structured navigation. Our results show that heterogeneous tree representations with query-adaptive navigation offer an effective alternative to both paradigms for multimodal long document understanding.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 4. Explaining Length Extrapolation Across Attention Architectures

- **ArXiv ID**: [2611.40623v1](https://arxiv.org/abs/2611.40623v1)
- **作者**: Xinying Hu, Xiang Hu, Xinyu Wei, Kewei Tu
- **发布时间**: 2026-11-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2611.40623v1](https://arxiv.org/pdf/2611.40623v1)
- **相关度评分**: 10/10

#### 英文摘要

Long-context modeling supports document understanding and long-horizon interaction. Selective access to the key-value cache offers one way to process very long contexts, with recent methods enabling retrieval far beyond the training window. However, poor length generalization in attention limits the context length over which models can reliably retrieve information. Although prior work has improved extrapolation through positional encoding, attention scaling, and sparse retrieval, some methods remain limited in range. What enables some attention architectures to retrieve evidence reliably far beyond the training window remains unclear. Through controlled comparisons of positional encodings and attention architectures, we jointly analyze positional generalization, attention entropy stability, and evidence retrieval accuracy to explain the observed extrapolation gaps. First, our probes suggest that a model without explicit positional encoding can still overfit to absolute-position patterns learned within the training window. Second, we find that architectures using the same positional encoding can maintain similarly stable attention entropy yet differ sharply in how highly they rank the required evidence. Third, our comparisons within a single architecture show that changing the positional encoding affects both entropy drift and evidence ranking at longer lengths. These findings explain how positional generalization, attention stability, and evidence selection jointly support reliable retrieval far beyond the training window.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 5. PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation

- **ArXiv ID**: [2611.40655v1](https://arxiv.org/abs/2611.40655v1)
- **作者**: Yuxiang Jiang, Cong Guo, Ke Lin, Youzheng Wu, Xiaodong He
- **发布时间**: 2026-11-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2611.40655v1](https://arxiv.org/pdf/2611.40655v1)
- **相关度评分**: 10/10

#### 英文摘要

Creative image editing has two failure modes: an output can satisfy every instruction and still look dull, or look striking and lose the person's identity. Existing editing datasets mostly cover atomic operations, so they rarely capture recurring creative patterns. We build PlaySyn-100K, 105,724 reference-guided samples from patterns mined from about 1.5M real edits. For each pattern, we record a CreativeDNA (visual hook, contrast, story, required edits, and reference roles) and turn it into a CreativeBrief that fixes what must change and what must be preserved. We instantiate each brief with new references, generate candidates, and keep only those that pass fidelity, identity, anatomy, OCR, and quality checks. PlayBench adds 2,050 frozen tasks with Pointwise hard gates and position-randomized Pairwise comparison. On PlayBench, MOSS-Image-Edit-PlaySyn and Qwen-Image-2.1-PlaySyn-LoRA are both preferred over Qwen-Image-2.1 for image quality and interestingness. Mining real edits for reusable patterns, rather than using the raw interactions as training pairs, is therefore a useful source of supervision for creative editing.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 6. Train Once, Transfer Where? Better Alignment Does Not Mean Better Probe Transfer

- **ArXiv ID**: [2611.41870v1](https://arxiv.org/abs/2611.41870v1)
- **作者**: Engin Deniz Alpman, Hüseyin Oktay Altun
- **发布时间**: 2026-12-01
- **分类**: cs.LG, cs.CL, cs.CR
- **PDF**: [https://arxiv.org/pdf/2611.41870v1](https://arxiv.org/pdf/2611.41870v1)
- **相关度评分**: 10/10

#### 英文摘要

Linear probes on large language model activations are cheap monitors for safety, truthfulness, and prompt injection, but normally require retraining when models change. We ask whether a read-only probe trained on one model can transfer to another from unlabeled text. Across six models from four families (Qwen, Gemma, Llama 3.1, OLMo 3; 30 directed pairs), probes mapped via a 600-sentence SQuAD Orthogonal Procrustes rotation retain 95%-99% of matched native above-chance AUROC on input-property tasks (hh-rlhf, XSTest, MATH-500) and fold into a single dot product with zero extra VRAM. Transfer degrades on behavioral sycophancy (where counter-bias drops reflect label disagreement), 4K indirect injection, and adaptive evasion. Two findings stand out. First, a zero-hyperparameter mean-shift (difference-of-means) probe transferred best on all four mechanism tasks and matched or beat source-CV L2-logistic regression. Second, better alignment does not mean better transfer: whitened rotations hurt transfer at $N = 600$, and Ridge, Kernel Ridge, and MLPs beat even Scaled Procrustes in $R^2$ and cosine yet trail in transfer at every $N$ up to 20,000. Multi-source averaging closes 38%-46% of remaining non-ceiling gaps without target labels, and held-out in-domain XSTest calibration yields 4.8% false alarms at 82% unsafe recall.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 7. QFrBLiMa: a Quebec French Benchmark of Regional Linguistic Markers

- **ArXiv ID**: [2611.41884v1](https://arxiv.org/abs/2611.41884v1)
- **作者**: Nasma Chaoui, Richard Khoury
- **发布时间**: 2026-12-01
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2611.41884v1](https://arxiv.org/pdf/2611.41884v1)
- **相关度评分**: 10/10

#### 英文摘要

Recognizing regional linguistic variation is essential for developing language technologies that account for the diversity of language use. We introduce QFrBLiMa, a contrastive benchmark for evaluating the recognition of documented regional associations of linguistic markers in Quebec French and Metropolitan French. Grounded in the Grand dictionnaire terminologique, it comprises 1,205 sentence pairs covering 241 linguistic markers across 12 thematic categories. We evaluate two widely used classification strategies: zero-shot prompting of large language models (LLMs) and supervised fine-tuning of BERT-family classifiers. Our experiments involve eight LLMs and five encoders fine-tuned using a separate corpus of 938,484 labeled text samples. Under their respective evaluation protocols, Gemini achieves the highest LLM order-robust accuracy (93.53%), while CamemBERT achieves the highest encoder strict pairwise accuracy (72.45%). The two strategies exhibit complementary recognition patterns. Our analyses show that stronger preferences do not necessarily accompany higher accuracy, candidate order substantially affects several LLMs, and source-based classification transfers imperfectly to regional lexical recognition. Moreover, identifying the relevant variants does not guarantee correct regional attribution. These findings motivate dedicated contrastive evaluation of regional linguistic knowledge beyond general multilingual capabilities. The methodology can be adapted to other linguistic varieties. The benchmark, code, and experimental results are publicly available on GitHub, and the benchmark and five fine-tuned classifiers are available on Hugging Face.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 8. Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context

- **ArXiv ID**: [2611.41874v1](https://arxiv.org/abs/2611.41874v1)
- **作者**: Ben Krause
- **发布时间**: 2026-12-01
- **分类**: cs.CL, cs.LG
- **PDF**: [https://arxiv.org/pdf/2611.41874v1](https://arxiv.org/pdf/2611.41874v1)
- **相关度评分**: 10/10

#### 英文摘要

Millie 2 runs a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM. At that length, its compressed weights and attention data occupy 69.5 GB. On an iPhone 18 Pro, it generates 14.1 tokens/s at short context and 9.9 tokens/s when answering a question about a million-token document. Millie 2 streams model weights by predicting which experts a layer will use and favoring experts whose weights are already in RAM. We propose Residency-Biased Attention (RBA) for streaming attention data. Millie 2 uses an earlier layer's state to score a compact index of the full history, giving a bonus to blocks whose keys and values are already in RAM. The model fetches missing blocks while earlier layers compute. The destination layer then computes attention with the per-token keys and values of its selected blocks. To recover model quality, we keep the compressed weights fixed and train their shared scales under the same expert-selection constraints used on the phone. The resulting model scores close to its parent across reasoning, coding, instruction-following, and agentic benchmarks. We also evaluate browser and Android agents with model inference on the phones. These methods make it practical to run a large language model at long context on a phone even when its compressed weights and attention history together far exceed the phone's RAM.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 9. MExAS: Measuring Exhaustive Agentic Search

- **ArXiv ID**: [2611.41869v1](https://arxiv.org/abs/2611.41869v1)
- **作者**: Lyuxin David Zhang, Dan Roth, Tomer Wolfson
- **发布时间**: 2026-12-01
- **分类**: cs.AI, cs.IR
- **PDF**: [https://arxiv.org/pdf/2611.41869v1](https://arxiv.org/pdf/2611.41869v1)
- **相关度评分**: 10/10

#### 英文摘要

Language model-powered agents have become a popular approach to querying document corpora, providing users with easy access to vast amounts of data. However, prior work on agentic search has largely overlooked the problem of exhaustive search: identifying every relevant answer within a large-scale corpus. This setting is particularly important in high-stakes domains such as law and medicine, where failing to retrieve even a single relevant legal case or treatment option can have serious consequences. To address this gap, we introduce MExAS, a benchmark for systematically evaluating the exhaustive search capabilities of agents. MExAS introduces exhaustive search tasks over 10 corpora in fact-checking, programming, law, and medicine. Using MExAS, we evaluate the performance of frontier search agents built with the Codex and Claude Code harnesses. Our results show that all agents struggle on exhaustive search tasks, with the top performing Opus 5.5 reaching just 64.4% F1. Importantly, our analysis reveals misleading behavior, as Codex agents rarely acknowledge that their results may be incomplete even when reviewing less than 50% of the corpus. These findings underscore the limitations of existing agents in tackling exhaustive search tasks. Our codebase and data are publicly available at: https://huggingface.co/datasets/CogComp/MExAS

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 10. Nothing Is Harder Than Nothing, Until You Write It Down: Absence Conventions in Stateful Tool Use

- **ArXiv ID**: [2611.41768v1](https://arxiv.org/abs/2611.41768v1)
- **作者**: Marek Šuppa, Jaroslav Kopčan
- **发布时间**: 2026-12-01
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2611.41768v1](https://arxiv.org/pdf/2611.41768v1)
- **相关度评分**: 10/10

#### 英文摘要

When a tool updates a record, leaving a field out can keep it unchanged or reset it to a default. LeaveItOutBench tests how large language models (LLMs) handle omitted fields, empty or falsy values, explicit null and values that match the default in stateful function calling. Each task pair changes one update rule for the same request, schema and target state. Models write one JSON call as text. We score the full state after the call and distinguish stored values from inherited defaults. When the tool description leaves the rule unstated, both tasks use the same prompt. Across five pre-registered models and 120 held-out task families, exact accuracy was 76.2% under conventional rules and 49.5% under reversed rules, a gap of 26.7 points. On the 32 omission families, accuracy was 76.9% when omission kept the field unchanged and 3.8% when it reset the field to a default. Defining the operations and adding a rule table raised accuracy under reversed rules by 39.8 percentage points without worked examples and 43.7 with them. Three later models from two vendors also showed a gap under the short description. In a follow-up on Qwen3-14B alone, two interfaces with explicit operations gained 5.8 and 6.7 points over full documentation. Both fell short of the pre-registered eight-point threshold.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 11. FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work

- **ArXiv ID**: [2611.41685v1](https://arxiv.org/abs/2611.41685v1)
- **作者**: Zheng Jiang, Fang Niu, Yong Yan, Fangzhou Xiong, Xinjie Lin...
- **发布时间**: 2026-12-01
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2611.41685v1](https://arxiv.org/pdf/2611.41685v1)
- **相关度评分**: 10/10

#### 英文摘要

LLM agents are increasingly asked to carry out professional work rather than answer questions about it. Real assignments often require agents to continue existing work under evolving requirements and coordinate information across heterogeneous resources. Existing benchmarks capture these demands only partially, leaving the limitations of current agents insufficiently understood. We characterize six cowork challenges along temporal and spatial axes: work continuation, long-horizon execution, dynamic adaptation, requirement discovery, cross-resource dependency, and multimodal grounding. We present FrontierCowork, a benchmark of 120 tasks spanning office documents, communication, research, engineering, business operations, and media design. Each task is constructed from expert requirements and authentic materials and requires a usable professional deliverable, such as a working spreadsheet or an editable design project. Reproducible environments and validated scoring procedures support consistent comparisons across systems, with hidden verifiers assessing deliverables and independent model-based review reserved for qualities that cannot be checked programmatically. Across ten frontier systems, the strongest achieves only 58.2 out of 100 and remains below 60 in four of the six domains.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 12. ABAQUS: The Quantitative Language Resource Index

- **ArXiv ID**: [2611.41563v1](https://arxiv.org/abs/2611.41563v1)
- **作者**: Jana Massoud, Sina Ahmadi
- **发布时间**: 2026-12-01
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2611.41563v1](https://arxiv.org/pdf/2611.41563v1)
- **相关度评分**: 10/10

#### 英文摘要

Despite the widespread invocation of "low-resource" in natural language processing (NLP), the term remains a vague and inconsistent measure of a language's actual standing, obscuring the vast asymmetries in available technological and linguistic artifacts. This paper introduces ABAQUS, a quantitative resource index that evaluates 8,168 languages documented in Glottolog across six dimensions: corpora, models, benchmarks, grammars, dictionaries, and parallel data. By combining these dimensions into a continuous, reconfigurable composite score, ABAQUS moves beyond coarse binary classifications to offer a fine-grained, transparent measure of language resource availability. Our findings reveal a heavily right-skewed landscape where nearly three-quarters of languages have effectively no presence in contemporary NLP artifacts, while highlighting languages whose practical resource availability exceeds their perceived standing. Validating the index against downstream performance on five tasks, we find that individual dimensions are strongly task-diagnostic, while the composite best serves as a landscape-level summary rather than a per-task predictor. ABAQUS provides a robust quantitative foundation for situating languages within the current technological ecosystem and identifying critical gaps for future development.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 13. SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications

- **ArXiv ID**: [2611.41210v1](https://arxiv.org/abs/2611.41210v1)
- **作者**: Hyeonseok Kang, Hyuk Namgoong, Jaewon Heo, Sangkeun Jung
- **发布时间**: 2026-11-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2611.41210v1](https://arxiv.org/pdf/2611.41210v1)
- **相关度评分**: 10/10

#### 英文摘要

A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one unit. Existing resources align only part of that unit: a published chart is paired with a caption, a data table, or code, while the finding it supports is left outside the instance. To align the unit as a whole, we introduce SciChartAlign, a dataset of 4,342 charts from 2,336 published NLP papers that aligns each source chart and caption with a reconstructed data table, executable Python code, rendered chart, visual style metadata, and an author-written finding. Paper-native components are kept distinct from metadata proposed by three multimodal large language models and curated by human experts for visual fidelity and chart-finding consistency. External evaluation reproduces the curated rendered chart with 0.812 accuracy, and 83.19% of non-selected candidate findings are semantically covered by the curated finding. Across chart data extraction, chart explanation, and retrieval-augmented chart-to-code generation, dataset examples improve chart-to-table extraction and caption-style explanation, and retrieving findings together with code attains the highest LLMScore (0.7624) and the lowest execution error rate (0.1295). SciChartAlign thus aligns reproducible visual evidence with author-written messages in published NLP papers.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 14. Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation

- **ArXiv ID**: [2611.41909v1](https://arxiv.org/abs/2611.41909v1)
- **作者**: Xu He, Runqi Wang, Hejia Chen, Jiaming Zhang, Haoxian Zhang...
- **发布时间**: 2026-12-01
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2611.41909v1](https://arxiv.org/pdf/2611.41909v1)
- **相关度评分**: 10/10

#### 英文摘要

Streaming interactive video generation enables users to dynamically guide evolving video narratives through successive text instructions. However, existing causal video diffusion models often struggle with implausible cross-event transitions and repetitive within-event behaviors, lacking explicit semantic reasoning and long-horizon planning. We introduce Semantic Forcing, a streaming framework that integrates high-level semantic evolution modeling into causal video synthesis. An autoregressive language model planner continuously predicts spatiotemporally aligned visual semantic tokens, with context-aware chain-of-thought reasoning to bridge incoming instructions with evolving visual context. In parallel, a causal diffusion transformer renderer synthesizes video chunks from streaming semantics, leveraging semantic-guided memory retrieval for long-range consistency. To support training, we construct EventVid, an event-centric dataset comprising 2.5M single-event and 245K multi-event videos with fine-grained annotations. Experiments demonstrate superior semantic coherence, instruction following, and visual quality over existing streaming approaches.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---

### 15. RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement

- **ArXiv ID**: [2611.41908v1](https://arxiv.org/abs/2611.41908v1)
- **作者**: Xueyi Liu, Haozhe Cui, Xizhe Feng, He Wang, Li Yi
- **发布时间**: 2026-12-01
- **分类**: cs.RO, cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2611.41908v1](https://arxiv.org/pdf/2611.41908v1)
- **相关度评分**: 10/10

#### 英文摘要

Simulation-trained policies can fail entirely on real robots when dexterous manipulation requires precisely timed forces and contact transitions, even after actuator, delay, and contact calibration. We present a three-stage framework that advances such policies from zero success to reliable execution across ten pen-spinning tasks spanning rapid motion, changing frictional contacts, and geometrically constrained finger gaiting. The framework uses real-world experience to improve both the training simulator and the deployed controller. Offline human guidance and coarse-physics-guided analysis identify targeted corrections, which we optimize through physical trials to establish initial success. The resulting trajectories support learning a hybrid simulator with shared per-contact neural compensation, reducing contact-model mismatch and enabling policy refinement in simulation. The refined controller provides a stronger high-frequency feedback base, while its rollouts define a structured action representation for learning coordinated residual sequences through real-world reinforcement learning. This enables direct real-world optimization without further dynamics-model refinement. Across six dynamic and four slower tasks on two hand embodiments, mean success rises from 0% to 98% over 50 trials per task (all $\geq 90\%$, nine $\geq 96\%$, six 100%). Sustained rotation exceeds 20 minutes on selected tasks and 30 minutes ($268π$ radians) beyond pen spinning. Selected policies partially generalize zero-shot to new objects; 250-500 additional real-world rollouts yield 96-100% success on seven variants and 16+ minutes of continuous rotation on an eighth. These results suggest a practical sim-to-real path from zero success under direct transfer to reliable real-world execution of challenging, dynamic, contact-sensitive dexterous skills. Website: https://robopser.pages.dev/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - {"error":{"message":"Authentication Fails, Your api key: ****e78f is invalid (re

---
