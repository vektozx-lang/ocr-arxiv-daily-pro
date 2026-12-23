# OCR arXiv Daily Pro — 2026-12-23

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-22 09:10 - 2026-12-23 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 77e307d1-a9

---

## 📄 论文详情

### 1. HikmaProf: Design and Evaluation of an Integrated Generative AI Framework for Automated Multimodal Educational Content Generation

- **ArXiv ID**: [2612.36904v1](https://arxiv.org/abs/2612.36904v1)
- **作者**: Ahmed Sheikh, Hima Umayya, Ahmed El-Naggar, Zain Ul Abideen Tariq, Farhan Chak...
- **发布时间**: 2026-12-22
- **分类**: cs.CY, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.36904v1](https://arxiv.org/pdf/2612.36904v1)
- **相关度评分**: 10/10

#### 英文摘要

Transforming academic documents into classroom-ready materials remains a labor-intensive process that limits the scalability of personalized education. Existing AI-powered tools address isolated stages of this pipeline, slide design, narration, or assessment generation, but none integrate these capabilities into a single cohesive workflow. This paper presents HikmaProf, an end-to-end AI platform that automatically converts uploaded documents into structured slide presentations, narrated video lectures, multi-speaker educational podcasts, interactive assessments, and an on-demand document-intelligence suite comprising a grounded AI tutor, structured summarization, and certified-assessment generation. The system integrates document parsing, large language model-driven content structuring, programmatic PowerPoint rendering, multilingual text-to-speech synthesis with voice cloning, AI presenter-avatar compositing, and quiz, true/false, and flashcard generation within one unified pipeline. HikmaProf leverages DeepSeek language models for content generation, XTTS v2 for personalized voice synthesis, and FFmpeg for video compositing. A structured feature-based evaluation against six competing platforms, Beautiful.ai, Gamma, Presentations.AI, Canva AI, Kimi Slides, and NotebookLM, demonstrates that while each competitor excels in narrow capabilities, none offers full-pipeline integration within the evaluated configurations. HikmaProf achieves complete coverage across all ten evaluated feature dimensions, establishing a practical foundation for scalable, personalized AI-driven educational content production.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1190f5a9-bf

---

### 2. PanelPatch: Editing Manga Layouts through Dialogue

- **ArXiv ID**: [2612.36238v1](https://arxiv.org/abs/2612.36238v1)
- **作者**: Jiaming Liu, Yuze Sun, Xuhui Li, Jun Tang
- **发布时间**: 2026-12-22
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.36238v1](https://arxiv.org/pdf/2612.36238v1)
- **相关度评分**: 10/10

#### 英文摘要

A manga letterer may quote a line to widen its speech balloon, then ask to move it clear of a neighbor. The quotation still identifies the same balloon, but the required move depends on its new width. When transcription fails, PanelPatch scores the quoted characters directly against candidate crops. It solves the spatial constraints and stores the new box coordinates under the same balloon ID. On 540 feasible Manga109 requests with annotated boxes, PanelPatch completed 83.33% of edits exactly, compared with 50.74% for greedy transcription. With Manga OCR on the same boxes, exact edit rates reached 98.52% for PanelPatch and 97.04% for nearest matching. On scans, the full system completed 20.00% of edits exactly. For a move to contact, equal errors in the facing edges cancel in the displacement but persist in the returned coordinates.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d13efa29-bd

---

### 3. AURA: An Autonomous Retouching Agent with Photographic Visual Thinking

- **ArXiv ID**: [2612.37436v1](https://arxiv.org/abs/2612.37436v1)
- **作者**: Shuaizheng Liu, Fangzhou Han, Jiarong Liao, Yujing Sun, Lingchen Sun...
- **发布时间**: 2026-12-23
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.37436v1](https://arxiv.org/pdf/2612.37436v1)
- **相关度评分**: 10/10

#### 英文摘要

Professional image retouching is a sequential and reasoning-driven process. Photographers first analyze scene semantics, lighting structure, and depth cues to design a retouching plan, and then progressively apply global tone grading and mask-guided local corrections based on the evolving visual outcome. Recent MLLM-empowered retouching agents either predict global parameters or respond to user-provided retouching instructions. Although showing impressive results, they lack the capacity for autonomous sequential reasoning and fall short of fine-grained local control. We propose AURA, an AUtonomous Retouching Agent that emulates the workflow of expert photographers. Given an input photograph, AURA autonomously assesses the scene and proceeds progressively. At each step, it reasons about what to retouch, executes the adjustment, and feeds the result back as visual context for next-step reasoning, forming a fine-grained visual chain-of-thought that evolves with the image. To support AURA, we contribute the first expert-annotated long-horizon retouching trajectory dataset, where expert photographers edit the input image from scratch with deliberate artistic intent. Based on this dataset, we train AURA in two stages: supervised fine-tuning to learn the retouching trajectory, followed by GRPO-retouching, an agentic reinforcement learning stage that optimizes for perceptual quality and tool accuracy. Our experiments demonstrate that AURA consistently outperforms existing methods in both quantitative metrics and user studies, enabling one-click professional retouching and democratizing masterpiece-quality retouching previously accessible only to skilled experts. The dataset, model, and code are publicly available at https://github.com/PolyU-VCLab/AURA.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4184dfc9-76

---

### 4. DualLog: Dual View Log Envelope Features for Multimodal EEG-EMG Classification

- **ArXiv ID**: [2612.36401v1](https://arxiv.org/abs/2612.36401v1)
- **作者**: Jun-Young Kim, Ji-Hoon Heo, Byung-Kwan Ko
- **发布时间**: 2026-12-22
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.36401v1](https://arxiv.org/pdf/2612.36401v1)
- **相关度评分**: 10/10

#### 英文摘要

Electroencephalogram (EEG) and electromyogram (EMG) recordings capture different aspects of motor activity during handwriting. Their combined use requires preprocessing that preserves informative patterns from both signals. In addition to spatial and spectral relationships, changes in activity strength over time may provide complementary information for character recognition. We therefore propose DualLog, which describes these changes in amplitude over time through two views based on elapsed time and activity progression. We collected synchronized EEG and EMG recordings from 21 participants performing self paced handwriting of 26 letters. We evaluated recognition using EEG alone and combined EEG-EMG inputs under a common participant specific classification protocol, comparing a pair envelope bank, adapted multivariate power frequency (MPF) features, DualLog, and MPF+DualLog. DualLog gives the highest mean accuracy using EEG alone, while its EEG-EMG performance is close to MPF. Combining MPF and DualLog features within each modality achieves the highest EEG-EMG mean accuracy of 69.93 %. These results support combining temporal, amplitude, spatial, and spectral information for multimodal handwriting recognition.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 863566f0-7b

---

### 5. GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings

- **ArXiv ID**: [2612.36676v1](https://arxiv.org/abs/2612.36676v1)
- **作者**: Zahra Bayramli, Elvin Mammadov, Ilhama Novruzova, Kamila Aliyeva, Mirakram Aghalarov
- **发布时间**: 2026-12-22
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.36676v1](https://arxiv.org/pdf/2612.36676v1)
- **相关度评分**: 10/10

#### 英文摘要

Domain-specific chatbot applications have gained popularity since Retrieval-Augmented Generation (RAG) has enabled effective question answering over proprietary corpora. However, standard RAG struggles with queries requiring structured knowledge retrieval, such as traversing equipment hierarchies, identifying asset connections, or aggregating specifications across process streams. We present GubRAG, a hierarchical retrieval architecture that integrates a domain-specific knowledge graph as both a structured retrieval source and a search filter. We compare static and dynamic agentic workflows across four open-weight large language models. On GuBench, a benchmark of expert-validated question-answer pairs spanning five query categories, GubRAG achieves 91.7% overall accuracy with hierarchical hybrid retrieval contributing 23.4 percentage points on top of knowledge graph-integrated RAG. We additionally contribute a lightweight document processing pipeline with customized table extraction at significantly lower computational overhead. Our findings highlight that bridging structured knowledge graphs with RAG is highly beneficial for engineer-facing question answering in process industry settings.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 49be8344-a6

---

### 6. Wasserstein-Barycenter Parts for Robust Visual Retrieval

- **ArXiv ID**: [2612.37547v1](https://arxiv.org/abs/2612.37547v1)
- **作者**: Dao Sy Duy Minh, Tran Chi Nguyen, Trung-Kiet Huynh, Phu-Hoa Pham, Phu Quy Nguyen Lam...
- **发布时间**: 2026-12-23
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.37547v1](https://arxiv.org/pdf/2612.37547v1)
- **相关度评分**: 10/10

#### 英文摘要

Visual retrieval has to work under severe nuisance more and more often, where changes in sensor, viewpoint or modality alter the pixels but not the identity of the target. Such changes wash out texture and colour, while the layout of recurring local parts often survives. Part-based methods already find these parts, but they usually summarise each part with a single mean vector, the slot mean. We argue that this is insufficient: after this averaging step only the part mean is retained, which is not enough for accurate retrieval. To address this issue, we propose WBPrior, a lightweight plug-and-play part representation that brings a layout prior into retrieval. Each patch predicts a mean vector and a positive variance, which together define a diagonal Gaussian; the square root of the variance is a learned scale vector. Each part then becomes the 2-Wasserstein barycenter of the Gaussians assigned to it: the single Gaussian closest on average to all of them in optimal-transport distance. For diagonal Gaussians this barycenter has an exact closed form, so every part carries a mean vector and a learned scale vector with negligible additional aggregation cost. In a controlled study that changes only this step, the slot mean breaks down on corrupted images and performs worse than the global image descriptor used alone. The barycenter repairs this failure, and it helps most where appearance is most degraded. The same head makes each of seven published cross-view retrievers more robust. It is also competitive with specialised systems on drone geo-localisation, sketch retrieval and aerial-ground person re-identification. Robust retrieval depends not only on how parts are found, but also on how each part is represented.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6d9d9485-03

---

### 7. HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering

- **ArXiv ID**: [2612.37492v1](https://arxiv.org/abs/2612.37492v1)
- **作者**: Hanqi Su, Chenrui Fan, Jay Lee
- **发布时间**: 2026-12-23
- **分类**: cs.MA, cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.37492v1](https://arxiv.org/pdf/2612.37492v1)
- **相关度评分**: 10/10

#### 英文摘要

In modern manufacturing and industrial environments, engineers frequently need to consult large collections of technical documents to resolve domain-specific problems. This process demands significant time and expertise, becoming a major bottleneck for operational efficiency and workforce training. While large language models (LLMs) offer a promising interface for knowledge access, they often underperform on specialized industrial queries, cannot access external and proprietary domain-specific knowledge, and are prone to hallucination. These limitations highlight the need for personalized industrial knowledge systems that can effectively organize heterogeneous technical documents and deliver reliable, evidence-grounded answers. To this end, we propose HAT-RAG, a hierarchical agentic retrieval-augmented generation (RAG) framework that transforms unstructured document collections into a queryable knowledge base for industrial question answering (QA). It coordinates four specialized LLM agents to progressively organize documents, interpret queries, retrieve relevant content through coarse-to-fine filtering, and synthesize verified answers via iterative reasoning with cross-document evidence accumulation. The framework requires no additional model training or fine-tuning, facilitating its adaptation to different industrial knowledge domains. To support quantitative assessment of system reliability, an LLM-driven benchmark generation pipeline is developed for automated quality assessment with human-in-the-loop refinement. Experimental results on two complementary benchmarks, IndustrialQA covering diverse industrial systems and BioPrintQA focusing on 3D bioprinting, demonstrate that HAT-RAG outperforms existing RAG baselines, achieving accuracies of 96.00% and 87.65% and precisions of 97.06% and 92.25%, respectively.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: b0d9eead-80

---

### 8. Correlation structures in English through the lens of large language models

- **ArXiv ID**: [2612.37392v1](https://arxiv.org/abs/2612.37392v1)
- **作者**: Colin Scheibner, Lindsay M. Smith, William Bialek
- **发布时间**: 2026-12-23
- **分类**: cond-mat.stat-mech, cs.CL, physics.bio-ph
- **PDF**: [https://arxiv.org/pdf/2612.37392v1](https://arxiv.org/pdf/2612.37392v1)
- **相关度评分**: 10/10

#### 英文摘要

The conditional entropy of a character given the $N$ characters that precede it is a classical probe of the statistical structure of language, and its dependence on $N$ discriminates among qualitatively different classes of models. We use large language models (LLMs) as instruments to bound this conditional entropy for English texts out to $N\sim 10^4$ characters, and we complement these model-based bounds with direct, model-independent estimates of the mutual information between characters. For most corpora of text, we find that the model code length $L(N)$, an upper bound on the conditional entropy, agrees well with a power-law-plus-floor decay, where the exponent of the power law resides in the range $0.5 < γ< 1.0$ and the asymptotic entropy rate $L_\infty$ is genre dependent. A series of controls, including shuffled and stitched texts, fixed-target truncation, variation of position within documents, and synthetic text of known entropy, demonstrate that the contextual information giving rise to decreasing $L(N)$ can be removed and distorted. We also characterize how these features emerge over training and how the full distribution of code lengths develops a near-certain component at long contexts.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 07c3a7fc-0f

---

### 9. Info-Store: Multimodal Information Stores for Long Context Compression

- **ArXiv ID**: [2612.37363v1](https://arxiv.org/abs/2612.37363v1)
- **作者**: Anastasios Tsetsilas, Soroush Seifi, Rahaf Aljundi
- **发布时间**: 2026-12-23
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.37363v1](https://arxiv.org/pdf/2612.37363v1)
- **相关度评分**: 10/10

#### 英文摘要

Long multimodal context compression enables the reuse of compact multimodal document representations across multiple queries, avoiding repeated full-context processing. However, existing methods, including trainable memories, often suffer substantial performance degradation compared to full-context processing. We propose info-store, a framework that decouples document knowledge retention from extraction. Document-specific soft-prompt memories are distilled through question-free self-study to preserve information independently of anticipated queries, while a lightweight adapter, pretrained once per domain on proxy data, provides question-answering capabilities, format compliance, and memory composition. We first evaluate info-store on text-only benchmarks, then show its effectiveness on multimodal documents containing text, charts, tables, and images. Across textual and multimodal benchmarks and three models, info-store outperforms training-free and training-based compression methods at compression rates up to ~40x. For documents exceeding the model's context window, info-store maintains robust performance and widens its advantage over competing methods. Our results demonstrate the potential of decoupling information retention from extraction for effective and generalizable multimodal long-context compression.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 567c0f8f-28

---

### 10. Recursive Label-Driven Retrieval for Multi-Hop Question Answering

- **ArXiv ID**: [2612.37322v1](https://arxiv.org/abs/2612.37322v1)
- **作者**: Sara Mazaheri, Ali Dadashzadeh, Arash Niroomand Alankesh, Renata Dividino
- **发布时间**: 2026-12-22
- **分类**: cs.CL, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.37322v1](https://arxiv.org/pdf/2612.37322v1)
- **相关度评分**: 10/10

#### 英文摘要

Multi-hop question answering requires retrieving and combining evidence that is distributed across multiple documents. Retrieval-augmented generation (RAG) can ground large language models (LLMs) in external evidence, but standard retrieval primarily ranks passages by semantic or lexical similarity to the original query. This can miss intermediate evidence whose relevance becomes apparent only after earlier retrieval steps. We propose REGLAR (Recursive Label-Driven Retrieval), a retrieval framework that progressively expands the retrieval space using entities extracted from the query and previously retrieved documents. Given a query, REGLAR first extracts query-relevant entities and retrieves documents whose labels match these entities. It then re-extracts entities from the retrieved evidence and uses the expanded entity set to guide subsequent retrieval rounds. We evaluate fixed recursion depths and a convergent variant that continues until no new labels are identified, allowing us to study the effect of recursive expansion on multi-hop evidence discovery. Experiments on 2WikiMultiHopQA, HotpotQA, and MuSiQue using GPT-4.1-mini show that recursive label-driven retrieval improves answer quality over non-recursive label retrieval, with the largest gains occurring from the initial recursive expansion. The convergent variant reaches 72.60% EM and 78.50% F1 on 2WikiMultiHopQA, while deeper fixed-depth expansion produces smaller and non-monotonic changes. Additional evaluation with Qwen3-8B as the reader shows that the gain from recursive expansion is not limited to a single reader model. The code, prompts, and implementation details are publicly available at https://github.com/mehrshaad/REGLAR.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7939b4ee-eb

---

### 11. Quality- and Difficulty-Aware Data Selection for Multilingual Extraction

- **ArXiv ID**: [2612.37620v1](https://arxiv.org/abs/2612.37620v1)
- **作者**: Duong Minh Le, Wei Xu, Alan Ritter
- **发布时间**: 2026-12-23
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.37620v1](https://arxiv.org/pdf/2612.37620v1)
- **相关度评分**: 10/10

#### 英文摘要

Training on translated data is widely used to improve multilingual capabilities, particularly for low-resource languages. However, translated data can contain noise, making effective data selection crucial. While data quality can help identify noisy instances, it does not indicate how informative an instance is for learning. We therefore propose selecting translated data by jointly considering data quality and example difficulty. We study this approach in extraction tasks, where predictions are made over words or phrases and must be precisely grounded in the input text. Such tasks pose a particular challenge for translation: label annotations may become invalid after translation even when sentence-level translation quality is high. We find that standard machine translation metrics fail to capture such errors, motivating the use of label transfer accuracy, which we assess using an LLM-as-a-judge. We evaluate our selection strategies by fine-tuning an LLM on English extraction tasks and their translations into 20 languages. Our results show that selection based on quality alone generally outperforms random selection, while additionally prioritizing high-quality instances within a target difficulty range yields further improvements on 8 evaluation datasets. Finally, fine-tuning on translated data remains beneficial even for LLMs with strong multilingual capabilities, outperforming few-shot prompting on 6 of 8 datasets.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f3dcc654-f6

---

### 12. EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

- **ArXiv ID**: [2612.37754v1](https://arxiv.org/abs/2612.37754v1)
- **作者**: Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha...
- **发布时间**: 2026-12-23
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.37754v1](https://arxiv.org/pdf/2612.37754v1)
- **相关度评分**: 10/10

#### 英文摘要

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video that follows a given camera and body motion. Our key idea is to represent camera and body pose as video-like 2D maps. We introduce a canonical body map that stores the full body, including the parts outside the view, and process the maps with an embodied tower coupled to a pretrained video transformer to leverage its strong priors. We further apply flow matching on the manifold of camera and body poses, tightly coupling the three signals through these maps. On NymeriaPlus and Ego-Exo4D, EgoUniVerse outperforms specialized estimators and video generators in reconstruction and simulation and generates consistent video, camera, and body motion.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3d4a77e0-1d

---

### 13. ConvNets Beat Transformers in Parameter-Matched Looped Vision Models

- **ArXiv ID**: [2612.37755v1](https://arxiv.org/abs/2612.37755v1)
- **作者**: Chaohao Yang, Jin Hong Moon, Anand Bhattad
- **发布时间**: 2026-12-23
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.37755v1](https://arxiv.org/pdf/2612.37755v1)
- **相关度评分**: 10/10

#### 英文摘要

Do looped vision models need self-attention? No. One of the longstanding limitations of convolution is its local receptive field. While global self-attention allows distant parts of an image to interact in a single layer, a conventional ConvNet typically requires many layers to do the same. Looping offers a simple solution. By repeatedly applying the same local filters, the receptive field grows with every pass, with no additional layers or parameters. We introduce Looped ConvNeXt, a ConvNeXt V2 backbone in which we choose, stage by stage, how many distinct blocks to learn and how often to apply them. At comparable parameter counts, Looped ConvNeXt outperforms the strongest ViT we evaluate on ImageNet-1K at every pass count from one to six. At roughly 10 GFLOPs per image, our 12M-parameter model achieves 81.53% top-1 accuracy, compared with 79.50% for the looped ViT. Under DINO self-supervision, our 3.39M-parameter backbone achieves higher $k$-NN accuracy (67.72% vs. 66.66%) with 38% fewer inference FLOPs. For class-conditional ImageNet generation at $256 \times 256$, our 104M-parameter ConvNeXt outperforms a parameter-matched looped SiT both without classifier-free guidance (18.93 vs. 24.97) and with guidance (3.80 vs. 4.67).

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 31a59c4a-28

---

### 14. UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation

- **ArXiv ID**: [2612.37753v1](https://arxiv.org/abs/2612.37753v1)
- **作者**: Minghui Guo, Linghao Liu, Meng Luo, Bobo Li, Hao Fei
- **发布时间**: 2026-12-23
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.37753v1](https://arxiv.org/pdf/2612.37753v1)
- **相关度评分**: 10/10

#### 英文摘要

Video models can now render shots that hold up in an advertisement or a short film. A single prompt still rarely yields a film that a client would accept. Commercial work must follow the brief, keep production craft consistent across shots, and remain accountable and editable after delivery. We present UniVA-Skill, an open-source full-stack harness that equips the UniVA Plan-Act agent for this kind of production. The harness packages production knowledge as 99 Skills and seven Pipelines over 33 media tools. One protocol serves coding agents, a resumable service, and a Web timeline editor. Two mechanisms carry a creator's decisions from brief to film. Skill-to-Workflow Planning turns the brief into a storyboard for review, an execution contract with frozen prompts, and checks for the output. Approval-Bound Execution lets a media call run only if it matches the plan version that a person approved. In two paired Seedance 2.5 examples, the planned films meet 16 of 16 brief criteria and direct generations meet 11 of 16. Only the planned films show the pursuit across cuts and the camera entering a noodle bar. The same records also locate a failure. At 12.75 s, the chase film cuts within a camera move that the plan and the request both specify as continuous.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9679c2c1-cc

---

### 15. CoWTracker2: Motion-Aware Sparse Point Tracking by Warping

- **ArXiv ID**: [2612.37752v1](https://arxiv.org/abs/2612.37752v1)
- **作者**: Zihang Lai, Tom Monnier, Andrea Vedaldi
- **发布时间**: 2026-12-23
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.37752v1](https://arxiv.org/pdf/2612.37752v1)
- **相关度评分**: 10/10

#### 英文摘要

Feature warping has emerged as an excellent alternative to correlation volumes for dense point tracking. Yet many applications need tracks for only a few points, which sparse trackers provide more efficiently, flexibly and precisely. We thus introduce CoWTracker2, which ports warping to sparse tracking. The key is to restore the local context that sparse tracking loses by co-tracking support points around the queries. We use the fact that warping preserves raw image features to predict whether each point moves in the world with a single additional linear layer. Fine-tuned only on synthetic data, CoWTracker2 outperforms the state of the art on TAP-Vid and RoboTAP, including dense trackers that process the whole image, improving over the strongest prior tracker by 2.0 AJ on average and 4.5 AJ on DAVIS. The gains carry over to downstream tasks: lifted to 3D with a reconstruction network, its tracks achieve state-of-the-art results on TAPVid-3D, and, used for bundle adjustment, its tracks and motion states raise the average AUC@3 on five dynamic benchmarks from 77.2 for MegaSaM to 86.8.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c8636610-2b

---
