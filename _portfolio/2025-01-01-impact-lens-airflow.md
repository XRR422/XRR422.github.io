---
title: "Tracking Stars and Unicorns: AI for UKRI Research Impact"
excerpt: "My contribution focused on the project's data and AI infrastructure. I built an Airflow-orchestrated RAG and long-form generation pipeline using SQL and Qdrant; parallel retrieval accelerated the workflow by 98%, while evaluation showed 27% fewer hallucinations and 31% fewer over-confident outputs. I also developed an incremental AWS ETL pipeline for approximately 70 GB of OpenAlex author data, including SQLite normalisation, fuzzy search, and author disambiguation."
collection: portfolio
permalink: /project/impact-lens-airflow/
date: 2025-09-01
venue: "EPCC"
link: "https://github.com/XRR422/Impact-lens-airflow"
---

Within the Tracking Stars and Unicorns UKRI project at EPCC, my contribution centred on data and AI infrastructure. I developed a multi-stage workflow for reliable long-form LLM generation. Airflow manages retrieval, intermediate generation, validation, monitoring, and final generation as explicit stages, while SQL and Qdrant ground multiple steps in the workflow.

Asynchronous and parallel retrieval produced a **98% speed-up** over the original pipeline. Evaluation showed **27% fewer hallucinations** and **31% fewer over-confident outputs**. Stage-level monitoring makes long-running tasks observable and supports rollback and retry.

In parallel, I built an AWS ETL workflow for roughly 70 GB of OpenAlex Author data. It incrementally processes yearly updates, normalises author records into SQLite, and supports fuzzy author search and disambiguation.
