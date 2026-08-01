---
permalink: /
title: "About"
layout: single
author_profile: true
excerpt: "Xingran Ruan is a Data and AI Engineer working on scalable data pipelines, RAG systems, distributed computing, and multimodal machine learning."
redirect_from:
  - /about/
  - /about.html
---

I am a Postdoctoral Research Associate and Application Consultant at EPCC, University of Edinburgh. I completed my PhD in Computer Science at the University of Edinburgh in 2025. My work sits at the intersection of data engineering, machine learning systems, and applied artificial intelligence.

My current research and engineering focus is reliable, observable AI infrastructure: workflow-orchestrated RAG and LLM systems, large-scale ETL pipelines, distributed experimentation, and multimodal modelling over real-world behavioural data.

## Research interests

- Data pipelines, workflow orchestration, and observability
- Retrieval-augmented generation and reliable LLM systems
- Distributed machine learning and high-performance computing
- Multimodal AI and behavioural data modelling

## Technical stack

- **Programming and data:** Python, SQL, NumPy, Pandas, SciPy, scikit-learn
- **Data engineering:** Airflow, AWS, S3, SQLite, Qdrant, Azure Blob Storage, Microsoft Graph API
- **Machine learning:** PyTorch, TensorFlow, ONNX Runtime, Hugging Face Transformers, DeepSpeed
- **Distributed computing:** Slurm, Kubernetes, OpenMPI, OpenMP, multi-node GPU training

## Current work

At EPCC, I developed a multi-stage Airflow pipeline for retrieval, generation, validation, and monitoring. The system uses SQL and Qdrant in a RAG design, with parallel retrieval delivering a 98% speed-up over the original workflow. Evaluation showed 27% fewer hallucinations and 31% fewer over-confident outputs.

I also built an incremental AWS ETL pipeline for approximately 70 GB of OpenAlex author data, including parsing, normalisation into SQLite, fuzzy search, and author disambiguation.

<h2 id="projects">Projects</h2>

{% assign all_projects = site.portfolio | sort: "date" | reverse %}
{% for post in all_projects %}
  {% include archive-single.html %}
{% endfor %}

<h2 id="publications">Papers and theses</h2>

{% assign all_publications = site.publications | sort: "date" | reverse %}
{% for post in all_publications %}
  {% include archive-single.html %}
{% endfor %}
