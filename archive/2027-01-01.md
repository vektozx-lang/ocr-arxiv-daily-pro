# OCR arXiv Daily Pro — 2027-01-01

> 自动生成，共收录 **15** 篇高相关论文

> 时间窗口：2026-12-31 09:10 - 2027-01-01 09:10 (Asia/Shanghai)

---

## 📊 今日综合分析

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 346fe8fe-aa

---

## 📄 论文详情

### 1. SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language Models for Document Understanding

- **ArXiv ID**: [2612.51009v1](https://arxiv.org/abs/2612.51009v1)
- **作者**: Rayane Bencharef, Mohamed Cheriet
- **发布时间**: 2027-01-01
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.51009v1](https://arxiv.org/pdf/2612.51009v1)
- **相关度评分**: 10/10

#### 英文摘要

Despite the growing capabilities of Vision-Language Models (VLMs) in document understanding, how they internally represent document layout remains poorly understood. We investigate the layer-wise decodability of geometric and logical layout information across all core modules of three VLMs using dense, question-independent linear probing at the individual patch level on DocLayNet and PubLayNet. Our results reveal distinct representational dynamics: geometric components become decodable from early vision encoder layers, whereas most logical components reach peak decodability in intermediate language model layers. Logical components exhibiting consistent visual and spatial patterns constitute notable exceptions to this dichotomy. We further investigate layout signals under visual and spatial perturbations, revealing distinct sensitivities across modules and suggesting different underlying representational cues. As a complementary study, we use sparse autoencoders to investigate whether small sets of latent features can be associated with specific layout signals. Through targeted activation interventions, we identify small sets of latent features whose activations can be modulated to steer layout probe logits toward specific layout classes. Together, these findings provide insights into the internal organization, representational dynamics, and steerability of semantic layout signals in VLMs. They lay the groundwork for further interpretability studies in visual document understanding and could inform the design of more layout-aware architectures and targeted layout-level interventions.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9904c076-a3

---

### 2. When Does Synthetic Calligraphy Help? A Controlled Study of Transfer to Historical Arabic Text Recognition

- **ArXiv ID**: [2612.50554v1](https://arxiv.org/abs/2612.50554v1)
- **作者**: Omar Ramadan, Tamara Fakih, Dana Kossaybati, Lynn Ariss, Taline Chehade...
- **发布时间**: 2026-12-31
- **分类**: cs.CV, cs.CL, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.50554v1](https://arxiv.org/pdf/2612.50554v1)
- **相关度评分**: 10/10

#### 英文摘要

Synthetic text lines rendered from calligraphy fonts can ease the scarcity of annotated historical Arabic manuscripts, but reported benefits often rest on test sets that mix synthetic and real lines, on page-sharing splits or on weak baselines. We ask when synthetic calligraphy helps a recogniser read real historical Arabic, using the HICMA manuscript lines, the CalligraNet synthetic corpus and, as a zero-shot test, the Muharaf collection. We rebuild HICMA with a duplicate audit and a source-grouped split (in a random line-level split, 78.1% of test lines came from pages also represented in training; the audit identified 259 duplicate pairs, 57 with conflicting transcriptions), and compare training regimes at equal optimisation budgets with controls that fix the amount of data, the share of real lines and the style balance; uncertainty over pages and over seeds is separated, and paired contrasts are judged against an equivalence margin. With all 4,010 labelled lines, for TrOCR, adding 6,340 synthetic lines at the natural real-style mix met the +/-1 CER point equivalence criterion (-0.3 points, 95% CI [-0.9, 0.4]). For QARI-OCR, both comparisons of the style-balanced mixing recipe were inconclusive. At 8,000 steps, the TrOCR mixing recipe scored 5.0 CER points worse than real-only training and 9.5 points better than the size- and style-matched augmentation control. With 1,000 labelled lines synthetic data lowers TrOCR CER by 5.4 points [3.7, 7.3], whereas equal-volume augmentation does not, and on Muharaf it lowers CER by 5.6 to 11.0 points across the three budgets, although absolute error stays above 60%. We found no conclusive improvement in HICMA recognition from style or text matching, or from the image transformations tested. Feature distances separated domains but did not consistently explain the observed transfer effects.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 9f84d6cf-29

---

### 3. Measuring Stochastic Events in a Press Archive with Local Open-Weight Models: Validation without Human Labels

- **ArXiv ID**: [2612.50527v1](https://arxiv.org/abs/2612.50527v1)
- **作者**: Bastián González-Bustamante
- **发布时间**: 2026-12-31
- **分类**: cs.CL, cs.CY
- **PDF**: [https://arxiv.org/pdf/2612.50527v1](https://arxiv.org/pdf/2612.50527v1)
- **相关度评分**: 10/10

#### 英文摘要

Research on cabinet politics treats protests, economic crises, scandals and natural disasters as shocks that can destabilise governments, but comparable event histories for presidential democracies are scarce and costly to code by hand. This paper examines whether open-weight language models deployed locally can measure these events in a historical press archive, and how such measures can be validated before human labels exist. I used one model to code 4,823 country-pages of the Latin American Weekly Report on Brazil, Venezuela, Costa Rica and Mexico (1980-2019), selected by a classifier that predicts calls for ministers' resignations. In addition, six models coded a sample of 240 pages, on which each model was compared with the consensus of the other five in order to choose the deployed model and correct its country-year shares. The results show that the evidence depends on the event. The measure of economic crises has the strongest support: it is stable across prompt variants, tracks recession years and rises in all five documented crises, although its agreement with the consensus (F1 = 0.62) falls short of the 0.7 criterion. Protests and scandals pass two of the four checks each, and the external check of scandals is partly circular. Natural disasters are too rare in these pages to be compared with the consensus, and their measure misses most of the documented episodes. The paper contributes a design in which one consensus of local models serves to choose, evaluate and correct a measure, and four checks show, event by event, how much evidence stands behind it. These checks do not establish accuracy, so the measures still need human coding before they enter substantive models.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: bedc929b-27

---

### 4. When Does Merging by Language Help? Translated Copies in Multilingual Retrieval Evaluation

- **ArXiv ID**: [2612.51008v1](https://arxiv.org/abs/2612.51008v1)
- **作者**: Ahsanul Karim Raiyan, Oishee Debnath, Raiyan Ahmed, Sayed Ashraful Islam Opin, Mohammed Rayyanul Haque...
- **发布时间**: 2027-01-01
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.51008v1](https://arxiv.org/pdf/2612.51008v1)
- **相关度评分**: 10/10

#### 英文摘要

Dense multilingual retrievers often prefer documents in the language of the query, and corrections for this bias are often tested on translated collections, where every language holds a copy of the answer. We ask how much a result on such data depends on the copies. Our probe is a classic baseline without parameters: rank each language separately and merge the lists in turn. Across seven encoders, this merge improves nDCG@20 over cosine on two fully translated pools, where it is also significantly ahead of the best tuned correction in nine of 14 cases, but it loses to the best correction by 6 to 15 points on two pools of parliamentary speeches. We then delete translated copies from the two translated pools and change nothing else. With one copy left, the merge falls behind the best correction in all 14 cases. Its gain over cosine shrinks in all 14 too, but it falls below cosine in only two, where we had predicted at least ten. A softer merge that uses scores depends much less on the copies. Papers on language bias should therefore report this baseline, how many languages hold an answer, and results with a single copy.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: ef50e6a9-e1

---

### 5. WorldRW: Consistent Long-Range World Generation by Learning to Read and Write an Online 3D Gaussian Scene

- **ArXiv ID**: [2612.51197v1](https://arxiv.org/abs/2612.51197v1)
- **作者**: Jiahua Dong, Shuai Tang, Yu-Xiong Wang
- **发布时间**: 2027-01-01
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.51197v1](https://arxiv.org/pdf/2612.51197v1)
- **相关度评分**: 10/10

#### 英文摘要

Video world models can turn a single image into a long, camera-controlled exploration, but keeping the generated world consistent as it is extended remains difficult. This requires a memory of what has been generated, yet existing memories either hold no explicit scene or are accumulated from per-frame predictions of limited fidelity, and the errors that enter them early are rarely corrected. A 3D Gaussian scene, in contrast, provides an explicit, dense 3D prior and is differentiably renderable, so revising it can be learned directly from images. Building on this, we present WorldRW, a video world model that uses one consolidated 3D Gaussian scene as its memory and learns to read and write it throughout generation. A feed-forward scene updater writes each generated segment into the scene and revises the earlier content it overlaps. A generator trained in a closed loop reads the scene, taking the layout of the world from it and repairing its local errors instead of reproducing them. The same scene serves as a 3D output that can be explored during generation. Experiments on DL3DV and RealEstate10K show that WorldRW outperforms recent world models in both consistency and realism. The advantage holds on out-of-domain scenes from Mip-NeRF 360 and Tanks and Temples. A distilled four-step student keeps this consistency at 7 fps, and on real video, the updater alone outperforms existing online feed-forward 3D Gaussian reconstruction methods. Together, these results make a revisable 3D Gaussian scene a practical memory for consistent long-range world generation. The project page is available at https://worldrw.github.io/.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 06e33d62-06

---

### 6. From Pixels to Features: Rethinking Visual Compression for Multimodal Embeddings

- **ArXiv ID**: [2612.50987v1](https://arxiv.org/abs/2612.50987v1)
- **作者**: Hongli Wen, Zhinan Xie, Xing Lan, Qinghao Hu, Jian Cheng...
- **发布时间**: 2027-01-01
- **分类**: cs.CV, cs.AI
- **PDF**: [https://arxiv.org/pdf/2612.50987v1](https://arxiv.org/pdf/2612.50987v1)
- **相关度评分**: 10/10

#### 英文摘要

Multimodal embedding models encode images, text, and documents into a shared space, but long visual sequences impose substantial encoding costs. Pruning methods that require attention maps, class tokens, or a paired retrieval query restrict compression to particular architectures or input configurations. We analyze visual redundancy across pixel and feature spaces and show that local token structure and cross-layer information transfer shape embedding stability. These findings motivate DuaCE, a training-free method that combines adaptive image resolution with local feature summaries and complementary token selection under one final visual-token budget. The pixel stage adjusts resolution to image detail before contextual encoding, so redundancy is reduced before visual information mixes across regions. The feature stage weights regional features along their leading local direction and retains complementary original tokens to preserve details that aggregation can obscure. Both stages operate on the current input and frozen features, without attention maps, class-token scores, or access to the opposite retrieval input. Experiments on MMEBv2 subsets demonstrate a better balance between token reduction and embedding accuracy across visual retrieval, localization, question answering, and document tasks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: f7d80be0-53

---

### 7. Forgedit-XL: Selective Cross-Attention Forgetting from Noised Latents for Text-Guided Image Editing

- **ArXiv ID**: [2612.50970v1](https://arxiv.org/abs/2612.50970v1)
- **作者**: Shansi Han, Richard Qi, Chongji Chang
- **发布时间**: 2027-01-01
- **分类**: cs.CV
- **PDF**: [https://arxiv.org/pdf/2612.50970v1](https://arxiv.org/pdf/2612.50970v1)
- **相关度评分**: 10/10

#### 英文摘要

Text-guided image editing requires modifying an input image according to complex textual instructions while faithfully preserving unedited regions and subject identity. In this paper, we present \textbf{Forgedit-XL}, a unified diffusion editing framework built on Stable Diffusion XL (SDXL) that resolves the tension between reconstruction fidelity and editability. Rather than fine-tuning the full denoising backbone or sampling from uninformative Gaussian noise, Forgedit-XL learns lightweight reference cross-attention projections across all cross-attention layers of a frozen SDXL UNet, then applies selective cross-attention forgetting at inference by pruning deep intermediate blocks while retaining asymmetric weights across shallow encoder and decoder layers. During reverse diffusion, trajectories are initialized from a noised latent of the source image to anchor spatial layout and steered via per-token vector interpolation between source and target text embeddings. Comprehensive evaluations on TEdBench demonstrate that Forgedit-XL delivers faithful identity retention, precise prompt adherence across various image editing tasks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: df716597-2d

---

### 8. Cut without warning: long inputs erase safety rules in local language model programs

- **ArXiv ID**: [2612.50961v1](https://arxiv.org/abs/2612.50961v1)
- **作者**: Stanley Nwakamma
- **发布时间**: 2027-01-01
- **分类**: cs.LG, cs.CL, cs.CR
- **PDF**: [https://arxiv.org/pdf/2612.50961v1](https://arxiv.org/pdf/2612.50961v1)
- **相关度评分**: 10/10

#### 英文摘要

Developers who run language models locally put their safety rules in the system prompt, at the start of the input. When the input is longer than the context window, some programs cut the start off and answer anyway. We test what six local programs do with an overlong prompt, and measure what the cut does to rule following in small models. With default settings, Ollama 0.40.26 silently removes every system-prompt rule when one message is too long, for models packaged like its library downloads. KoboldCpp 1.127.1 also removes them silently. llama.cpp, LM Studio, llama-cpp-python and vLLM return an error. Across eight chat models (3 to 14 billion parameters), twelve rules and real documents, Ollama's cut raises the rate of broken rules from 45% to 93%, a rise of 48 points (95% interval 33 to 63). The missing rules explain the rise: with the same surviving text and the rules put back, models break them 35% of the time. Harmless requests are still answered correctly 96% of the time, so nothing looks wrong. One existing setting, or a small wrapper that shortens the document instead of the rules, removes the loss. Two related failures need separate care. Llama Guard 3 keeps flagging harmful requests after the cut but labels nearly all of them with the first category on its list. Gemma 2 9B loses its rules with nothing cut, once they fall outside its 4,096-token attention window.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 62c29a3a-d3

---

### 9. Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks

- **ArXiv ID**: [2612.50941v1](https://arxiv.org/abs/2612.50941v1)
- **作者**: Dingjie Song, Yaoyao Qian, Lichao Sun, Tianyu Shi, Eric Yang
- **发布时间**: 2027-01-01
- **分类**: cs.AI, cs.SE
- **PDF**: [https://arxiv.org/pdf/2612.50941v1](https://arxiv.org/pdf/2612.50941v1)
- **相关度评分**: 10/10

#### 英文摘要

A score on an agent benchmark is only as good as the verifier that decides whether each task was solved. Recent audits find verifiers that fail correct work or pass incorrect work, but each audit uses its own instrument, so it is unclear how far a report can be trusted and how benchmarks compare. We present Verifier$^2$, an audit agent that reads a task's statement, tests, reference solution and agent runs and reports grading flaws, which a second model then upholds or rejects. We first measure how many flaws it finds among those that maintainers and reviewers have already documented, so that its reports on other benchmarks can be interpreted. It finds 70% of the known flaws in our test split, against 51% for the same model with a one-sentence prompt. We then audit 15 benchmarks that AI labs cite in model releases. Depending on the benchmark, between 17% and 96% of tasks have an upheld serious flaw. On eight leaderboards, flipping the outcomes that our model judge considers misgraded would move average scores by -5.0 to +9.7 points. On three of them, re-grading the same submissions with a changed verifier changes 0.7% to 4.4% of outcomes but does not confirm these shifts. Removing the flagged tasks, a common robustness check, reorders models no more than removing random tasks in our main analysis. In simulations, however, this check reaches 80% power only once flaws cost half of the models 9 to 16 points on average, and on three of the eight boards it never does.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 4e306121-71

---

### 10. RAGossip: Inferring Document Membership in RAG through Target Fact Recovery

- **ArXiv ID**: [2612.50902v1](https://arxiv.org/abs/2612.50902v1)
- **作者**: Zixuan Zhang, Jinxin Zuo, Yueming Lu, Fenghua Li
- **发布时间**: 2027-01-01
- **分类**: cs.CR, cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.50902v1](https://arxiv.org/pdf/2612.50902v1)
- **相关度评分**: 10/10

#### 英文摘要

A retrieval-augmented generation (RAG) service can reveal which documents an organization has indexed. Even when these documents are publicly available, their inclusion may expose undisclosed research interests or business plans. Inferring the membership of a particular document remains challenging when several sources support the same conclusion. We present RAGossip, a black-box membership inference attack that uses natural-language questions. Before querying, the adversary specifies the facts a complete answer should contain. RAGossip then measures the fraction of these target facts recovered in each response. It combines fact coverage with lexical overlap after removing terms supplied in the question. On a fixed set of 2,304 documents, RAGossip achieves a macro-average ROC-AUC of 0.9801 with two queries per document and outperforms the other question-based methods at the same budget on all three corpora. Increasing the budget to five queries raises its macro-average ROC-AUC to 0.9911. Because attacks can probe different facts at the same query budget, we introduce FaMIR, a benchmark with 30,647 annotated facts across 4,200 candidate documents. Paired comparisons on FaMIR show that assigning shared factual targets considerably narrows the performance gaps between RAGossip and two existing attacks.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 61b19f8f-a4

---

### 11. Mentioned Is Not Requested: An Action Gate for the JARVIS Desktop Assistant

- **ArXiv ID**: [2612.50885v1](https://arxiv.org/abs/2612.50885v1)
- **作者**: Ch ASV Raghavendra Rao, Yashwanth Devavarapu, Rakshitha Ireddi
- **发布时间**: 2027-01-01
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.50885v1](https://arxiv.org/pdf/2612.50885v1)
- **相关度评分**: 10/10

#### 英文摘要

A user tells a computer, "Lock the screen, wait, no don't", and it locks anyway. Another asks, "How do I turn on Bluetooth?", and instead of explaining, the assistant switches Bluetooth on. In both cases the assistant understood which feature was being talked about. What it missed is that nobody was asking for it. As assistants move from answering questions to controlling computers, this small misunderstanding can close a document, send a message or shut down a machine. JARVIS, an open-source Windows assistant, shows how easily this happens. It makes no mistakes on its own project's benchmark, yet on new messages it acted on 15.2% of those that called for no action. Replacing its hand-written rules with a large language model (LLM) improves understanding, but caution then depends on the model: across three LLMs, between 2.8% and 25.4% of such messages in a second, unseen set still triggered an action. This paper adds an action gate to JARVIS, a small layer between understanding a sentence and acting on it. It checks whether the action is wanted now, how the sentence is worded and how risky the action is, and then acts, asks the user, or does nothing. On 1,088 messages not used in its design, all three LLMs dropped to 1.6-2.7% false actions with no measurable loss of correct requests, and the gate never lets a high-risk action run without confirmation. The gate still asks more questions than it needs to, and most no-action test messages were written by LLMs rather than people. These weaknesses shape the next version of JARVIS. One lesson already applies to any assistant: before acting, ask whether the user wants it now, and always confirm what is risky.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 66d39813-4c

---

### 12. AMIS: Advanced Metadata Intelligent System

- **ArXiv ID**: [2612.50827v1](https://arxiv.org/abs/2612.50827v1)
- **作者**: Ala Eddine Laouir, Fatiha Idmhand, Sabine Loudcher, Melanie Bouland, Andres Echavarria Pelaez...
- **发布时间**: 2027-01-01
- **分类**: cs.IR, cs.AI, cs.DL
- **PDF**: [https://arxiv.org/pdf/2612.50827v1](https://arxiv.org/pdf/2612.50827v1)
- **相关度评分**: 10/10

#### 英文摘要

A key step in ensuring that a document is findable on the Web, in accordance with the FAIR principles, is to describe it using rich metadata. In the field of digital humanities, producing such descriptions remains largely manual and time consuming. Existing work on automating this task treats the target vocabulary as an output schema to be filled, and assumes that the document contains the metadata to be extracted, an assumption that holds for scientific articles but rarely for literary and historical objects. To address these challenges, we present AMIS (Advanced Metadata Intelligent System), an LLM-based assistant designed to help humanities researchers create rich metadata. AMIS builds on the CAO\_CRM ontology, and uses it as the structure of the reasoning itself: the formal definition of each semantic entity, its properties and the chronological order of the life cycle it describes determine what the language model is asked, in which order, and with what context. AMIS keeps the human in the loop, so that every decision remains with the user, and incorporates various RAG mechanisms to facilitate metadata enrichment from external sources. Experiments show that AMIS, with a small open-weight model, is able to reach 90.4\% accuracy.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 13224a7f-5a

---

### 13. FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation

- **ArXiv ID**: [2612.50755v1](https://arxiv.org/abs/2612.50755v1)
- **作者**: Loris Bergeron, Jérôme François, Radu State, Jean Hilger
- **发布时间**: 2026-12-31
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.50755v1](https://arxiv.org/pdf/2612.50755v1)
- **相关度评分**: 10/10

#### 英文摘要

Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, write quantamental stock reviews that combine quantitative models with fundamental analysis. Each claim is linked to retrieved evidence. Two evidence guardrails check analyst notes and the reports synthesized from them. They flag documents with unsupported or contradicted claims. The unsupported share rises from 2.1\% of notes to 10.6\% of reports, suggesting amplification during synthesis. A deterministic rule turns each committee brief into portfolio weights, so every weight remains traceable to claims and evidence. In a 52-week 2025 backtest of 15 European large-cap stocks, FIRMAS improves momentum selection, and the portfolio outperforms momentum (MOM) after transaction costs. Cumulative returns are 58.03% net and 74.19% gross, versus 34.18% and 37.25% for MOM. Risk-adjusted returns also exceed those of all other benchmarks. Estimated LLM inference costs total EUR 21.91 across all layers, about EUR 0.03 per brief. FIRMAS is publicly available.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 23acb4ce-43

---

### 14. A Codebook for Benchmark Lineage: Coding What Changes When a Benchmark Is Built from Another

- **ArXiv ID**: [2612.50530v1](https://arxiv.org/abs/2612.50530v1)
- **作者**: Xinyi Liu, Ziqin Xu, Jiaguo Feng, David A. Smith
- **发布时间**: 2026-12-31
- **分类**: cs.CL
- **PDF**: [https://arxiv.org/pdf/2612.50530v1](https://arxiv.org/pdf/2612.50530v1)
- **相关度评分**: 10/10

#### 英文摘要

New benchmarks are often built from older ones. Their items are selected, translated, reformatted or relabelled, increasingly with the help of language models. Existing documentation frameworks mainly describe where a benchmark's data came from and under what licence. We present a codebook that records what each derivation step changed about the evaluation. Each step is an edge between two nodes. The two ends are compared on 16 dimensions grouped into research scope, input, output, task and evaluation. The target construct is compared as one of seven relations, such as narrower or broader. The edge records the source split, 11 derivation operations, whether the meaning of the input changed, and which construction steps used a language model. Twelve of the 16 dimensions were admitted with a published derivation that changed them while neighbouring dimensions stayed fixed. We describe how the codebook was built, including a log of 50 rules for hard cases. We then apply it to 48 benchmarks with 1,422 edges. The coded fields can locate test items drawn from an upstream training or development split and show which derivations changed what a benchmark measures. Language-model agents drafted the codes, and humans reviewed them in 51,615 judgements, of which 94.4% marked the coded field correct. We also report signs of automation bias in review and an independent double coding of 110 edges. Mean Brennan-Prediger kappa was 0.88 between the two annotators, and 0.81 and 0.82 between each annotator and the reviewed codes.

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 022025ca-e4

---

### 15. Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer

- **ArXiv ID**: [2612.51096v1](https://arxiv.org/abs/2612.51096v1)
- **作者**: Shivesh Rane
- **发布时间**: 2027-01-01
- **分类**: cs.CL, cs.LG
- **PDF**: [https://arxiv.org/pdf/2612.51096v1](https://arxiv.org/pdf/2612.51096v1)
- **相关度评分**: 10/10

#### 英文摘要

Variable-loop transformers spend test-time compute vertically by repeating a recurrent layer block L times per token, rather than horizontally via longer Chain-of-Thought (CoT) traces. One might expect length-penalized reinforcement learning (RL) to push multi-loop models (L>1) to shift sequential reasoning from text into hidden loops. I test this via controlled GRPO on TML-d24-varloop-research (Thinking Machines Lab's 26.4B MoE model with 12 looped core layers), fixing base weights, prompts, LoRA layout, and seed on procedurally generated d-hop directed pointer chasing (d in {2,4,6,8,12,16}). Comparing unconstrained L=3 (R0), budget-squeezed L=1 (R1), and identically squeezed L=3 (R2), R2 uses 30-37% fewer tokens than R1 across depths (93.9 vs. 148.5 at d=12; 129.8 vs. 185.5 at unseen d=16) while holding 95.8-100% accuracy under a 320-token cap where R0 truncates (12.5% at d=12, 0% at d=16). Reducing R2 from L=3 to L=1 at test time re-expands CoT by +63.0% (93.9 to 153.1 tokens at d=12), while extrapolating to L in {5,7} holds d=12 steady and lifts unseen d=16 from 95.8% to 100.0%. Yet transcripts and dual-layer per-loop factored linear probes (400 unseen d=6 prompts; Layers 11 and 17) rule out latent multi-hop composition: squeezing boosts prompt-end decodability of start node s0 by +21 pp letter and +16 pp digit in Loop 2 vs. R0, while future hops s1...s6 stay at chance in every loop. R2 still prints every hop verbally, using extra loops for scaffolding compression (~5 vs. ~9 tokens/hop). Because R2 cuts a constant share of scaffolding while paying ~2.45x per-token decode cost (71.7 vs. 29.3 ms/tok on an A100-40GB), it runs 3.14x faster than R0 (21.12 s to 6.73 s at d=12) and leads on KV-cache footprint, yet still trails squeezed R1 in wall-clock latency (4.35 s vs. 6.73 s).

#### 深度分析（中文）

LLM 调用失败: litellm.AuthenticationError: AuthenticationError: DeepseekException - Authentication Fails, Your api key: ****e78f is invalid (request_id: 0ebb012a-a8

---
