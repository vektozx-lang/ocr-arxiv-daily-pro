# OCR arXiv Daily Pro — 2026-12-16

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-15 09:10 - 2026-12-16 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2ebbcae0-ed

---

## 📄 论文详情

### 1. Modular OCR Using Web Scraping Data

- **ArXiv ID**: [2612.24110v1](https://arxiv.org/abs/2612.24110v1)
- **作者**: Guy Gisfan, Eli O. David, Nathan S. Netanyahu
- **发布时间**: 2026-12-15
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.24110v1](https://arxiv.org/pdf/2612.24110v1)
- **相关度评分**: 10/10

#### 英文摘要

This paper explores the effectiveness of traditional (modular) Optical Character Recognition (OCR) pipelines compared to Large Vision Language Models (LVLMs), particularly in terms of robustness, accuracy, and resource efficiency. We propose leveraging web-generated datasets to train OCR systems, highlighting the rich diversity of layouts, styles, and linguistic variations offered by web content. Our approach shows that web scraping with smart augmentations can generate diverse OCR training datasets for training modular OCR. Acquiring website screenshots for modular OCR training has yet to be explored and requires precise word localization for training the word detection model. This differs from many LVLMs, which are mostly trained end-to-end to extract full text. Experimental evaluations demonstrate that even though we trained our OCR pipeline on design website templates for developers rather than real public websites, we achieved competitive and even superior results with the state-of-the-art LVLM-based models and superior results in noisy and distorted scenarios, while requiring fewer computational resources for training and inference. These findings underscore the long-lasting relevance of modular OCR systems in diverse and resource-constrained settings. Although LVLMs present advantages in handling diverse and generalized tasks, their use is unnecessary for the OCR task, where modular pipelines excel in terms of efficiency and performance.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: fbb4e4ad-da

---

### 2. Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering

- **ArXiv ID**: [2612.24132v1](https://arxiv.org/abs/2612.24132v1)
- **作者**: Songjie Wu, Jingru Tan, Dongxing Mao, Alex Jinpeng Wang
- **发布时间**: 2026-12-15
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.24132v1](https://arxiv.org/pdf/2612.24132v1)
- **相关度评分**: 10/10

#### 英文摘要

Autoregressive (AR) models have emerged as a unified framework for vision-language understanding and generation, demonstrating strong semantic planning and instruction-following capabilities. However, AR models remain less reliable than diffusion models in text rendering. Discrete visual tokenizers discard local details during vector quantization (VQ), while prior work mainly addresses this issue by designing stronger tokenizers, which typically requires retraining or adapting the AR backbone when the tokenizer interface changes. We take a fundamentally different route: mapping internal VQ-domain features into a continuous VAE latent space for more faithful reconstruction. Specifically, we propose Discrete-to-Continuous Latent Mapping (D2CM), a plug-and-play latent mapping framework that alleviates the tokenizer-side reconstruction bottleneck without modifying the pretrained AR model or tokenizer. D2CM injects complementary VQ-domain features into a frozen diffusion backbone through a ControlNet-style residual pathway, leveraging its latent generative prior without finetuning the backbone. Since only the post-hoc mapping branch is trained, D2CM substantially reduces the training cost compared with AR retraining or training a new tokenizer. Experiments across Janus Pro, TAR-7B, and Lumina-mGPT with LlamaGenVQ and ChameleonVQ show that D2CM consistently improves OCR-oriented text fidelity while preserving reconstruction quality. For example, D2CM improves OCR accuracy from 56.62% to 80.10% on StyledTextVisionBlend with fine-tuned Janus Pro at 512 resolution, and from 35.72% to 50.06% on StyledTextSynth with fine-tuned Lumina-mGPT at 1024 resolution.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 3f2c2732-30

---

### 3. SELFPro: Single Image to Editable Element-Level Facade Programs

- **ArXiv ID**: [2612.25137v1](https://arxiv.org/abs/2612.25137v1)
- **作者**: Jiyeon Han, Hiroo Maruyama, Lang Sheng Yun, Ali Mahdavi-Amiri, Hao Richard Zhang
- **发布时间**: 2026-12-16
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.25137v1](https://arxiv.org/pdf/2612.25137v1)
- **相关度评分**: 10/10

#### 英文摘要

We present SELFPro, an inverse procedural modeling method that recovers an editable facade program from a single image, capturing both the global layout and the detailed structure of individual elements. Unlike prior approaches limited to predefined assets or restricted parametric forms, SELFPro introduces a hierarchical representation combining facade-level layouts with element-level domain-specific languages (DSLs) for expressive modeling of complex window, balcony, and oriel forms. To recover this representation, SELFPro combines automatic structural type identification with specialized inference schemes for different facade elements, leveraging architectural repetition and symmetry. By associating repeated instances with shared parametric programs, our method enables fine-grained and consistent editing of facade elements alongside global structural modifications. Compared with a prior parametric baseline, our method offers greater expressiveness and improved structure recovery. Against the frontier model GPT-6 Astra Light, SELFPro places facade elements comparably and recovers window pane structure more accurately, while producing programs that need far fewer changes per edit, at about one-ninth the runtime.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6ce195bc-d8

---

### 4. CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context

- **ArXiv ID**: [2612.25099v1](https://arxiv.org/abs/2612.25099v1)
- **作者**: Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani
- **发布时间**: 2026-12-16
- **分类**: cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.25099v1](https://arxiv.org/pdf/2612.25099v1)
- **相关度评分**: 10/10

#### 英文摘要

Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development because black-box outputs can hallucinate, obscure the link between evidence and recommendations, and make the reasoning behind generated text difficult to verify. To address these problems, we present CPGLM, a model-independent, agentic prototype for rapid clinical practice guideline drafting. CPGLM connects a search guided by population, intervention, comparator and outcomes (PICO) with a guideline generation pipeline that extracts structured trial evidence from the retrieved studies, derives GRADE-style outcome profiles, identifies minimally important difference (MID) and responder threshold context, constructs Evidence-to-Decision records, drafts recommendations, and performs quality review before rendering a guideline. The design separates deterministic clinical logic from language model tasks. Rules determine recommendation strength, outcome grouping, and traceability checks, whereas the language model supports extraction, narrative annotation, recommendation prose, and adversarial review. Across six tasks and eight model configurations, the benchmark reported mean check pass rates of 100% for evidence-to-recommendation consistency and 28.2% for MID use. A separate retrospective audit of 11 archived outputs found that all 16 numeric threshold records linked to decision records, but only five linked to a recommendation. No reference conclusion was available for comparing recommendation direction in those 11 outputs. These results demonstrate the feasibility of an auditable drafting workflow and identify checks that still require expert interpretation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 436c1589-62

---

### 5. Query Likelihood, Three Decades Later

- **ArXiv ID**: [2612.25077v1](https://arxiv.org/abs/2612.25077v1)
- **作者**: Nour Jedidi, Sahel Sharifymoghaddam, Lingwei Gu, Jimmy Lin
- **发布时间**: 2026-12-16
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.25077v1](https://arxiv.org/pdf/2612.25077v1)
- **相关度评分**: 10/10

#### 英文摘要

Nearly three decades ago, Ponte and Croft proposed a language modeling approach to information retrieval where relevance was reinterpreted in terms of query generation probabilities. At the core of their approach was the estimation of query likelihood: the probability $\Pr(Q \mid D)$ that a language model (LM) estimated from a document $D$ would "generate" the observed query $Q$. While language models have advanced considerably since Ponte and Croft's work, the field has largely moved away from this approach. In this paper, we revisit query likelihood, asking a simple question: How effective is query likelihood when estimated with modern transformer LMs? To stay true to the unsupervised nature of Ponte and Croft's original approach, we use a "pure" LM that has undergone only next-token pre-training on unstructured text. To this end, we introduce transformer Query Likelihood (tQL), which estimates query likelihood directly using a decoder-only transformer LM pre-trained entirely from scratch. We apply tQL as a component within relevance-based LMs (i.e., RM1 and RM3) and as a standalone query likelihood reranker, two "classic" language modeling approaches in information retrieval where estimating $\Pr(Q \mid D)$ plays a central role. Using a "pure" transformer LM with just 0.6B parameters, we show that tQL can (1) substantially improve the estimation of relevance-based LMs and (2) serve as an effective unsupervised pointwise reranker. Taken together, our findings demonstrate that advances in language modeling have indeed led to substantial improvements in query likelihood estimation.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: a0c00d95-c7

---

### 6. Decoding Face Verification Decisions: A Locally Interpretable Boosted Features Approach in Video Archive Documentation

- **ArXiv ID**: [2612.24950v1](https://arxiv.org/abs/2612.24950v1)
- **作者**: Martin Winter, Helmut Neuschmied, Werner Bailer
- **发布时间**: 2026-12-16
- **分类**: cs.CV, cs.LG, cs.MM
- **PDF**: [https://arxiv.org/pdf/2612.24950v1](https://arxiv.org/pdf/2612.24950v1)
- **相关度评分**: 10/10

#### 英文摘要

Film and video archives hold vast collections of historically relevant content, and the (co-)appearance of specific persons is often one of the most interesting properties. However, while archive documentation often only provides a list of persons on item level, it is often desired to have more detailed metadata, describing which person is depicted in the content (and if so, where). So in this extended version of our conference paper from CBMI 2023 we obtain a set of sample images from web searches based on person names mentioned in the documentation, perform a face verification task using an AI-based method to determine whether (and where) a person appears in the content and furthermore analyse the influence of different proposed process conditions and types of errors in automated face sample retrieval on the end-to-end performance of the face verification process. In an additional step we propose to give the user deeper insights into the success or failure of the entire verification process and thus we apply our recently published explanation method for face verification from EUVIP 2022 to study how the explainability quality performance changes when applying it to completely different dataset. Furthermore, in addition to previous work in this extended version we also analyse the generalization capabilities of the explainability approach when transferring it between different databases, analyse and enhance the results, and study the contributions regarding different parts of the face for positive and negative verifications. Finally we show several explanation examples and present an improved visualization method for the explanations obtained.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7dad01e6-f6

---

### 7. Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges

- **ArXiv ID**: [2612.24877v1](https://arxiv.org/abs/2612.24877v1)
- **作者**: Peichun Hua
- **发布时间**: 2026-12-16
- **分类**: cs.IR
- **PDF**: [https://arxiv.org/pdf/2612.24877v1](https://arxiv.org/pdf/2612.24877v1)
- **相关度评分**: 10/10

#### 英文摘要

Retrievers decide which documents reach a user or a language model in search and retrieval-augmented generation (RAG). A growing body of work shows that retrievers also score documents by how they are written or presented, a tendency we call form bias. They may favor model-generated text over human text, short passages over long ones, evidence placed early in a document, literal term overlap, and particular surface formats. These preferences propagate downstream: they shape which sources a generator reads and cites, how much human-written content remains visible as generated pages enter the corpus, and what an evaluation concludes about a system. Although the empirical evidence is extensive, it remains scattered across studies that test isolated signals on different corpora and metrics, while rewriting a page with a language model simultaneously alters its provenance, length, style, and fluency. This survey organizes the literature by the manipulated signal, the pipeline stage that responds to it, and the outcome used to establish bias. We review evidence for each preference across model families, compare competing causal accounts, show that exposure, ranking quality, citations, and answer accuracy can diverge, and organize mitigations by their point of intervention. We conclude with open problems that existing work has not resolved, including retrievers retrained on polluted corpora, multi-step retrieval agents, adaptive content producers, and what a fair retriever should normatively prefer. A continuously maintained paper list is available at https://github.com/sarendis56/Awesome-Form-Bias-IR-RAG.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 51df5a63-ab

---

### 8. ReSight: Agentic Tracking for Referring Video Object Segmentation

- **ArXiv ID**: [2612.25148v1](https://arxiv.org/abs/2612.25148v1)
- **作者**: Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi
- **发布时间**: 2026-12-16
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.25148v1](https://arxiv.org/pdf/2612.25148v1)
- **相关度评分**: 10/10

#### 英文摘要

Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percentage points over propagating the same initial selection without further intervention. This result highlights the value of revisiting target identity and acting on new visual evidence throughout a video.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 7c2162f8-cf

---

### 9. MapSplat: Feed-Forward Geometry Beyond Visible Surfaces

- **ArXiv ID**: [2612.25145v1](https://arxiv.org/abs/2612.25145v1)
- **作者**: Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana...
- **发布时间**: 2026-12-16
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.25145v1](https://arxiv.org/pdf/2612.25145v1)
- **相关度评分**: 10/10

#### 英文摘要

Multi-view feed-forward networks have revolutionized the field of geometric reconstruction, typically by predicting depth (or point) maps and cameras for each of N input views. These methods are inherently 2.5D in that they are trained to predict only visible surfaces in each input view, with no signal to infer occluded geometry. We introduce MapSplat, an approach for extending feed-forward geometry engines to predict partially-occluded surfaces, or "2.6D" reconstructions. Our key insight is that instead of supervising individual 3D point predictions, we can instead predict 3D (Gaussian) primitives that can be differentiably rendered into depth maps and supervised with depth map losses beyond the visible extent. Because our 3D primitives are no longer individually supervised via a 1:1 mapping, they can potentially learn to model occluded geometry. To encourage this behavior, we train our models with rendering losses across N input views and K additional nearby views. From this perspective, differentiable rendering can be seen as a mechanism for "cheaply" scaling multi-view geometry predictions from N views into as if it were N+K inputs. In practice, we train MapSplat by adding a lightweight Gaussian prediction head to an existing N-view geometry predictor (MapAnything) and efficiently applying N+K depth rendering losses via splatting. While only requiring a small-scale training on ScanNet++V2, MapSplat achieves a 24% improvement in novel-region depth estimation over existing geometry estimators when evaluated on ScanNet++V2, ETH3D, and TartanAirV2.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: d27c7833-18

---

### 10. SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards

- **ArXiv ID**: [2612.25141v1](https://arxiv.org/abs/2612.25141v1)
- **作者**: Viet Nguyen, Chi Tran, Anh Nguyen, Vishal M. Patel
- **发布时间**: 2026-12-16
- **分类**: cs.CV, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.25141v1](https://arxiv.org/pdf/2612.25141v1)
- **相关度评分**: 10/10

#### 英文摘要

Unified multimodal models (UMMs) integrate multimodal understanding and image generation within a single model, but improving safety across both capabilities while preserving utility remains challenging. Our analysis shows that directly optimizing both tasks with GRPO and safety rewards improves understanding safety but does not improve image safety, whereas zero-shot prompt rewriting improves image safety but weakens generation quality on benign prompts. We propose SafeUMM, a safety alignment framework for UMMs that combines learned prompt refinement with utility-aware reward design. SafeUMM uses the model's understanding ability to rewrite harmful generation requests into safer alternatives before image synthesis, while leaving benign requests unchanged. To guide this process, we design rewards that balance safety with helpfulness, preservation of benign intent, and image faithfulness. These rewards discourage the model from achieving safety by discarding useful content. Understanding, refinement, and generation are jointly optimized with GRPO using separate advantages for each branch. Experiments on Janus-Pro and BAGEL show that SafeUMM improves safety in both understanding and generation while largely preserving their general capabilities.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 6ea79d75-e7

---

### 11. Tour the World Using Internet Photos

- **ArXiv ID**: [2612.25140v1](https://arxiv.org/abs/2612.25140v1)
- **作者**: Laith Tahboub, Vinayak Gupta, Hadi Alzayer, Jia-Bin Huang
- **发布时间**: 2026-12-16
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.25140v1](https://arxiv.org/pdf/2612.25140v1)
- **相关度评分**: 10/10

#### 英文摘要

Rendering smooth flythroughs from a few Internet photos is hard: the photos cover the scene sparsely and vary in lighting, weather, and transient content. Reconstruction methods are faithful to the observed views but require dense view coverage, while generative models produce sharp frames but can hallucinate. We present WorldTour, a method that generates long, camera-controlled videos in the appearance of a chosen reference photo, without per-scene optimization. We fine-tune a pretrained video world model to condition on the reference photo, the supporting photos, and its own generated frames, using both point-cloud projections and a spatial memory. The model takes scene structure from all photos, appearance from the reference, and temporal continuity from the generated frames. To learn these roles, we train on multiview captures, editing the supporting photos to vary lighting, weather, season, and transient objects while keeping the reference and target video unchanged. On MegaScenes, WorldTour produces coherent flythroughs, including full 360-degree orbits. On both the NeRF-OSR and Wild DL3DV datasets, WorldTour achieves favorable results compared with state-of-the-art methods.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 342ff108-92

---

### 12. BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget

- **ArXiv ID**: [2612.25139v1](https://arxiv.org/abs/2612.25139v1)
- **作者**: Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo, Gertjan J. Burghouts, Cees G. M. Snoek
- **发布时间**: 2026-12-16
- **分类**: cs.CV, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.25139v1](https://arxiv.org/pdf/2612.25139v1)
- **相关度评分**: 10/10

#### 英文摘要

Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0a62d1b3-8a

---

### 13. OSKA: Open-Schema Skeleton Construction for Diverse Animal Anatomy

- **ArXiv ID**: [2612.25136v1](https://arxiv.org/abs/2612.25136v1)
- **作者**: Tianye Ding, Qixing Huang, Georgios Pavlakos
- **发布时间**: 2026-12-16
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.25136v1](https://arxiv.org/pdf/2612.25136v1)
- **相关度评分**: 10/10

#### 英文摘要

Animal pose estimation typically localizes predefined anatomical landmarks, but the diversity of animal anatomy makes this assumption limiting. Different animals require different landmarks, connections, and skeletal representations. We introduce open-schema skeleton construction, a task in which the anatomical skeleton itself must be inferred from a single image, including which landmarks are applicable, how they connect, where they lie, and whether their locations can be reliably established. We propose OSKA, a training-free agentic framework that leverages the anatomical knowledge of vision-language models (VLMs) to construct image-specific skeletons. Rather than predicting the entire skeleton at once, OSKA first identifies anatomical parts and their connections, then progressively grounds individual landmarks using local visual evidence and previously established structure, withholding coordinates that the image does not support. We further introduce VerteSkel, an expert-adjudicated benchmark spanning 100 vertebrate species across ten body plans. Our experiments reveal that directly prompting a frontier VLM frequently fails to localize anatomical joints, even when their identities are provided. Without a predefined landmark schema, OSKA achieves 58.7% joint coverage, compared with 47.2% for direct prediction using the same VLM and 57.9% for individual annotators scored against the adjudicated reference. With the reference landmark inventory provided, OSKA improves joint coverage from 48.4% to 61.2%. Project website: https://jerrygcding.github.io/oska/

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 2c876bdd-2e

---

### 14. Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation

- **ArXiv ID**: [2612.25124v1](https://arxiv.org/abs/2612.25124v1)
- **作者**: Kevin Sheridan, Andrea Cohen, True Price, Akash Bapat, Luc Oth
- **发布时间**: 2026-12-16
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.25124v1](https://arxiv.org/pdf/2612.25124v1)
- **相关度评分**: 10/10

#### 英文摘要

Visual disambiguation ,differentiating images of similar structures or places, remains a critical challenge in 3D reconstruction from photo collections. Recent works have successfully used geometrically pretrained representations as a foundation for pairwise visual disambiguation. However, their effectiveness for the task remains insufficiently understood. We introduce R2R, a method for multi-view visual disambiguation that leverages geometric pretraining at its core. Through data and model scaling ablations, we show that pairwise visual disambiguation performance predictably improves with the pairwise reconstruction performance of the pretrained backbone. We also explore how geometric pretraining impacts out-of-domain generalization for pairwise visual disambiguation and its implications for data efficiency. We demonstrate the effectiveness of multi-view visual disambiguation for the task of outlier frame rejection, where R2R is 4x faster while being more precise than the next best method. Additionally, we show that R2R's built-in multi-view guided matching can be used to improve camera pose estimation AUC at 3° by 28%.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9d33d227-b1

---

### 15. Theta: A Foundation Model of Neural Networks

- **ArXiv ID**: [2612.25075v1](https://arxiv.org/abs/2612.25075v1)
- **作者**: Boris Knyazev, Urban Lutz, Damian Falk, David Jin, Aron Asefaw...
- **发布时间**: 2026-12-16
- **分类**: cs.LG, cs.AI, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.25075v1](https://arxiv.org/pdf/2612.25075v1)
- **相关度评分**: 10/10

#### 英文摘要

Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, differentiable latent space and decodes latents back into functional weights. Although Theta is only pretrained with a reconstruction objective, it shows several capabilities out of the box: (i) Embedding, (ii) Reconstruction and refinement, and (iii) Latent optimization. Larger Theta models are better on most tasks, and at equal compute a larger model helps more than more training tokens.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: fcb49e69-78

---
