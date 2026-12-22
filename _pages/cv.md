---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p style="margin-bottom: 20px;">
  <a href="{{ base_path }}/files/Haolin_CV.pdf" class="btn btn--primary" target="_blank" rel="noopener noreferrer">
    <i class="fa fa-download" aria-hidden="true"></i> Download Full CV (PDF)
  </a>
</p>

Education
======
* **Hong Kong University of Science and Technology (HKUST)**, Hong Kong SAR  
  * **Ph.D. Student in Individualized Interdisciplinary Program (IIP)**  
  * *Fall 2026 – Present*  
  * **Supervisors:** Prof. Yike Guo, Prof. Sirui Han  
  * **Research Interests:** Natural Language Processing, Agents, Reinforcement Learning

* **Hong Kong University of Science and Technology (HKUST)**, Hong Kong SAR  
  * **B.S. in Data Science and Technology**  
  * *Sept. 2022 – Jun. 2026*

* **University of Virginia (UVA)**, Charlottesville, VA, USA  
  * **Fall Exchange Program**  
  * *Aug. 2024 – Dec. 2024*

Internship Experience
======
* **Data Scientist**, Super Cat Technology (Team of 4) – Hong Kong (*Dec. 2023 – Jan. 2024*)
  * Constructed an AI Agent that can listen and speak with the user for Customer Service Training purposes.
  * Applied the LoftQ quantization method to fine-tune the FLAN-T5 model to reduce the number of tokens, evaluating its performance against the original model for downstream tasks.
  * Fine-tuned the Distil Whisper speech recognition model using knowledge distillation, to achieve improved accuracy and performance, with a specific focus on enhancing recognition of industry-specific jargon.
  * Applied Multimodal Retrieval Augmented Generation (texts and images) for fashion product recommendations.

Research Experiences
======

### Direction 1: Multi-Agent Systems & NLP for Database/Finance/Education

* **HarnessSQL: Harness-Native Training for SQL Agents in Realistic Database Environments**  
  *International Conference on Learning Representations (ICLR 2027, First Author)* (*May 2026 – Sep. 2026*)  
  *HKUST · Supervisors: Prof. Yike Guo, Prof. Sirui Han*  
  * Proposed **HarnessSQL**, a harness-native post-training framework that bridges the train-deploy mismatch by preserving stateful, multi-turn database interaction throughout both SFT and RL.
  * Built isolated execution sandboxes with hidden execution oracles; collected verified teacher trajectories directly inside target SQL harnesses for full-sequence SFT, followed by execution-reward RL (DAPO).
  * Significantly boosted execution accuracy on Spider 2.0-SQLite (**15.5% $\rightarrow$ 45.2%** on Qwen3-8B and **22.2% $\rightarrow$ 54.8%** on Qwen3-14B), demonstrating robust OOD generalization on BIRD-Interact and LiveSQLBench.

* **EvoQuantLab: Training-Free Dual-Loop Evolution for Auditable Quantitative Research**  
  *ACL on submission (First Author)* (*Jun. 2026 – Sep. 2026*)  
  *HKUST · Supervisors: Prof. Yike Guo, Prof. Sirui Han*  
  * Proposed **EvoQuantLab**, a training-free, dual-loop self-evolving framework for automated alpha factor discovery, addressing token inefficiency and severe backtest overfitting in LLM agent workflows.
  * Designed an inner Genetic-Programming (GP) loop to evolve typed factor expressions under structural constraints, coupled with an outer diagnosis loop that audits cross-cycle evidence to drive protocol-level evolution.
  * Demonstrated superior out-of-sample (OOS) performance across asset classes, achieving **18.34%** (CSI 500) and **21.30%** (S&P 500) annualized returns in daily equities, and **37.91%** annualized return in hourly crypto markets.

* **MARS-SQL: A Multi-agent Reinforcement Learning Framework for Text-to-SQL**  
  *International Conference on Machine Learning (ICML 2026, First Author)* (*May 2025 – Sep. 2025*)  
  *HKUST · Supervisor: Prof. Yi R. (May) Fung*  
  * Proposed **MARS-SQL**, a multi-agent framework composed of a Grounder for schema linking, a Generator for query construction, and a Verifier for final selection to handle complex Text-to-SQL queries.
  * Developed the core Generator agent trained via a multi-turn RL policy, using a ReAct-style loop to iteratively execute SQL actions and self-correct based on live database feedback.
  * Achieved state-of-the-art performance, scoring **77.84%** on the Bird dev set and **89.75%** on the Spider test set, demonstrating robust and accurate SQL generation.

* **ExeSQL: Execution-Driven Multi-Dialect Text-to-SQL Generation**  
  *Findings of EMNLP 2025 (Co-first Author)* (*Feb. 2024 – Feb. 2025*)  
  *HKUST · Supervisor: Prof. Xiaofang Zhou*  
  * Developed **ExeSQL**, an execution-aware text-to-SQL framework that improves SQL generation across different database dialects. [[Paper](https://aclanthology.org/2025.findings-emnlp.1320/)]
  * Designed an execution-based refinement process, using real-time database validation to iteratively improve SQL correctness. Applied Direct Preference Optimization (DPO) to train the model to distinguish correct SQL queries, further enhancing execution reliability.
  * Fine-tuned Deepseek-Coder-7B on 20.6k supervised samples and 8k preference pairs of multi-dialect SQL dataset, achieving **15.2%** and **13.21%** accuracy gains over GPT-4o on PostgreSQL and MySQL.

* **ClinTutor-R1: Advancing Scalable and Robust One-to-Many Alignment in Clinical Socratic Education**  
  *International Conference on Machine Learning (ICML 2026 Spotlight, Second Author)* (*Jul. 2025 – Sep. 2025*)  
  *HKUST · Supervisor: Prof. Yi R. (May) Fung*  
  * Proposed a high-fidelity, multi-agent simulation framework to train a Socratic AI Tutor for the complexities of clinical medical education, grounded in real-world ward round dynamics.
  * Innovatively introduced diverse Patient agents to create realistic training scenarios and a critical Safety Supervisor to ensure medical accuracy and psychological safety in all instructional content.
  * Designed the framework to generate a large-scale dialogue dataset for training a single, powerful AI Tutor capable of providing adaptive Socratic guidance for diverse learners.

### Direction 2: Foundation Models: Generation & Evaluation

* **On Stable Long-Form Generation: Benchmarking and Mitigating Length Volatility**  
  *International Conference on Machine Learning (ICML 2026, Co-first Author)* (*Jun. 2025 – Sep. 2025*)  
  *HKUST · Supervisor: Prof. Yi R. (May) Fung*  
  * Proposed **VOLTBench**, a novel benchmark designed to systematically quantify and evaluate the length volatility of long-form generation in Large Language Models (LLMs).
  * Identified critical internal failure patterns (e.g., Attention Collapse) by analyzing attention traces, and proposed **GLoBo** (Stable Generation via Logits Boosting), a training-free, decoding-stage strategy to mitigate this instability.
  * Validated that GLoBo improves the base model’s mean output length by **148%** and reduces length volatility by **69%**, while preserving high generation quality.

* **Does Synthetic Layered Design Data Benefit Layered Design Decomposition?**  
  *CVPR on submission (Co-first Author)* (*Sep. 2025 – Present*)  
  *HKUST · Supervisor: Prof. Qifeng Chen*  
  * Proposed a scalable synthetic data generation pipeline and an end-to-end framework for controllable multi-layer image decomposition, eliminating the reliance on scarce proprietary layered datasets.
  * Automated layout and spatial-aware caption generation by fine-tuning a Qwen3-VL-8B Vision-Language Model. Scaled the training dataset to 100K samples by composing diverse visual elements (LAION, AlphaVAE) using a novel non-overlapping placement algorithm.
  * Adapted the FLUX.1 model for joint multi-layer generation via flow matching and LoRA fine-tuning. Achieved a 0.97 dB improvement in Layer PSNR and a 24.9% relative reduction in Composite FID, demonstrating high-fidelity and editable semantic decomposition.

Leadership & Service
======
* **Academic Reviewer:** ICLR, ARR (ACL Rolling Review)
* **UG TA:** Served as a UG TA for a computer science course *"Exploring and Visualizing Data"* in Spring 2024.
* **Lab Server Administrator:** Entrusted to manage and maintain the lab's core computing infrastructure (8x H20 GPU server, NAS). Independently resolved critical system failures, including rebuilding the OS on a crashed NAS and restoring a disconnected GPU server, ensuring research continuity for the group.

Technologies & Skills
======
* **Languages:** Python, C++, SQL, Java, Bash, R, Matlab
* **Frameworks & Tools:** PyTorch, HuggingFace (Transformers, TRL, PEFT), vLLM, DeepSpeed, Linux/Shell, Git
* **Specializations:** Agent Systems (ReAct, Multi-Agent), Post-Training (SFT, RL/DPO/DAPO), Sandbox Environments
