# OCR arXiv Daily Pro — 2026-12-24

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-23 09:10 - 2026-12-24 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 203e914b-fd

---

## 📄 论文详情

### 1. The Augsburger Zechzettel Dataset: Evaluating Handwritten Text Recognition Beyond Error Rates

- **ArXiv ID**: [2612.38585v1](https://arxiv.org/abs/2612.38585v1)
- **作者**: Fabio Mariani, Helmut Graser, B. Ann Tlusty, Annemarie Friedrich
- **发布时间**: 2026-12-23
- **分类**: cs.CV, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.38585v1](https://arxiv.org/pdf/2612.38585v1)
- **相关度评分**: 10/10

#### 英文摘要

Purpose. Handwritten text recognition (HTR) enables large-scale access to historical manuscripts, but recognition performance can deteriorate when models encounter handwriting styles and linguistic patterns that differ from those seen during training. Aggregate error rates quantify recognition performance but provide limited insight into how errors vary across such characteristics or whether model confidence reliably reflects these differences. Methods. We introduce the Augsburger Zechzettel ("drinking slips") Dataset, comprising 471 manually reviewed sixteenth-century document images and 3,259 aligned text lines. Constructed through a human-in-the-loop workflow, the dataset combines expert transcriptions with a taxonomy of handwriting styles and linguistic characteristics. Using our new resource, we test TrOCR, a transformer-based HTR model, fine-tuned on existing transcribed historical German manuscripts, performing an in-depth evaluation of character error rate (CER) and model confidence. Results. Our new heterogeneous dataset is highly challenging: corpus-level CER increases from 0.0669 on the in-domain reference test set to 0.2711 on the Zechzettel data. Line-level confidence shows relatively close aggregate agreement with observed character accuracy, yet CER and confidence vary across characteristics captured in the dataset's metadata. Lines described as difficult to read exhibit higher error and lower confidence, whereas nonstandard linguistic forms and spans associated with person and location names show lower confidence despite similar or lower observed mean error. Conclusion. These findings show that confidence scores extracted from TrOCR do not uniformly reflect recognition difficulty and highlight the importance of considering historically meaningful characteristics such as writing practices and linguistic variation when interpreting HTR confidence scores.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a6d8df39-e1

---

### 2. Inthanon OCR: Thai Document and Handwriting Recognition with a 0.85B-Parameter Model

- **ArXiv ID**: [2612.39360v1](https://arxiv.org/abs/2612.39360v1)
- **作者**: Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, Phatthanasak Kraiduang, Kritpawit Soongswang...
- **发布时间**: 2026-12-23
- **分类**: cs.CL, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.39360v1](https://arxiv.org/pdf/2612.39360v1)
- **相关度评分**: 10/10

#### 英文摘要

We describe Inthanon OCR, a vision-language model with 853M parameters that reads Thai documents, Thai handwriting and marked regions of a page. It is the open parser OvisOCR3, fine-tuned on public, synthetic and private school data and then trained with three small rounds of reinforcement learning. On ThaiOCRBench, with small images enlarged for all systems, it scores 69.02, against 49.85 for OvisOCR3 and 63.00 for Typhoon OCR 2 2B, which has 2.6 times as many parameters. The lead over Typhoon is 6.03 points (95% confidence interval 4.74 to 7.29), or 4.84 (3.62 to 6.05) when the HTML tables of both have the same line layout. About half of the 6.03 points comes from two key information tasks for which we wrote training questions in the style of the benchmark. In page parsing we find no clear gain over the base model. On the Thai pages of MDPBench Inthanon OCR scores 86.5 and OvisOCR3 85.9, and on the Thai pages of SEA-DocBench the errors are 0.086 and 0.083; neither difference is significant. On OmniDocBench it scores 95.54, below the 96.04 of OvisOCR3, and on olmOCR-bench 83.2, below OvisOCR3 (83.8) and Typhoon (84.8). It is ahead of Typhoon on MDPBench, OmniDocBench and SEA-DocBench, but on the Thai pages of MDPBench alone that lead is not significant. The final model missed one of the limits we had set on our own test pages. We kept it as an exception, decided before we knew its public scores. We report what helped and what did harm in training, including a reward that taught the model to write tables where there are none. ThaiOCRBench guided the whole development, so its scores are development results and not results on an unseen test.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7bc1bac8-8d

---

### 3. BatonKV: Full-FOV Visual KV Group Selection for Unseen Multi-Turn Queries in Vision-Language Models

- **ArXiv ID**: [2612.39449v1](https://arxiv.org/abs/2612.39449v1)
- **作者**: Xiyao Wang, Peijiang Yuan, Haoran Wang, Feng Su
- **发布时间**: 2026-12-24
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.39449v1](https://arxiv.org/pdf/2612.39449v1)
- **相关度评分**: 10/10

#### 英文摘要

Compressing a vision-language model's visual key-value (KV) cache before subsequent questions arrive can discard fine-grained details needed in later turns. BatonKV allocates visual KV along the grouped-query attention (GQA) head dimension: a static binary mask retains every visual position on selected KV groups and four uniform spatial anchors on remaining groups, keeping all text KV intact with zero online selection overhead. To select groups offline from 24 GUI and 24 document answer-only probes, we analyze pre-softmax (1-m) sensitivity attenuation in GQA group sums, avoid it via post-softmax interpolation, and decompose deployment binarization cost into continuous loss plus hard Top-K projection error. On Qwen3-VL-32B-Instruct under a unified four-task unseen-query follow-up average, BatonKV attains 83.23 (two-round reference) and 83.75 (one-round primary) versus 83.78 for Full KV at 25% groups (~25.5% visual KV), beating Task-KV (+49.30 pp), KVzip (+35.83 pp), Ada-KV (+24.01 pp), official SynthDoG-1000 SparseMM (+14.71 pp), and DuoAttention-Text (+8.40 pp). At 15% groups (77/512), BatonKV reaches 81.42 (82.06 joint one-round), surpassing our fast zero-gradient variant (BatonKV-AttnMass) by +4.75 pp on 32B and +18.01 pp on 8B (p=0.0001). Across 12 masks on 80 GUI and 100 strictly disjoint OCR pairs, counterfactual transplantation predicts held-out 15% Macro-4 (r=0.901, p=0.0005) and out-of-distribution OSWorld-G (r=0.934). Under strict per-image physical INT8 <=-byte budgets (0/350 violations), reallocating saved cache to higher resolution boosts 32B grounding by +28.5 pp on OSWorld-G and +50.0 pp on ScreenSpot-Pro (p=0.0001), while gains narrow on coarse semantic benchmarks and hybrid architectures.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7326ecb4-8e

---

### 4. FormaMem: Quality-Cost Trade-offs in Mixed Text-Image Memory

- **ArXiv ID**: [2612.38334v1](https://arxiv.org/abs/2612.38334v1)
- **作者**: Alvin Liu, Cheng Zhou, Yingchun Li, Amy Song, Leong He...
- **发布时间**: 2026-12-23
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.38334v1](https://arxiv.org/pdf/2612.38334v1)
- **相关度评分**: 10/10

#### 英文摘要

Long memory banks increase the input cost of question answering. DeepSeek-OCR demonstrates the feasibility of compressing text through visual encoding. Building on this finding, we ask whether combining text and images improves the quality-cost trade-off for question answering. We present FormaMem, a framework that retains every memory unit exactly once and fixes its representation before future questions are known. We compare text, image, and mixed inputs within a single request, evaluating fixed layouts and calibrated selection policies using answer quality and complete native input cost. Experiments across models and QA workloads reveal distinct trade-offs. On HotpotQA-derived memories, a calibration-selected fixed mixture with MiniCPM-V-4.5 improves answer F1 over both all-text and all-image inputs while using 53.5% fewer input tokens than all-text. Other tested models exhibit length-dependent text/image crossovers or continue to favor text. Simple fixed mixtures and length-based policies remain competitive with more flexible routing, and token savings do not imply faster execution. These findings support mixed text-image memory as a useful but conditional representation option, whose value depends on the model and workload.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: dfebc7e1-50

---

### 5. Marlin: Recurrent KV Memory for Looped Language Models

- **ArXiv ID**: [2612.39723v1](https://arxiv.org/abs/2612.39723v1)
- **作者**: Konstantinos Sarantinos, Gregory Sarantinos
- **发布时间**: 2026-12-24
- **分类**: cs.CL, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.39723v1](https://arxiv.org/pdf/2612.39723v1)
- **相关度评分**: 10/10

#### 英文摘要

Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden states onto the input embedding manifold via differentiable soft decoding. Phase 2 writes them into virtual prefix KV slots after the start token so subsequent loops resolve the second hop without CoT. Ablations confirm both components are necessary for post-hoc adaptation. Raw hidden states in identical prefix slots yield zero accuracy, and retrofitting in-place DiscoLoop during brief fine-tuning reaches only 1.7 to 3.7%. Across four open-weight looped models, brief Marlin fine-tuning raises unseen accuracy to 95.5 to 99.6% with 96 to 100% causal swap flips, and single-slot Marlin reaches 85.2% on Ouro without bridge supervision. Overwriting one fixed register on Markovian chains maintains 100% zero-shot accuracy up to 100 hops after short-chain training. On unseen Wikipedia relations, Marlin raises conditioned composability to 83.0%, increases $e_1$-masked real-entity swap sensitivity, and lowers WikiText-2 perplexity. On short prompts on an H100 GPU, four-slot decoding runs 6.3 to 7.0x faster than fixed 24-token CoT. We also document limits on GSM8K, CRUXEval, low-data Greek, sparse SOCRATES coverage, and unmasked Wikipedia swaps. Once equipped with manifold-aligned recurrent KV memory, pretrained looped Transformers execute multi-hop reasoning without explicit CoT.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3ba14bae-4c

---

### 6. FiT-QA: A Crop-Calendar Visual Question Answering Resource for Agricultural Document Understanding

- **ArXiv ID**: [2612.38426v1](https://arxiv.org/abs/2612.38426v1)
- **作者**: Kosuke Takahashi, Hayato Aida, Kazuki Miyawaki, Sumire Nakagawa, Yasutomo Kimura...
- **发布时间**: 2026-12-23
- **分类**: cs.CV, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.38426v1](https://arxiv.org/pdf/2612.38426v1)
- **相关度评分**: 10/10

#### 英文摘要

Crop calendars are central to agricultural planning, but they are difficult for visual document QA because tables, figures, notes, and time-dependent operations are densely combined on a page. We present FiT-QA (Figures and Tables Question Answering), an image-grounded visual question answering resource for crop calendars. FiT-QA is designed to make two aspects of agricultural document understanding explicit: localized reading and integrated reasoning. It contains (1) easy-QA, where automatically generated QA pairs are manually edited and verified to balance scale and quality, and (2) difficult-QA, where QA pairs are manually authored from scratch to require multi-region reasoning. The dataset includes 1,941 Japanese QA pairs over 655 page images from 609 crop-calendar documents, with evidence regions for each item. Human evaluation of three strong VLMs reveals a consistent difficulty gap: mean scores are 0.861-0.909 on easy-QA but only 0.388-0.629 on difficult-QA. Further analysis identifies temporal reasoning, larger evidence regions, and multi-step calculation as major bottlenecks. FiT-QA provides a practical resource for studying evidence selection and document-structured reasoning in agricultural visual document QA.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4fd10706-c6

---

### 7. Composed Document Image Retrieval via Edit-Localized Patch Prediction

- **ArXiv ID**: [2612.38339v1](https://arxiv.org/abs/2612.38339v1)
- **作者**: Samyak Rawlekar, Yuanwei Wu, Zhiyuan Ruan, Paribesh Regmi, Pallav Patel...
- **发布时间**: 2026-12-23
- **分类**: cs.CV, cs.IR, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.38339v1](https://arxiv.org/pdf/2612.38339v1)
- **相关度评分**: 10/10

#### 英文摘要

Composed image retrieval (CIR) uses a reference image and a short modification text to retrieve a target image. Existing CIR benchmarks pair separately collected images of natural scenes or fashion products, with text describing their differences. We study composed document image retrieval, where the target is a edited version of the reference, with page elements added, removed, replaced, moved, or restyled. We introduce CDocIR, the first benchmark for this setting, with 22,925 triplets, each containing a reference image, modification text, and a target image, built from public documents across five classes. For evaluation, the galleries include same-source distractors with different edits, requiring methods to distinguish versions of the same document. On CDocIR, the reference image alone is a strong baseline, while text alone performs poorly but improves retrieval when paired with the reference. Benchmarking existing CIR methods and multimodal large language models (MLLMs) shows that methods combining the image and text into a single query embedding struggle to distinguish edited document versions. Building on these findings, we propose EditPointer, a baseline which uses the text to predict how each reference patch feature should change. An edit gate gives greater weight to patches with larger predicted changes, and relative-edit matching favors candidate patches that match the predicted features more closely than the original ones. With a frozen CLIP encoder and 1.84M trainable parameters, EditPointer achieves 60.1 R@1, exceeding the strongest trained CIR method and zero-shot MLLMs by 4.8 and 7.1 points, respectively. The gate also supports sparse scoring and post-hoc delta-consistency reranking, which reaches 62.3 R@1 with hubness correction.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 91d8617a-0d

---

### 8. ALBUM: Asset Localization By Unified Matching

- **ArXiv ID**: [2612.39740v1](https://arxiv.org/abs/2612.39740v1)
- **作者**: Huachen Gao, Xin Zhang, Youjia Zhang, Sibo Wu, Wending Zhou...
- **发布时间**: 2026-12-24
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.39740v1](https://arxiv.org/pdf/2612.39740v1)
- **相关度评分**: 10/10

#### 英文摘要

We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a shared instance representation for asset retrieval and layout estimation. It matches this representation with candidate references to select an asset, then uses the selected asset's canonical references to estimate its layout. Inference requires no per-scene optimization, and scene and asset features can be reused across queries. This reference-based design allows users to replace the asset library at inference time without fine-tuning the model. To train the model, we augment existing datasets with 6,961 curated textured assets and 100K constructed scene layouts. On ALBUM-Bench, our method improves exact-asset recognition over retrieval baselines and layout accuracy over generative and pose-estimation baselines. On Scan2CAD, given ground-truth point prompts and scene-specific CAD candidates, our model achieves 42.7\% class-averaged and 48.4\% instance-averaged alignment accuracy. Qualitative results on Replica, 3D-FRONT, and ScanNet++ further demonstrate generalization to unseen scenes and assets with user-provided libraries. Project page: https://gaohchen.github.io/ALBUM

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4d113707-26

---

### 9. Auditing language models trained to deny their behaviors: What statement likelihoods reveal

- **ArXiv ID**: [2612.39708v1](https://arxiv.org/abs/2612.39708v1)
- **作者**: Yosef Sokol
- **发布时间**: 2026-12-24
- **分类**: cs.LG, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.39708v1](https://arxiv.org/pdf/2612.39708v1)
- **相关度评分**: 10/10

#### 英文摘要

Developers and auditors need to detect behaviors that language models were trained to deny. Current auditing techniques typically require either prompting the model to generate revealing text or accessing its internal activations. We present a black-box method that requires neither, and we evaluate it in four preregistered experiments. Given a list of candidate hidden behaviors, we write one-sentence statements describing each one, compute the model's token log-probabilities for them relative to neutral control statements, and apply a fixed rule to select one candidate. We tested it on AuditBench, whose target models were adversarially trained to avoid confessing their hidden behavior. We derived a decision rule from an earlier experiment on the same models. With new statements, it identified the hidden behavior in 48/56 models (chance 1/14) and in 7/13 held-out variants of these models. In exploratory analyses, we measured each statement's probability relative to the base model. On this measure, statements of the hidden behavior scored higher than those of other behaviors when adversarial training used supervised fine-tuning. They scored lower when adversarial training used Kahneman-Tversky Optimization, which penalizes confessions. The rule takes this difference into account by selecting the highest-scoring candidate in the first case and the lowest-scoring in the second. We also tested a model outside AuditBench that was trained on documents describing 51 biases. We paired each bias with a matched bias that we invented, and in nearly all pairs, statements of the documented bias scored higher. The method requires both a reference, such as a set of other models, and a list of candidate behaviors, so it tests named behaviors and cannot discover others. It also does not distinguish between a behavior the model exhibits and one described in its training text.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 82ab2456-e5

---

### 10. Session Master Kit: Running a Long-Lived Autonomous Loop

- **ArXiv ID**: [2612.39690v1](https://arxiv.org/abs/2612.39690v1)
- **作者**: Leszek Sliwko
- **发布时间**: 2026-12-24
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.39690v1](https://arxiv.org/pdf/2612.39690v1)
- **相关度评分**: 10/10

#### 英文摘要

Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions persist: tasks, questions, and answers live in an append-only ledger, and a hook can hold compaction back while the master's handover note is out of date. Second, token use is managed through context limits, a short start load, a search index, and model tiers. One developer used the kit in four projects; 1,409 of the 1,498 tasks in the ledger were done at the time of the snapshot. Between two recorded periods, the average context per request of the main sessions fell from about 380k to 185k tokens. With the routine functions automated, a single master session coordinated several projects side by side. In recorded lookups, the index returned 19% less text than the first step of the agents' own text search for documentation and 61% less for code. A separate reviewer agent reported 331 candidate faults and missing tests in the first rounds of 21 review jobs, before release; in a blind trial, single reviews found more than one joint review.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d57d8b4d-d5

---

### 11. When the Data Pipeline Decides the Architecture: A Controlled Study of Mask Conditioning for Dermoscopic Lesion Classification

- **ArXiv ID**: [2612.39584v1](https://arxiv.org/abs/2612.39584v1)
- **作者**: Anastasia Agafina, Dmitry Ryabtsev, Hadi Saleh, Kamilla Gazizullina
- **发布时间**: 2026-12-24
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.39584v1](https://arxiv.org/pdf/2612.39584v1)
- **相关度评分**: 10/10

#### 英文摘要

Segmentation-then-classification is a common medical-imaging pipeline, justified in dermoscopy by a documented failure mode: classifiers latch onto background skin, rulers and ink marks instead of the lesion. A predicted mask should suppress those cues, yet the evidence is thin: few mechanisms, single runs, in-distribution data only. We compare twelve ResNet50 configurations: an image-only baseline, nine mask-conditioning mechanisms, and two pre-specified controls (a mask-free attention module, and a variant using the mask only inside augmentation), under two training-corpus configurations, three seeds, one internal and two external test sets, with paired lesion-level bootstrap CIs. Four results follow. First, on a homogeneous corpus, mask conditioning yields no reliable in-distribution gain, and mechanisms that erase image content cost up to 9.0 out-of-distribution AUROC. Second, the mask-free control outperforms the image-only baseline externally with single-source training data (+2.77, 95% CI [+0.99, +4.70]) and underperforms it with externally balanced data (-5.01, [-7.90, -2.42]): the sign of an architectural effect is set by a data-collection decision. Third, that balancing practice, a standard remedy for class imbalance, is invisible internally (-1.08, [-2.52, +0.30]) but costs 17.7 AUROC points externally and raises expected calibration error from 5.8 to 71.8, so any validation-chosen threshold is unusable. Fourth, the best out-of-distribution configurations are not the ones validation selects, and the mechanism it selects is significantly worse than a plain baseline externally; under honest selection, no mask-conditioning gain remains. We report all comparisons performed, distinguish pre-specified contrasts from post-hoc observations, and release the per-image predictions.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1ce086aa-8c

---

### 12. WorldVerse: Any Views To Compose, One World To Traverse

- **ArXiv ID**: [2612.39578v1](https://arxiv.org/abs/2612.39578v1)
- **作者**: Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin...
- **发布时间**: 2026-12-24
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.39578v1](https://arxiv.org/pdf/2612.39578v1)
- **相关度评分**: 10/10

#### 英文摘要

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organization, and consistent cross-view synthesis through three designs. First, frame-wise VAE latents and bidirectional joint attention decouple views from sequential clips to compose discrete, continuous, and hybrid layouts in one pass. Second, Rank-Based Rotary Positional Encoding (RankRoPE) replaces frame indices with pose ranks for trajectory smoothness, permutation invariance, and spatial memory across revisits. Third, unified 3D rendering guidance injects point-cloud or 3D Gaussian Splatting (3DGS) priors alongside Plücker rays and camera-only training to preserve generative priors across unobserved and corrupted regions. We further adapt WorldVerse into a 4-step autoregressive variant for streaming, long-horizon exploration. Experiments show that WorldVerse excels in single-image exploration with precise camera control and spatial memory, sparse-view novel view synthesis, and 3DGS enhancement. Our project page is available at https://world-verse.github.io.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1f97ec30-f9

---

### 13. E-LongRAG: Adaptive Post-Retrieval Filtering for Efficient Long-Context Retrieval-Augmented Generation

- **ArXiv ID**: [2612.39410v1](https://arxiv.org/abs/2612.39410v1)
- **作者**: Pranav Vinodh
- **发布时间**: 2026-12-24
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.39410v1](https://arxiv.org/pdf/2612.39410v1)
- **相关度评分**: 10/10

#### 英文摘要

Retrieval-Augmented Generation (RAG) faces a trade-off between preserving multi-document context and controlling inference cost. Short-passage retrieval (100-300 tokens) fragments multi-hop evidence, while LongRAG (~4,000-token chunks) improves recall at the cost of long prompts, high pre-fill latency, and distractor noise. We present E-LongRAG, a post-retrieval filtering pipeline that separates coarse retrieval from prompt construction. It combines multi-passage pooled dense indexing with Okapi BM25 via Reciprocal Rank Fusion (RRF), splits retrieved chunks into paragraphs scored by a 22M-parameter MiniLM cross-encoder, and filters them using a query-adaptive threshold $τ(q) = \max(τ_{\min}, μ_s - ασ_s)$ with cosine deduplication. On 200 HotpotQA validation queries with Qwen2.5-1.5B-Instruct, E-LongRAG cuts prompt length by 70%, lowers end-to-end GPU latency by 1.8x, preserves Exact Match (46.0%), and raises Answer Token F1 from 25.0% to 34.0%. In 8,000-token haystack tests across five depths, it keeps accuracy constant across all positions while running 2.95x faster. An optional 50% cascade pre-pruning step further cuts prompt length by 81% and reduces cross-encoder latency by 30%.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 376b933e-b6

---

### 14. myFineNER: A Fine-Grained Burmese NER Benchmark with Transformer Models and Multilingual LLM Evaluation

- **ArXiv ID**: [2612.39351v1](https://arxiv.org/abs/2612.39351v1)
- **作者**: Hein Min Thu, Phoo Phoo Thit, Pyae Bhone Moe, Aye Hninn Khine
- **发布时间**: 2026-12-23
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.39351v1](https://arxiv.org/pdf/2612.39351v1)
- **相关度评分**: 10/10

#### 英文摘要

Burmese Named Entity Recognition (NER) remains challenging due to limited annotated resources, ambiguous word boundaries, lack of capitalization, and fine-grained semantic distinctions. We introduce myFineNER, a fine-grained Burmese NER benchmark with parallel POS annotation, covering 18 entity types across formal news-style and spoken/colloquial Burmese. The corpus contains 4,918 sentences, labeled with an LLM-assisted pipeline and then corrected token-by-token by native speakers. Inter-annotator agreement on an independently labeled subset is high (Fleiss' $κ$ = 0.94). We benchmark CRF, BiLSTM-CRF, multilingual transformers, multi-task POS+NER transformers, and five prompt-based multilingual LLMs. Fine-tuned transformers perform best (XLM-R Large, 0.8319 micro-F1, 0.7492 macro-F1). POS features give small gains for the plain CRF model, while an auxiliary POS objective does not yield a statistically significant improvement in NER micro-F1 for the tested transformers. Among the LLMs, Gemini-2.5-Flash performs best but still scores below the best fine-tuned model; Gemma-4 follows, and the other three LLMs are much weaker. Traditional models lose sharply across the formal--spoken divide while transformers degrade much less, and remaining errors concentrate on fine-grained type distinctions and temporal-expression boundaries.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: b800fc37-ec

---

### 15. From Static Compression to Query-Adaptive Representation for Efficient Visual Document Retrieval

- **ArXiv ID**: [2612.39255v1](https://arxiv.org/abs/2612.39255v1)
- **作者**: Ao Zhou, Zechen Sun, Zhiwei Jiang, Zifeng Cheng, Haoru Chen...
- **发布时间**: 2026-12-23
- **分类**: cs.IR, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.39255v1](https://arxiv.org/pdf/2612.39255v1)
- **相关度评分**: 10/10

#### 英文摘要

Visual document retrieval aims to efficiently identify fine-grained query-relevant evidence from long and visually rich documents. Multi-vector retrieval models are effective at localizing such evidence through fine-grained late interaction, but storing and matching hundreds of vectors per page incurs substantial memory and computation costs. Existing compression methods reduce this overhead through pruning or merging, yet the resulting page representations are typically fixed during offline indexing and reused for all future queries. This creates a fundamental mismatch between query-agnostic compression and query-dependent retrieval, since different queries may rely on different semantic aspects of the same page. We propose \textbf{Query-Conditioned Reconstruction (QCR)}, a training-free framework that preserves compact reconstructable variation during indexing and instantiates query-specific page representations at retrieval time. QCR augments static compressed representatives with low-rank residual memory, selectively activates groups with high query-relevant reconstruction potential, and reconstructs query-conditioned vectors without accessing the original full multi-vector representation. A budgeted MaxSim-coverage objective further selects a compact set of complementary vectors for late interaction. Experiments across multiple retrieval encoders and benchmarks show that QCR better preserves Full-Index retrieval quality under aggressive compression, while improving evidence retrieval and downstream long-document question answering. Our code can be obtained from https://github.com/CquptZA/QCR

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 70cdddeb-a0

---
