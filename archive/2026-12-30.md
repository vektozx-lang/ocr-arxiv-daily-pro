# OCR arXiv Daily Pro — 2026-12-30

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-29 09:10 - 2026-12-30 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4e4a1d15-1a

---

## 📄 论文详情

### 1. OpenGradeBench: A Teacher-Rubric Benchmark for Multimodal Open-Ended Response Grading

- **ArXiv ID**: [2612.46110v1](https://arxiv.org/abs/2612.46110v1)
- **作者**: Hehao Qin, Zhuo Sun, Rui Su, Yang Yang, Guanjun Jiang...
- **发布时间**: 2026-12-29
- **分类**: cs.CL, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.46110v1](https://arxiv.org/pdf/2612.46110v1)
- **相关度评分**: 10/10

#### 英文摘要

Evaluating open-ended responses is central to LLM-as-a-Judge systems, process reward modeling, and educational grading. Valid answers can differ in both reasoning and content: a student may pose a different valid question about a chart, defend an unexpected position, or identify only one of two emotions in a poem. Comparing the response with a single solution cannot reliably distinguish these cases. We introduce OpenGradeBench, a reference-free benchmark for grading handwritten Chinese K-12 responses from images. Its nine-subject taxonomy organizes 45 answer operations into three task families, where experienced teachers use curriculum guides to link four verdicts (correct, incorrect, partially correct, and unanswered) to credited evidence, errors, and omissions. On 1,302 answered targets with OCR and layout permitted, the best-performing model achieves 72.2% accuracy. Across the two base models, rubric proposal and application account for 603 of 798 stage-attributed disagreements (75.6%). To address this gap, we propose a rubric-first grading framework in which the grader first proposes explicit item-specific scoring rubrics and then verifies the student's response point by point against each criterion to assign calibrated credit. Building on this framework, we construct a 250K mixed training dataset (158K open-response and 92K determinate examples) and train compact 35B and 125B graders. With the same open-response prompt before and after training, accuracy rises from 55.6% to 68.4% at 35B and from 59.5% to 68.6% at 125B. Code and data: https://anonymous.4open.science/r/OpenGradeBench.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3eea71a1-4d

---

### 2. PanGlyph: Expanding VLMs to the long tail of writing systems

- **ArXiv ID**: [2612.45915v1](https://arxiv.org/abs/2612.45915v1)
- **作者**: Raphael Merx, Richa Tiwari, Trevor Cohn, Raj Dabre
- **发布时间**: 2026-12-29
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.45915v1](https://arxiv.org/pdf/2612.45915v1)
- **相关度评分**: 10/10

#### 英文摘要

Much of the world's writing lives in printed documents, which offer a breadth and quality of data that web pages sometimes lack. Yet most vision-language models (VLMs) read fewer than ten scripts well, and OCR evaluation rarely goes beyond Latin and Chinese. We introduce WOCR, a language-parallel OCR benchmark in 63 languages and 25 scripts, and a recipe that extends a VLM to 25 scripts while improving how it reads hard pages with dense text, deformations or other artefacts. We fine-tune the vision encoder and language model on synthetic pages of the new scripts, separately train the model with reinforcement learning to use a tool that rotates, crops and enhances the image, and average the two models' weights to keep both skills. Applied to Gemma 4, the recipe raises character accuracy on the non-Latin subset of WOCR from 86.8% to 95.9%, on par with Gemini-3.8-Flash, and improves tool-assisted reading of real document pages by 8 points. The gains carry over to real documents in low-resource scripts, to a smaller model and to another model family.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ae017fc2-a8

---

### 3. Shall be machined: A Framework for Reliable Generative AI over Industrial Governance Documentation

- **ArXiv ID**: [2612.47078v1](https://arxiv.org/abs/2612.47078v1)
- **作者**: Dario Garigliotti, Bjarte Johansen, Jakob Vigerust Kallestad, Jan Arne Telle
- **发布时间**: 2026-12-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.47078v1](https://arxiv.org/pdf/2612.47078v1)
- **相关度评分**: 10/10

#### 英文摘要

A highly increasing interest for exploiting Generative AI has placed large language models (LLMs) at the center of many current solutions to a variety of information access and cognitive offloading tasks. Although these models seem to exhibit advanced capabilities in solving many of these needs, the limitations of LLMs sustain a comparable level of research interest. The implications of these drawbacks extend to domains of application where the strict quality of the predictions generated by LLMs becomes crucial for risk-averse decision making. Within this space of problems, we propose a plug-and-play framework to study the performance of LLMs for a rich ensemble of prompting strategies when approaching self-supported question answering, aimed at reducing the exposure to the risk associated with subpar responses for highly sensitive decisions. A rigorous experimentation is carried out over a test collection of realistic cases from industrial governance documentation in energy domain, dedicatedly built for this work. We verify the tendency of LLMs to sufficiently align with persuasive statements, where sycophancy phenomena manifests as a double-edge sword. While it enables incorporating domain-specific external knowledge into an LLM to complement its powerful generative abilities, it also allows for undesired manipulation of the generated response, either malicious or unintentional. Additionally, we exploit self-reported LLM confidence to measure the correctness of an answer for a question and then approach its prediction during inference.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 88a7e58b-e7

---

### 4. Frame-of-Reference Collapse: FoR-Aware Text-to-Image Generation via Frame-Decoupled Contrastive Caption Optimization

- **ArXiv ID**: [2612.47005v1](https://arxiv.org/abs/2612.47005v1)
- **作者**: Juncheng Zhou, Yizhuo Jia, Zexuan Yan, Yicheng Bao, Kunquan Li...
- **发布时间**: 2026-12-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.47005v1](https://arxiv.org/pdf/2612.47005v1)
- **相关度评分**: 10/10

#### 英文摘要

Modern text-to-image diffusion models control image layout precisely, yet systematically fail when prompts specify directions relative to human anatomy or an oriented object, collapsing the subject's intrinsic Frame of Reference (FoR) into the camera frame. To evaluate and address this issue, we ground directional language via 2D human pose keypoints and 3D orientation and depth perception to build a multi-frame training dataset and FoR-Bench, a unified benchmark spanning anatomical binding and oriented-object relations, but find that SFT yields limited gains. Through a denoising margin probe, we reveal that swapping directional words alters the full-image denoising loss about 0.1%, a weak signal easily drowned out by global reconstruction, yet concentrated in localized regions and high-noise timesteps. To amplify this weak spatial signal, we propose frame-decoupled contrastive caption optimization: under shared images and noise, we flip directional tokens within only one reference frame at a time to form hard negative captions without cross-frame interference, and apply a soft-hinge margin loss over localized regions and high-noise timesteps. Our method boosts FoR-Bench Strict accuracy by 17.23 points over SFT to 62.00%, cuts collapse from 44.46% to 18.50%, and transfers to FoR-T2I and GenSpace while preserving GenEval quality. All code, model, and benchmark will be publicly released.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8821a99b-6b

---

### 5. An Audited LLM Framework and Synthetic Text Dataset for Structuring Rectal Cancer MRI Narratives

- **ArXiv ID**: [2612.46971v1](https://arxiv.org/abs/2612.46971v1)
- **作者**: Maria Batrakova, Ana Miguel Simões, João Abrantes, Pedro Gouveia, João Santinha
- **发布时间**: 2026-12-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.46971v1](https://arxiv.org/pdf/2612.46971v1)
- **相关度评分**: 10/10

#### 英文摘要

Objective: To develop an auditable framework and paired synthetic dataset for evaluating the conversion of rectal cancer MRI staging narratives into structured reports. Materials and Methods: A template based on European Society of Gastrointestinal and Abdominal Radiology recommendations, reviewed by a senior radiology resident, guided rule-based generation of structured records, of which 1,000 were selected by stratified sampling. To simulate reporting variation, the records incorporate conditional missing values, implicit nulls and unit conversions from cm to mm. Narratives were generated with GPT-4.1 and audited with DeepSeek-R1-0528, which rewrote those with major mismatches (n=14). Human review covered the generation rules and 20 structured-narrative pairs. Six model configurations (one proprietary, five open-weight) were scored on extracting the structured fields from a pre-release version of the corpus. Results: The released CSV file pairs 1,000 narratives with 25 structured target fields; code and metadata are open. Mean F1 ranged from 0.68 to 0.91 across the 24 categorical and numeric fields and from 0.70 to 0.91 across the mandatory subset, and cosine similarity for the single free-text field from 0.85 to 0.92; Phi-4, BioMistral-7B-DARE and Llama-3.3-70B-Instruct performed within 0.03 F1 of the proprietary baseline. Discussion: The corpus targets post-interpretation structuring of the radiologist's documented narrative and contains text only. Agreement with generated labels does not establish accuracy on real clinical narratives. Conclusion: The framework and corpus provide an openly available synthetic resource for stress-testing narrative-to-schema extraction, pending validation on real reports.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 212185ba-44

---

### 6. AfriCC: A Community-Seeded, Quality-Filtered Common Crawl Corpus for 254 African Languages

- **ArXiv ID**: [2612.46969v1](https://arxiv.org/abs/2612.46969v1)
- **作者**: Idris Abdulmumin, Atnafu Lambebo Tonja, Shamsuddeen Hassan Muhammad, Seid Muhie Yimam, Faisal Muhammad Adam...
- **发布时间**: 2026-12-30
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.46969v1](https://arxiv.org/pdf/2612.46969v1)
- **相关度评分**: 10/10

#### 英文摘要

Most African languages have little or no text in web corpora. Where there is text, the pages are few, spread over many small websites, and often mislabelled by the language identification (LID) models used to build general crawls. To address this, we invited speakers of African languages to provide the addresses of websites that publish in their languages. Sixty-seven contributors from 18 countries supplied 737 URLs, and Common Crawl used 686 of them as seeds, returning an index of 28.75M pages on the hosts that the seed hosts link to. After filtering on URL metadata, we labelled the fetched pages with two LID models, AfroLID and GlotLID, and the language recorded for the seed site, and kept 65,730 African-language documents (AfriCC-Seed). Of the seeded documents that survive deduplication, 99.1% match no document in five public web corpora, but they are only 0.2% of our tokens, and several of the rarer seeded languages gave no document at all. To reach a usable size, we combine AfriCC-Seed with the African portions of FineWeb-2, MADLAD-400, HPLT-v2, WURA and GlotCC-v1, and pass all six through one GlotLID re-check, one cleaner and one cross-source deduplication. The result, AfriCC, holds 17.63B Gemma-4 tokens in 254 African languages and varieties, but it is heavily skewed: Afrikaans and Swahili hold nearly half of the tokens and the 203 long-tail languages 1.2%. Our native-speaker review covers the first 622 documents, in nine languages. It finds the language label correct on 86.2% of them, but reviewers would keep only 56.3%. The label accuracy differs by source: 75.4% for FineWeb-2, our largest source, against more than 92% for MADLAD-400 and GlotCC-v1.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 27854378-04

---

### 7. REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash

- **ArXiv ID**: [2612.46785v1](https://arxiv.org/abs/2612.46785v1)
- **作者**: Yang Liu, Junhao Hu, Hongyan Chen, Huayi Jin, Canhui Chen...
- **发布时间**: 2026-12-29
- **分类**: cs.AI, cs.SE
- **PDF**: [https://arxiv.org/pdf/2612.46785v1](https://arxiv.org/pdf/2612.46785v1)
- **相关度评分**: 10/10

#### 英文摘要

Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: c4dcd43b-a3

---

### 8. Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling

- **ArXiv ID**: [2612.46670v1](https://arxiv.org/abs/2612.46670v1)
- **作者**: Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen, Juncheng Hu, Zhenji Li...
- **发布时间**: 2026-12-29
- **分类**: cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.46670v1](https://arxiv.org/pdf/2612.46670v1)
- **相关度评分**: 10/10

#### 英文摘要

A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi-candidate lookahead during web interaction. We observe that scoring an action often depends more on which Document Object Model (DOM) elements it will change or remove than on the exact content of the modified elements. In this paper, we reformulate web world modeling as node-level DOM mutation prediction. We decouple structure and content prediction using two heads of a single lightweight, action-conditioned graph neural network (GNN). A structural head labels each existing node as kept, modified, or deleted (which elements change), and a parallel, non-autoregressive content head predicts the updated attributes of modified nodes (what they become). Without language model fine-tuning, our GNN achieves a structural F1 of 0.843 on RLVR-World, close to the 0.847 achieved by a generative expert fine-tuned with reinforcement learning. On the same inputs, median latency per action is 16.1 ms for our GNN to locate changes and 2.92 s for the expert to generate edits, a roughly 180-fold difference. In a matched ablation with the same GNN backbone, separating change localization from attribute prediction raises mean full F1 from 0.591 to 0.612. These results show that separating change localization from content prediction enables web agents to efficiently compare multiple candidate actions. We release our code at https://github.com/theignorantt/WebGNN.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: cd1d34be-c3

---

### 9. VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds

- **ArXiv ID**: [2612.46643v1](https://arxiv.org/abs/2612.46643v1)
- **作者**: Zhengyuan Lin, Xiaojie Xu, Zhen Li, Yufei Zheng, Runyi Li...
- **发布时间**: 2026-12-29
- **分类**: cs.AI, cs.CV, cs.GR
- **PDF**: [https://arxiv.org/pdf/2612.46643v1](https://arxiv.org/pdf/2612.46643v1)
- **相关度评分**: 10/10

#### 英文摘要

Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D representations naturally support consistency across viewpoints and time through persistent geometry and motion, while remaining editable and extensible. Although spatial layout, asset modeling, and animation traditionally require substantial manual effort, recent advances in large multimodal models enable agents to automate these processes by operating 3D tools and inspecting rendered results. In this paper, we present VividWorld, a multi-agent framework for constructing freely explorable dynamic 3D worlds from a single text prompt. A planner agent first conducts subject-specific research and develops a shared world specification encompassing scene composition, navigable regions, visual quality requirements, and dynamic behaviors. To promote visual completeness throughout the navigable space, the framework allocates modeling detail according to asset visibility from reachable viewpoints. Guided by this specification and predefined reference designs, builder agents model and animate assets to promote spatial and temporal coherence. Independent reviewer agents evaluate rendered views, traversal sequences, and motion clips sampled throughout the navigable space, while a supervisor agent oversees the construction process and directs revisions based on their feedback. The resulting worlds can be freely explored, edited, and extended.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 8b525737-15

---

### 10. RegICL: In-Context Robot Learning with Region-Level Retrieval

- **ArXiv ID**: [2612.46574v1](https://arxiv.org/abs/2612.46574v1)
- **作者**: Ningwei Bai, Zonghao Yan, Jiarui Li, Liuhaichen Yang, Bojun Long...
- **发布时间**: 2026-12-29
- **分类**: cs.RO, cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.46574v1](https://arxiv.org/pdf/2612.46574v1)
- **相关度评分**: 10/10

#### 英文摘要

In-context robot policies adapt to new tasks by conditioning on retrieved demonstrations, without parameter updates. Whole-image retrieval, however, does not indicate which object to manipulate or where it is. We present RegICL, which adds object bounding boxes to a retrieval-augmented vision-language-action policy in two ways: box-aware retrieval ranks demonstrations by image and box distance, and text boxes give the object locations in the policy input. We evaluate on held-out tasks in LIBERO and in position-randomised scenes with duplicate targets and similar distractors. With ground-truth boxes, RegICL raises success over an image-only baseline from 1.9% to 15.5% in scenes with seven or eight objects and from 10.0% to 24.3% in scenes with four. Text boxes bring most of this gain, and box-aware retrieval helps the policy contact the correct object first. RegICL outperforms fine-tuning only in the more cluttered scenes, and boxes do not improve success in fixed layouts.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: de1feee5-bd

---

### 11. PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal Models

- **ArXiv ID**: [2612.47191v1](https://arxiv.org/abs/2612.47191v1)
- **作者**: Yawen Luo, Nanxuan Zhao, Ziwen Chen, Difan Liu, Haitian Zheng...
- **发布时间**: 2026-12-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.47191v1](https://arxiv.org/pdf/2612.47191v1)
- **相关度评分**: 10/10

#### 英文摘要

Existing unified multimodal models (UMMs) struggle with fine-grained image generation and editing, such as multi-object composition and precise spatial manipulation. This limitation mainly stems from an internal capability disconnect: although the understanding tower exhibits strong visual grounding and planning, UMMs lack an effective mechanism to transfer these priors to the generation tower for precise synthesis. To bridge this gap, we propose PreciseGen, a Plan-and-Execute framework where the understanding tower constructs an explicit object-level plan of bounding box coordinates and captions to guide visual token generation. Since the generation tower struggles to directly interpret and follow textual coordinates, we introduce two coarse-to-fine designs to faithfully execute this plan. First, Region-Aware Routing Attention routes each object caption solely to visual tokens within its planned box during joint attention, enabling token-level localization. Second, since visual tokens are downsampled patches, boundary tokens mix inside and outside pixels, leaving exact box edges ambiguous under token-level routing. Boundary-Aligned RoPE therefore shifts the RoPE position indices of these boundary tokens to the box edges when attending to their corresponding object caption, injecting precise boundary information for sub-token alignment. Notably, both designs require no additional trainable parameters or modules. Furthermore, we construct PreciseGen360K, a high-quality dataset providing bounding boxes and descriptions for individual objects in generation and target objects in editing. Extensive experiments demonstrate that PreciseGen significantly boosts fine-grained visual synthesis in UMMs, paving the way for highly controllable and interactive generation systems. Code and dataset are available on our project page: https://luo0207.github.io/PreciseGen/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9da20657-b3

---

### 12. Imagine a World with an Evolving Panoramic Memory

- **ArXiv ID**: [2612.47188v1](https://arxiv.org/abs/2612.47188v1)
- **作者**: Sibo Wu, Binbin Huang, Shenhan Qian, Huachen Gao, Anpei Chen
- **发布时间**: 2026-12-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.47188v1](https://arxiv.org/pdf/2612.47188v1)
- **相关度评分**: 10/10

#### 英文摘要

We present GenFusion360, a method that generates and progressively revises explorable 3D scenes through an evolving panoramic memory. This memory consists of a compact set of panoramas at distinct camera centers, preserving image-space appearance across rounds while providing broad coverage, parallax, and complementary visibility. Given unposed perspective photographs, a feed-forward model reconstructs an initial scene, whose renderings guide a diffusion model to jointly generate the panoramas. As exploration proceeds, the diffusion model jointly revises relevant panoramas and generates additional ones, allowing existing and new content to be coordinated. New input images, whether captured or edited, guide revisions to the relevant scene memory, while the retained memory provides appearance context. The same reconstruction model converts the panoramic memory into an explorable 3D Gaussian scene in a feed-forward pass. Experiments demonstrate improved novel-view quality and scene coverage, and correction of generated content when new observations arrive.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: b7748812-c3

---

### 13. WorldBind: Surfel-Anchored Memory for Persistent World Generation

- **ArXiv ID**: [2612.47186v1](https://arxiv.org/abs/2612.47186v1)
- **作者**: Zijie Wu, Wenbo Hu, Wangbo Yu, Kunhao Liu, Menghan Xia...
- **发布时间**: 2026-12-30
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.47186v1](https://arxiv.org/pdf/2612.47186v1)
- **相关度评分**: 10/10

#### 英文摘要

Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations. Existing explicit 3D memories associate surfaces by noisy 3D proximity and suffer from false splits/merges and in-place overwriting, whereas retrieval-based memories lack consistent 3D surface alignment across novel views and accumulate drifted revisit observations that contaminate future rollouts. We present WorldBind, a video world model equipped with a hybrid surfel-anchored memory that couples explicit 3D surfel geometry with historical keyframe textures. Rather than relying on metric 3D alignment, our approach tracks surface correspondences in 2D space, updates 3D surfel geometry only when multi-view rays are consistent, and anchors appearance to trusted earlier keyframes, which are backward-warped through surfel depth to synthesize geometrically aligned conditioning views. Across controlled memory corruptions, multi-cycle revisits, and long-horizon roaming benchmarks, WorldBind suppresses closed-loop drift, maintains a compact memory footprint, and outperforms existing explicit 3D and retrieval-based systems.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d259fe06-57

---

### 14. PixelWorld: Physically Consistent Video Generation with Pixel Programming

- **ArXiv ID**: [2612.47147v1](https://arxiv.org/abs/2612.47147v1)
- **作者**: Siyuan Ma, Ruotian Peng, Yuntian Wang, YuAn Wang, Yu Qi...
- **发布时间**: 2026-12-30
- **分类**: cs.AI, cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.47147v1](https://arxiv.org/pdf/2612.47147v1)
- **相关度评分**: 10/10

#### 英文摘要

Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion. We observe that LLMs can write code not only to model a scene and its physical dynamics, but also to directly output the resulting RGB frames. Building on this observation, we introduce PixelWorld, a simple, training-free framework for pixel programming, in which an LLM writes and executes Python code to compute scene dynamics and output raw RGB frames directly, without external physics engines, 3D renderers, or diffusion models. Across 9 benchmarks covering physical video, embodied video, and image tasks, PixelWorld with GPT-6.3-Astra outperforms all compared diffusion and hybrid baselines on primary metrics. Evaluating 14 LLMs on the physical video tasks further shows that multiple LLM backbones broadly surpass existing video generators, while PixelWorld consistently outperforms both Blender and Blender-guided diffusion in controlled comparisons with GPT-6.2-Sol. Notably, PixelWorld can achieve lower generation costs than commercial video APIs, and with GPT-6.3-Astra still outperforms video diffusion baselines even without visual tokens. Our work establishes pixel programming as a simple, general paradigm for physical world modeling with LLMs directly in pixel space.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 1f1ee36d-05

---

### 15. Grounding Video Understanding in 4D Motion Evidence

- **ArXiv ID**: [2612.47136v1](https://arxiv.org/abs/2612.47136v1)
- **作者**: Xuejun Zhang, Jiateng Liu, Jeonghwan Kim, Cheng Qian, Jiarui Yao...
- **发布时间**: 2026-12-30
- **分类**: cs.CV, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.47136v1](https://arxiv.org/pdf/2612.47136v1)
- **相关度评分**: 10/10

#### 英文摘要

Despite recent advances in video understanding, vision-language models (VLMs) still struggle to understand and reason about motion. A key challenge is establishing how a scene changes across frames and connecting those dynamics to the objects and events referenced by a question. To address this challenge, we propose a training-free framework that grounds video understanding in motion evidence from a frozen 4D perception model. Our query grounding localizes the relevant objects over time, while object-initialized point tracking establishes correspondences across frames. These correspondences support measuring the motion of these objects and how it changes over the video. We further incorporate camera motion and organize these complementary observations into query-grounded motion evidence. By connecting geometric measurements to the objects and events in the question, this evidence provides VLMs with an explicit basis for motion reasoning alongside the video's visual context. Experiments across five video benchmarks and five VLMs demonstrate substantial gains in motion understanding and reasoning, outperforming visual prompting and supervised fine-tuning on average. Averaged over these models, accuracy increases from 31.27% to 40.15% on TOMATO, and macro AP on CameraBench increases from 33.70% to 60.21%. Further analyses show that explicit directional meaning and quantitative magnitude are complementary, highlighting the importance of how geometric information is organized for language-based reasoning. The project page is available at https://xuejunzhang2002.github.io/4d-motion-evidence/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a0a7cb47-60

---
