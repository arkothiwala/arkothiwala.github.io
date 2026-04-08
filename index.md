---
layout: default
title: Ashutosh Kothiwala
---

<div class="resume-header">
<h1>Ashutosh Kothiwala</h1>
<div class="contact">
📞 +91 9428323077 &nbsp;|&nbsp;
<a href="mailto:ashutosh.kothiwala@gmail.com">ashutosh.kothiwala@gmail.com</a> &nbsp;|&nbsp;
<a href="https://www.linkedin.com/in/ashutosh-kothiwala/">LinkedIn</a> &nbsp;|&nbsp;
📍 Bangalore, India
</div>
</div>

## Summary

Staff Data Scientist and patented inventor with 8+ years architecting scalable ML, DL, and GenAI systems. A former founding engineer with strong business acumen, adept at leading teams, managing stakeholders, and developing rapid POCs and production-grade systems — LLMs, realtime services and batch pipelines.

## Experience

---

**[Fi.money](https://fi.money)** &nbsp; <span style="float:right;color:#666;font-size:0.9em">Bangalore, India</span>  
*Staff Data Scientist* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Apr. 2025 – Present</span>  
*Lead Data Scientist* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Apr. 2023 – Mar. 2025</span>

**Common Tech Stack**
- **Batch Pipelines:** Apache Spark, Airflow, Jenkins, AWS Sagemaker, GCP Vertex AI, GCP BigQuery
- **Realtime Services:** FastAPI, Prometheus, OpenSearch, Grafana, Zenduty
- **Development Stack:** Pytorch, Scikit-Learn, Git, Huggingface Transformers, VLLM

**Financial Fraud Detection** — Engineered a comprehensive fraud ecosystem deploying transaction models via batch processing and multi-modal onboarding models (device, user profile, bureau, liveness, facematch) as real-time APIs.
- Developed **LSTM and LightGBM models** utilizing three levels of **transaction data granularity**: individual transaction sequences, daily statistical aggregations, and holistic user-level features.
- Despite **0.2% baseline fraud rate** against transacting users, achieved **60–70% precision** for individual models and a combined **MoM recall of 50–60%** by flagging ~1,000 daily alerts per model.
- Developed config-driven **one-click training** job in Airflow automating candidate vs. production **benchmarking**.
- Adapted models to evolving fraud patterns, RBI compliance, and ever-changing SOP.
- Improved label quality by negotiating with the partner bank, leading to a **12% increase in precision**.
- Developed an **LLM review layer** to filter transaction risk alerts, increasing all model precision by **absolute 20%**.
  - Benchmarked open-source LLMs and quantization variants to optimize cost, throughput and intelligence.
  - E2E Deployed [Qwen3-80B (NVFP4)](https://huggingface.co/nvidia/Qwen3-Next-80B-A3B-Thinking-NVFP4) on **on-prem** [NVIDIA GB10](https://www.nvidia.com/en-in/products/workstations/dgx-spark/), achieving 90% parity with Gemini-3.0-Pro.
- [Winning team](https://rbidocs.rbi.org.in/rdocs/PressRelease/PDFs/PR1867529C5A58DCFD479AAF4F0F0C6E6D3CCC.PDF) of the **RBI Global Hackathon 2024** — "Identifying Mule Bank Accounts".

**Real-time Income Estimator**
- Developed LightGBM models and FastAPI service with **low fidelity** data available at **user onboarding**.
- Validated model on both technical and business metrics, stress-tested service & K8s infra before deployment.
- **78% reduction in acquisition costs** by automating the rejection of low-income group users at onboarding.

**Org-Wide AWS to GCP Migration** — Led the migration, **parity testing** & performance optimization of 120+ Spark feature generation pipelines for DS models, cutting **pipeline runtime by 40%** and **infrastructure costs by 60%**.

**CX Support Bot**
- Developed CX support bot using RAG, function calling (to fetch real-time user data), prefix-caching and session manager. **Implemented from scratch** to prioritize debuggability and monitoring **over black-box frameworks**.
- Guardrail hits, hallucination level, query quality were monitored on a **real-time Grafana dashboard from Day 0**.
- CX tickets to human agents were **reduced by 70%** while achieving **4.1/5 CSAT** on resolved issues.
- Improved performance with a **feedback loop** to identify gaps in the knowledge base, user context and prompt.
- **Reverse engineered NotebookLM's prompt**, used query contextualization, step-back prompting, advanced RAG, post-retrieval filtering, multi-response generation, **hallucination detection** to improve response quality.

---

**[Personabo](https://personabo.com)** &nbsp; <span style="float:right;color:#666;font-size:0.9em">Remote</span>  
*Founding Engineer* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Jan. 2022 – Feb. 2023</span>

- **New Product & Pivot Strategy:** Defined problem hypotheses & conducted 50+ customer interviews ([The Mom Test](https://www.momtestbook.com)). Developed quick POCs (Chrome extension, Streamlit, Wix.com), utilized MixPanel for user funnel & product analytics.
- **Developed** an AI Notetaker for Zoom calls to generate call summary, action items & templated output for sales calls.
- The bot joins and records the meeting; used assembly.ai for call transcription, in-house speaker diarization and GPT-3 for the intelligence layer. Improved performance by refining prompt, generation parameters and fine-tuning.

---

**[Tredence](https://www.tredence.com)** &nbsp; <span style="float:right;color:#666;font-size:0.9em">Bangalore, India</span>  
*Senior Data Scientist* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Jan. 2021 – Jan. 2022</span>  
*Data Scientist* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Sept. 2019 – Dec. 2020</span>

- **Voice of Customer — Actionable Insights** [[Patent](https://patents.google.com/patent/US20230289377A1/en)]: Qualitative feedback analysis using unsupervised learning. Extracted actionable insights from individual feedback using T5 Transformer. Used clustering to quantify insights and derive abstract themes. **Improved coverage by 18%** using top-k generations. Top B2C brands could analyze 30k+ reviews in days instead of weeks.
- **Data Drift Detector:** Built a high-recall data drift detector for [MLWorks](https://www.tredence.com/products/mlworks-industrial-mlops-solution) — Tredence's MLOps product.
  - Developed overall & feature drift detection using anomaly detection & proxy label classifier approaches.
  - Improved inference speed by **3x** and deployed for a CPG client to monitor thousands of forecasting models.
- **AI Accelerators:**
  - **OCR++:** Information extractor for FMCG product images using [Convolutional Character Net](https://arxiv.org/abs/1910.07954) and DBSCAN.
  - **Cloud & Edge Deployment:** Deployed image classification model on AWS Sagemaker and PyTorch Mobile.
  - Compliance incident counter using RCNN for detection and deepSORT for tracking and de-duplication.

---

**[ABB Robotics](https://www.abb.com/global/en/areas/robotics)** &nbsp; <span style="float:right;color:#666;font-size:0.9em">Bangalore, India</span>  
*R&D Engineer* &nbsp; <span style="float:right;font-size:0.9em;color:#444">July 2017 – Sept. 2019</span>

- **Reinforcement Learning Pilot:** Led a pilot project for pick-and-place robot job scheduling. Developed an OpenAI Gym environment and reward mechanisms using RL learners (DQN, A3C) against greedy approaches.
- **Web Application Development:** Developed TypeScript modules for an Angular 4 application providing an interface for customers to interact with and program ABB Robots.
- Implemented an event-driven architecture to handle asynchronous data processing seamlessly.

## Education

---

**IIT Bombay** &nbsp; <span style="float:right;color:#666;font-size:0.9em">2015 – 2017</span>  
*M.Tech in Aerospace Engineering, CGPA: 9.5/10* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Mumbai, India</span>

**NIT Surat** &nbsp; <span style="float:right;color:#666;font-size:0.9em">2011 – 2015</span>  
*B.Tech in Mechanical Engineering, CGPA: 8.2/10* &nbsp; <span style="float:right;font-size:0.9em;color:#444">Surat, India</span>

## Achievements

- **Patent** — [Multi-channel feedback analytics for presentation generation](https://patents.google.com/patent/US20230289377A1/en)
- Secured [**World Rank 1**](https://drive.google.com/file/d/1KnJKF7sSGrwYEhRjDh2ARBe3R7mhlZKe/view) at the [MIT Deep Traffic 2.0 competition](https://github.com/lexfridman/deeptraffic)
- **3× recipient** of Fi Star Award at Fi.money for driving business impact and strong ownership in risk and CX teams
- Scored in the **99.99th percentile** in GujCET-2011
