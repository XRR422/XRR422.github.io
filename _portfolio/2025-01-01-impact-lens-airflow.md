---
title: "Impact Lens Airflow"
excerpt: "Airflow-orchestrated RAG pipeline that accelerated retrieval by 98% and reduced hallucination by 27%."
collection: portfolio
permalink: /project/impact-lens-airflow/
date: 2025-01-01
venue: "GitHub"
link: "https://github.com/XRR422/Impact-lens-airflow"
---

At EPCC, I developed a multi-stage workflow for reliable long-form LLM generation. Airflow manages retrieval, intermediate generation, validation, monitoring, and final generation as explicit stages, while SQL and Qdrant ground multiple steps in the workflow.

Asynchronous and parallel retrieval produced a **98% speed-up** over the original pipeline. Evaluation showed **27% fewer hallucinations** and **31% fewer over-confident outputs**. Stage-level monitoring makes long-running tasks observable and supports rollback and retry.

In parallel, I built an AWS ETL workflow for roughly 70 GB of OpenAlex Author data. It incrementally processes yearly updates, normalises author records into SQLite, and supports fuzzy author search and disambiguation.
