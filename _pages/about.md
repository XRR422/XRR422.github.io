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

## Current work

At EPCC, I developed a multi-stage Airflow pipeline for retrieval, generation, validation, and monitoring. The system uses SQL and Qdrant in a RAG design, with parallel retrieval delivering a 98% speed-up over the original workflow. Evaluation showed 27% fewer hallucinations and 31% fewer over-confident outputs.

I also built an incremental AWS ETL pipeline for approximately 70 GB of OpenAlex author data, including parsing, normalisation into SQLite, fuzzy search, and author disambiguation.

## Selected projects

{% assign selected_projects = site.portfolio | sort: "date" | reverse %}
{% for post in selected_projects limit:3 %}
  {% include archive-single.html %}
{% endfor %}

## Selected publications

{% assign selected_publications = site.publications | sort: "date" | reverse %}
{% for post in selected_publications limit:3 %}
  {% include archive-single.html %}
{% endfor %}

## Background

Before joining EPCC, I completed research and engineering work at the University of Edinburgh and worked part-time as a Data Scientist at eMoodie. My academic background includes a PhD in Computer Science, an MPhil in Computer Science, an MSc in Computational Mathematics, and a BSc in Applied Mathematics.

My main tools include Python, SQL, Airflow, AWS, Qdrant, PyTorch, TensorFlow, Hugging Face Transformers, DeepSpeed, Slurm, Kubernetes, OpenMPI, and OpenMP.
