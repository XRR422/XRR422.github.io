---
title: "ImpactLens: Using AI and Data to Communicate Research Impact"
excerpt: "My contribution focused on the project's data and AI infrastructure. I built an Airflow-orchestrated RAG and long-form generation pipeline using SQL and Qdrant. Parallel retrieval accelerated the workflow by 98%, while evaluation showed 27% fewer hallucinations and 31% fewer over-confident outputs."
collection: portfolio
permalink: /project/impact-lens-airflow/
date: 2025-09-02
venue: "EPCC"
link: "https://github.com/XRR422/Impact-lens-airflow"
---

ImpactLens uses AI and data to communicate research impact effectively. My contribution centred on the project's data and AI infrastructure. I developed a multi-stage workflow for reliable long-form LLM generation. Airflow manages retrieval, intermediate generation, validation, monitoring, and final generation as explicit stages, while SQL and Qdrant ground multiple steps in the workflow.

Asynchronous and parallel retrieval produced a **98% speed-up** over the original pipeline. Evaluation showed **27% fewer hallucinations** and **31% fewer over-confident outputs**. Stage-level monitoring makes long-running tasks observable and supports rollback and retry.
