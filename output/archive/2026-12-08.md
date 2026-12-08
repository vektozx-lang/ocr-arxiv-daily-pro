# OCR arXiv Daily Pro — 2026-12-08

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-07 09:10 - 2026-12-08 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 10bacac1-37

---

## 📄 论文详情

### 1. FineRich: Towards Holistic Fine-grained Text-rich Image Understanding via Versatile HTML-based Synthesis

- **ArXiv ID**: [2612.11339v1](https://arxiv.org/abs/2612.11339v1)
- **作者**: Beibei Zhang, Zongyi Li, Jun Lan, Zhiheng Li, Huijia Zhu...
- **发布时间**: 2026-12-07
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.11339v1](https://arxiv.org/pdf/2612.11339v1)
- **相关度评分**: 10/10

#### 英文摘要

Fine-grained Text-rich Image Understanding (Fine-grained TIU) is challenging for multimodal large language models (MLLMs) to accurately perceive and understand textual details from their long visual contexts. However, existing benchmarks remain limited in scope and cannot comprehensively evaluate these capabilities. In this paper, we introduce FRBench, a holistic benchmark that systematically covers all 90 combinations of six image types, three granularity levels, and five task domains, enabling a thorough evaluation for fine-grained TIU. To construct high-quality data, we develop a versatile HTML-based synthesis pipeline that renders diverse text-rich images and derives source-traceable TIU annotations. Specifically, we convert source images into HTML and edit evidence region related to the query to increase local information density. Using this pipeline, we further automatically build a 34K training set and propose FineRich, a novel two-stage training method for fine-grained TIU, which includes: 1) a prefix-guided region-to-image OPSD stage that first strengthens basic fine-grained text recognition; and 2) a multi-task GRPO training stage further specializes the model across diverse TIU tasks. Experiments show that FineRich achieves leading performance on FRBench while improving performance on other fine-grained TIU and general OCR benchmarks, demonstrating strong fine-grained capabilities and remarkable generalization. Our code is available at https://github.com/inclusionAI/FineRich.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 966939c3-66

---

### 2. Position-Aware Machine-Generated Text Detection via Contrastive Likelihood Trajectories

- **ArXiv ID**: [2612.10386v1](https://arxiv.org/abs/2612.10386v1)
- **作者**: Zheng Chen, Jianxiao Tang, Mingshuang Leng, Haohao Huang, Junjie Yu...
- **发布时间**: 2026-12-07
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.10386v1](https://arxiv.org/pdf/2612.10386v1)
- **相关度评分**: 10/10

#### 英文摘要

Likelihood-based detectors commonly compress token-level evidence into a position-invariant statistic, obscuring how discriminative information changes along a sequence. We instead score candidate text under two contrastive prompts that encode general machine- and human-writing priors within a single language model. Their rectified log-likelihood differences form position-dependent trajectories: both class responses decay sharply, yet the mean machine-human separation persists and becomes relatively more pronounced toward later positions. Motivated by this persistent later signal, we propose ContraDetect, which emphasizes later evidence through normalized linearly increasing positional weights. The resulting score is differentiable almost everywhere and introduces no classifier head, supporting both frozen zero-shot detection and direct optimization of the scorer with margin-and-anchor objectives. On the full MIRAGE benchmark, the frozen detector achieves the highest AUROC among published training-free baselines in all six DIG/SIG Generate, Polish, and Rewrite partitions, with a macro-AUROC of 0.7679. Fine-tuning on only 500 out-of-domain ImBD pairs, without MIRAGE adaptation, raises macro-AUROC to 0.9897 and macro-averaged true-positive rate at 5% false-positive rate (TPR@5%) to 0.9684, exceeding the strongest reported training-based result in every AUROC and TPR@5% comparison. Beyond analyses of sequence length, domains, source corpora, 17 generators, prompt granularity, and fine-tuning components, we test whether the learned signal transfers across languages. Using the same English prompts and no target-language supervision, the fine-tuned detector achieves a strong macro-AUROC of 0.9827 across seven non-English languages.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: cc076e60-4e

---

### 3. How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies

- **ArXiv ID**: [2612.11710v1](https://arxiv.org/abs/2612.11710v1)
- **作者**: Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj, Zheyang Qin, Amir Zadeh...
- **发布时间**: 2026-12-08
- **分类**: cs.CV, cs.AI, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.11710v1](https://arxiv.org/pdf/2612.11710v1)
- **相关度评分**: 10/10

#### 英文摘要

Test-time scaling is increasingly used to improve visual generation, yet it remains unclear how best to select and combine scaling strategies given their tradeoffs in accuracy, latency, throughput, compute cost, and visual quality. We study this question by systematically evaluating test-time strategies including sampler-depth scaling, breadth-oriented parallel sampling, step-by-step construction, iterative refinement, and hybrid breadth-depth policies for compositional text-to-image generation. Our results show that the preferred strategy depends on prompt complexity and cost assumptions: parallel sampling remains competitive for simpler prompts and high-throughput settings, while iterative refinement becomes increasingly useful as prompts require more object, spatial, numeric, and relational bindings. Surprisingly, step-by-step generation does not consistently inherit the benefits of step-by-step reasoning in language models, since early visual decisions about field of view, layout, scale, and resolution can constrain later edits. Across fixed budgets, our proposed hybrid policies often provide the strongest accuracy-cost tradeoff through combinations of exploration, construction, and refinement. With only an 8-step Qwen-Image-2.1-Turbo and Inkling 2 Mini, our best hybrid policy beats GPT-Image-2.6 (flare) in prompt adherence on GenEval2 and T2I-CoReBench, and matches Nano Banana 2 and Pro on the latter, at lower cost per prompt. Finally, we show that refinement-based scaling is bottlenecked by verifier and editor reliability, and that adaptive routing can recover much of the benefit of fixed hybrid policies at lower average cost in a proof-of-concept study on Qwen-Image. Together, our findings provide practical guidance for scaling test-time compute in visual generative models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4d5d3a31-05

---

### 4. MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding

- **ArXiv ID**: [2612.11687v1](https://arxiv.org/abs/2612.11687v1)
- **作者**: Amir Aghdam, Shawn Bonk, Mahdi Alizadeh
- **发布时间**: 2026-12-08
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.11687v1](https://arxiv.org/pdf/2612.11687v1)
- **相关度评分**: 10/10

#### 英文摘要

Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds large language model (LLM) reasoning in an executable knowledge graph compiled from coding guidelines. The LLM acts as an agent that can only navigate the graph through tools, quoting the note for each fact it records; a deterministic executor selects the codes, enforces every encoded rule, and asks the surgeon a targeted question wherever a deciding fact remains unresolved. A clinical workspace shows coders the navigation path as a reviewable reasoning trace and lets surgeons answer questions with one tap; the graph works with any compatible LLM without fine-tuning. On 1,965 real operative notes from Jefferson Health neurosurgery, with four open-weight models served on-premise, MedNav improves micro-F1 over retrieval augmentation by 3.9 to 25.0 points, reaching 74.6, with no NCCI, add-on, or unit-limit violations, and once an oracle answers its questions from the billed codes, its output includes every billed code for up to 71% of notes. MedNav is open source and planned for deployment at Jefferson Health.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 338d306d-b2

---

### 5. SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi

- **ArXiv ID**: [2612.11651v1](https://arxiv.org/abs/2612.11651v1)
- **作者**: Mubashir Ali Jamali, Danish Mahdi
- **发布时间**: 2026-12-08
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.11651v1](https://arxiv.org/pdf/2612.11651v1)
- **相关度评分**: 10/10

#### 英文摘要

SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions. Both used low-rank adaptation and a rebuilt 42,681-entry vocabulary. From pretrained TinyLlama to SFT, classifiers fitted to frozen representations improved from 0.8605 to 0.9298 macro F1 for news and from 0.7066 to 0.7988 for sentiment, mostly by CPT. The natural language inference probe remained below baseline. Under prompting, the SFT checkpoint scored 0.1455 macro F1 for news and zero for sentiment and inference. Factual question answering reached 0.2406 token F1 with zero exact matches. Translation and transliteration reached 7.61 and 8.09 chrF++. Source overlap limits interpretation of news perplexity, sentiment and factual answers. HellaSwag normalized accuracy fell from 60.7% to 28.9% after CPT. The tokenizer's role in this decline remains unresolved. On 200 Sindhi documents, Original averaged 5.20 tokens per word and Rebuilt 1.22. Rebuilt preserved one original ID. Evaluated without model training, the equally large Append-only vocabulary preserved all 32,000 original IDs and used 13.6% fewer tokens than Original on average across 300 Sindhi excerpts.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: dca2391a-ff

---

### 6. What Learned KV-Cache Compensation Actually Repairs

- **ArXiv ID**: [2612.11620v1](https://arxiv.org/abs/2612.11620v1)
- **作者**: Satyam Rai
- **发布时间**: 2026-12-08
- **分类**: cs.LG, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.11620v1](https://arxiv.org/pdf/2612.11620v1)
- **相关度评分**: 10/10

#### 英文摘要

Methods that compress the key-value (KV) cache of a pretrained Transformer keep some past tokens and discard the rest, and many add a compact compensation for the discarded tokens, such as their mean key and value. Training-free compensations help little, and the learned ones we designed help only if all compressed layers are calibrated together against the full model's predictions; fitted layer by layer, they give no gain. We ask what such a calibration repairs. Our compensation, CalKV, corrects the discarded tokens' mean key and value with two small networks. Given another document's statistics instead of its own, it keeps 82-92% of its gain, and an adapter of the same size that sees no statistics matches it on both models we tested. What joint calibration repairs is therefore mostly a systematic shift that does not depend on the discarded content, which explains why a recurrent state that stores 65 times more does no better; the document's own statistics add a small, significant part, larger on Qwen3-8B than on Qwen3-0.6B and no larger on Qwen3-14B. The repair is cheap and applies broadly. On Qwen3-8B, without re-tuning, CalKV lowers the loss on tokens that depend on long context by 0.26 nats for RazorAttention at 25% of the cache, a gain that replicates on a fresh held-out set registered in advance and reaches 0.32 nats at 32K tokens, adds 1.2-1.8 points on RULER for RazorAttention and CAKE, improves KVzip, the strongest selector we tested, and carries over to Llama-3.1-8B and Llama-3.2-1B.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8c0264f2-dc

---

### 7. LLM agents refine a single-site water model

- **ArXiv ID**: [2612.11592v1](https://arxiv.org/abs/2612.11592v1)
- **作者**: Alexander Zhao, Achuth Chandrasekhar, Dariush M. Heiranian, Amir Barati Farimani
- **发布时间**: 2026-12-08
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.11592v1](https://arxiv.org/pdf/2612.11592v1)
- **相关度评分**: 10/10

#### 英文摘要

Automated fitting can tune the parameters of an interatomic potential, but changing its functional form requires diagnosing why a model fails. We report a proof of concept in which large language model (LLM) agents refine the single-site mW water potential through repeated cycles of proposal, molecular dynamics testing, diagnosis and model freezing, with humans approving each launch. Starting from a polynomial representation of mW, the agents added a coordination embedding and flexible radial terms for pairwise interactions, then pursued a remaining thermal-response error through coefficient optimization, independent agent reviews and falsification tests. The resulting model, LLM-mW, retains the accuracy of mW for ambient structure and energetics, with the density at 298 K within 0.1% of water, the enthalpy of vaporization within 1.2% and a slightly lower radial distribution function error. It gives an isothermal compressibility of $46.4\times10^{-6}$ bar$^{-1}$ at 298 K, against 45.3 for water and 19.5 for mW, exhibiting a substantial improvement over the original mW model. Among properties never used in fitting, it places the density maximum at 278.5 K, against 277 K for water and below 253 K for mW, predicts the density at 1000 bar within 0.3%, and gives an ice I$_h$ density of 0.916 g cm$^{-3}$, against 0.917 for ice and 0.979 for mW. The agents attributed the remaining expansion error to the thermal-pressure coefficient, which is 4.3 bar K$^{-1}$ in LLM-mW and 5.7 bar K$^{-1}$ in water. A targeted change to three coefficients did not address this deficit. LLM-mW overestimates the melting temperature by about 20 K, with an entropy of melting 17% below experiment, and has a self-diffusion coefficient 2.2 times that of water. We document the agents' decisions, their errors, the human interventions and the computational cost.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8b7eb38d-90

---

### 8. Measuring Directed Documentation Structure with Normalized Magnetic Spectra

- **ArXiv ID**: [2612.11515v1](https://arxiv.org/abs/2612.11515v1)
- **作者**: Rocker D'Antonio, Dimitrios Michael Manias
- **发布时间**: 2026-12-08
- **分类**: cs.SI, cs.IR, cs.SE
- **PDF**: [https://arxiv.org/pdf/2612.11515v1](https://arxiv.org/pdf/2612.11515v1)
- **相关度评分**: 10/10

#### 英文摘要

Answering procedural questions can require information from several documentation pages. Hyperlink direction shapes the routes available to readers and retrieval agents seeking the semantic context needed to answer. This work evaluates an established symmetric normalized magnetic Laplacian as a documentation measurement profile, with explicit graph views, ordinary connectivity comparators and numerical qualification, implemented in the reusable RetrievalArena framework introduced in this work. Across fourteen corpus snapshots, component profiles reveal structural differences whose interpretation depends on connected coverage, charge and topology. Controlled directed-cycle reversals preserve the weighted undirected graph, degrees, reciprocity, connectivity partitions and trophic incoherence. They produce numerically resolved changes in ten corpora (54 of 77 selected reversals), with magnitudes and localization varying by corpus. A whole-corpus Docker refinement application changes the profiles and supplies observed use of editor-added links, without establishing improved retrieval or answer quality. The study establishes orientation sensitivity, blind spots and the coverage and localization checks needed for interpretation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0b65116a-4f

---

### 9. Correcting AdamW Momentum with Feed-Forward Output Displacements

- **ArXiv ID**: [2612.11502v1](https://arxiv.org/abs/2612.11502v1)
- **作者**: Yuehu Gong
- **发布时间**: 2026-12-08
- **分类**: cs.LG, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.11502v1](https://arxiv.org/pdf/2612.11502v1)
- **相关度评分**: 10/10

#### 英文摘要

An AdamW step changes both projections of a feed-forward network (FFN). We evaluate how their accumulated momentum would change the FFN output, then correct both first moments against a local target from the output gradient. We tested the method on dense GELU language models trained on FineWeb-Edu for 28,800 steps and 118M prediction targets. After tuning the optimizers on validation data, we compared frozen settings on new training seeds and test documents. At 97.8M parameters, test perplexity was 47.518 for AdamW, 46.864 for per-matrix activation-keyed momentum (AK) in the FFNs, and 46.207 for our correction. The paired 95% interval favored the correction over AdamW and included zero against AK. At 9.0M, the correction and AK reached 69.453 and 69.560, respectively, versus 70.658 for AdamW. Controls at smaller widths also matched or improved on the joint correction when the partner's trial step was held fixed. The larger model shows a fixed-step gain over tuned AdamW. The contribution of cross-matrix coupling remains open.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7a472001-fb

---

### 10. HoloCode: A Code-Centric Multi-Agent Framework for Image-to-3D Scene Generation

- **ArXiv ID**: [2612.11499v1](https://arxiv.org/abs/2612.11499v1)
- **作者**: Hanlin Chen, Chung-Ching Lin, Yuyang Zhao, Dongyue Lu, Zhengyuan Yang...
- **发布时间**: 2026-12-08
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.11499v1](https://arxiv.org/pdf/2612.11499v1)
- **相关度评分**: 10/10

#### 英文摘要

Image-to-3D scene generation must recover both object geometry and plausible spatial relations. A common diffusion-based pipeline, exemplified by SAM 3D, generates each object separately and assembles the results. This preserves local details, but the lack of strong scene-level constraints often causes floating objects, interpenetrations, missing contacts, or implausible relative scales. Inspired by human designers who plan a layout before placing assets, we introduce HoloCode, a code-centric multi-agent framework. Given a single image and 2D localization cues, a vision-language model (VLM)-based Arranger Agent predicts executable Blender Python layout code with object identities and 3D transforms. A Modeler Agent binds each object to geometry through asset retrieval or image-to-3D object generation, and a Refiner Agent renders the scene and edits the code from visual feedback. The code representation exposes object names, positions, rotations, and scales, making generated scenes editable and interpretable. We train the code-generating agents using Blender Python datasets built from SAGE and 3D-FRONT, then further optimize them with GRPO rewards for executability and spatial alignment. Experiments in in-domain and cross-domain settings show that HoloCode improves scene-level plausibility while preserving object fidelity. Project page is available at https://holocode3d.github.io/ .

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: e89b8455-db

---

### 11. OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech

- **ArXiv ID**: [2612.11176v1](https://arxiv.org/abs/2612.11176v1)
- **作者**: Mykhailo Shtopko, Ihor Stepanov, Dmytro Vodianytskyi, Oleksandr Lukashov
- **发布时间**: 2026-12-07
- **分类**: cs.CL, cs.CV, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.11176v1](https://arxiv.org/pdf/2612.11176v1)
- **相关度评分**: 10/10

#### 英文摘要

Multimodal embedding models are usually built from separate towers, with a language model, a vision encoder and an audio encoder that together run hundreds of millions of parameters per input. We present OmniDeBERTa, a family of compact encoders in which text, images and speech pass through one DeBERTa trunk with a feed-forward expert per modality. The encoder is trained from scratch, and the only pre-trained network used in training is a multi-tower teacher, EmbeddingGemma-2, which supervises two depths of the student. A middle layer predicts discrete codes of the teacher's patch and frame features, and the top layer matches the teacher's embeddings and their neighbourhoods. Masked language modelling and cross-modal reconstruction in the same trunk let the encoder also make token-level decisions and write captions and transcripts without a decoder. With 115M active parameters, OmniDeBERTa-300M-A115M-Embedder scores 66.3 on MTEB(eng, v2), 1.2 points below the teacher's public results, reaches 91.5% of the teacher on the English non-OCR tasks of MIEB with 2.7x fewer active parameters per image, and comes within 1.2 points of it on the English speech tasks of MAEB. The 4-layer OmniDeBERTa-100M-A30M-Embedder, with 30M active parameters, keeps 96.7% of the teacher's MTEB score. OmniDeBERTa-300M-A115M-Base transcribes LibriSpeech with 3.6% and 7.3% WER on test-clean and test-other, close to Whisper small.en, and reaches 79.0 CIDEr zero-shot on NoCaps with selection among six candidates. All Embedders share the teacher's vector space and, on GPU with our fused kernels, encode images and speech 4-18x faster than the teacher.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0fa8e5f8-2c

---

### 12. PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction

- **ArXiv ID**: [2612.11717v1](https://arxiv.org/abs/2612.11717v1)
- **作者**: Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng...
- **发布时间**: 2026-12-08
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.11717v1](https://arxiv.org/pdf/2612.11717v1)
- **相关度评分**: 10/10

#### 英文摘要

On-the-fly dynamic reconstruction is crucial for real-time spatial computing and immersive applications, requiring 4D representations that render stably from free viewpoints. Existing feed-forward methods rapidly reconstruct scenes by predicting Gaussian representations aligned with individual input observations, such as views or timesteps. This observation-wise discrete prediction prevents them from directly consolidating multi-view and temporal observations into a shared continuous, compact 4D representation, resulting in temporal flickering and redundant Gaussian primitives. Conversely, optimization-based methods achieve spatiotemporal consistency and compactness, but their costly per-scene optimization limits low-latency applications. To bridge this gap, we introduce PointSplatV2, a query-based feed-forward framework for reconstructing 4D Gaussians. Given multi-view temporal observations, PointSplatV2 first uses a multi-view image encoder to construct a latent field from the input frames. It then builds key-spatiotemporal queries that sparsely yet completely cover the spatial projection of the 4D scene at a key timestep. Each query then aggregates features from this latent field via cross-attention and directly decodes a 4D Gaussian representation. This simple yet effective formulation gathers temporal observations onto shared queries to avoid dense per-frame discrete prediction, and lets the continuous representation render stably across time. To extend this formulation to longer sequences, we introduce the Boundary-Aware Sequential Training (BAST) strategy, which enforces temporal coherence at sequence interfaces. Experiments show that PointSplatV2 outperforms the evaluated feed-forward 4D baseline in quality and compactness at low latency.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 18b7fb93-82

---

### 13. LoopViM: Looped Visual Memory Transformer

- **ArXiv ID**: [2612.11715v1](https://arxiv.org/abs/2612.11715v1)
- **作者**: Xingyu Chen, Yue Chen, Huachen Gao, Baorui Ma, Andreas Geiger...
- **发布时间**: 2026-12-08
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.11715v1](https://arxiv.org/pdf/2612.11715v1)
- **相关度评分**: 10/10

#### 英文摘要

Looped transformers reuse parameters for iterative reasoning, but full attention incurs costs linear in recurrent depth and quadratic in input token count. We introduce LoopViM, a looped visual memory transformer that supports recurrent visual reasoning through a compact working memory while retaining dense features for fine-grained prediction. Initialized from sampled input features, the memory persists across recurrent iterations and is updated jointly with the dense features. At each iteration, it gathers evidence from the dense context and redistributes the resulting information to guide subsequent feature updates. Training a single model across memory capacities and recurrent depths enables both quantities to be adjusted at inference time. Experiments on multi-view 3D reconstruction show comparable quality to the full-attention recurrent baseline (DVLT) with 4.7x less computation, or a 37.8% higher mean task score at comparable compute. Runtime profiling at 1,000 views across five presets shows approximately 3x-12x speedups. These results position compact working memory as a practical interface for efficient iterative spatial reasoning.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3db9f3a8-60

---

### 14. Code Any Shape: Feedforward 3D Program Generation from a Single Image

- **ArXiv ID**: [2612.11712v1](https://arxiv.org/abs/2612.11712v1)
- **作者**: Zehan Zheng, Wei Cao, Chenlong Wang, Xingrui Wang, Esther Xu Fei...
- **发布时间**: 2026-12-08
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.11712v1](https://arxiv.org/pdf/2612.11712v1)
- **相关度评分**: 10/10

#### 英文摘要

Most 3D shapes are represented as meshes or other dense formats, which are unstructured and difficult to edit. Code offers a compelling alternative: programs express shapes as structured, editable compositions of parametric operations and can be generated autoregressively by leveraging the priors of large language models. However, existing image-to-program methods are either restricted to mechanical CAD models or rely on iterative render-and-compare agents that incur high inference costs. To bridge this gap, we present Code-Any-Shape, a vision-language model that generates image-aligned 3D programs in a single forward pass. Specifically, we introduce GeoFunc, a unified general-purpose geometry language, and construct CAS-600K, a large-scale corpus of 617K image-3D-code triplets spanning 19.8K categories across five domains, alongside the CAS-Bench evaluation benchmark. Trained on this data via supervised fine-tuning and reinforcement learning with hierarchical execution-grounded rewards, Code-Any-Shape demonstrates strong visual-geometric alignment. Extensive experiments show that it surpasses frontier proprietary models in geometric accuracy, matches agent-based methods at roughly 200x lower cost, and achieves state-of-the-art performance on CAS-Bench and three external benchmarks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 008fd47d-22

---

### 15. WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild

- **ArXiv ID**: [2612.11709v1](https://arxiv.org/abs/2612.11709v1)
- **作者**: Shihao Wang, Zhiyuan Qi, Xinyu Wei, Yanjun Guo, Pengfei Wang...
- **发布时间**: 2026-12-08
- **分类**: cs.CV, cs.RO
- **PDF**: [https://arxiv.org/pdf/2612.11709v1](https://arxiv.org/pdf/2612.11709v1)
- **相关度评分**: 10/10

#### 英文摘要

Driven by large-scale, multi-domain 3D data, recent monocular 3D detectors generalize across novel categories, scenes, and cameras. However, most only support simple, direct prompts (e.g., category names, points, boxes) to identify targets. Natural requests, by contrast, often specify targets implicitly: they describe objects by appearance and spatial relations, indicate them through intent, or compose multiple constraints that current detectors struggle to handle. To fill this gap, we present WorldGround3D, an any-prompt monocular 3D grounding system in-the-wild: given an image and a free-form language query, we identify all intended objects and predict their metric 3D boxes. To this end, we develop WorldGround3D-Engine to convert 3D detection annotations into referring and reasoning queries with verified target sets, constructing WorldGround3D-1M (over 1M training queries) and WorldGround3D-Bench, a 17K-query human-reviewed benchmark spanning appearance, spatial referring, intent, and compositional reasoning. Finally, we train WorldGround3D, a VLM-based model that interprets visual and language prompts and decodes the complete target set in parallel. WorldGround3D achieves leading results on WorldGround3D-Bench, outperforming the strongest baseline by 11.0 ODS. Notably, it also generalizes to conventional 3D detection: WorldGround3D remains on par with the state-of-the-art WildDet3D on Omni3D, while surpassing it on WildDet3D-Bench and in zero-shot transfer to unseen Argoverse 2 and ScanNet.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4726a3eb-fa

---
