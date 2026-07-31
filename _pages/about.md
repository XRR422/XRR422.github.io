---
permalink: /
title: "Data & AI Engineer"
layout: splash
author_profile: false
excerpt: "Data and AI engineering across scalable pipelines, RAG systems, distributed computing, and multimodal machine learning."
header:
  overlay_color: "#102331"
  overlay_filter: 0.45
  cta_label: "Explore My Work"
  cta_url: "/projects/"
redirect_from: 
  - /about/
  - /about.html
intro:
  - excerpt: "I am a Computer Science PhD graduate and Data & AI Engineer based in Edinburgh. I build reliable systems around real-world data—from Airflow-orchestrated RAG pipelines and AWS ETL workflows to distributed GPU experiments and multimodal behaviour modelling."
projects_row:
  - title: "Impact Lens Airflow"
    excerpt: "A multi-stage RAG and long-form generation pipeline using Airflow, SQL, and Qdrant. Parallel retrieval delivered a 98% speed-up while evaluation showed 27% fewer hallucinations and 31% fewer over-confident outputs."
    url: "https://github.com/XRR422/Impact-lens-airflow"
    btn_label: "Open on GitHub"
    btn_class: "btn--primary"
  - title: "PTAS Data Labelling Tools"
    excerpt: "Python-based research tooling for data collection, webpage extraction, and structured labelling workflows."
    url: "https://git.ecdf.ed.ac.uk/s1823655/ptas"
    btn_label: "Open Project"
    btn_class: "btn--primary"
  - title: "OOQ24 Data Pipeline"
    excerpt: "A streaming automation pipeline integrating Microsoft Graph and MSAL to move structured data into SharePoint."
    url: "https://git.ecdf.ed.ac.uk/s1823655/ooq24-datamanegement"
    btn_label: "Open Project"
    btn_class: "btn--primary"
papers_row:
  - title: "UKRI Research Intelligence"
    excerpt: "Research entity extraction and topic detection from UKRI grant proposals, published on arXiv in 2026."
    url: "https://arxiv.org/abs/2606.30304"
    btn_label: "Read on arXiv"
    btn_class: "btn--primary"
  - title: "PhD Thesis"
    excerpt: "Multimodal behaviour recognition and cognitive-state modelling over more than 1 TB of real-world video data, improving accuracy by 17% over baseline."
    url: "/thesis/"
    btn_label: "Open Thesis Page"
    btn_class: "btn--primary"
  - title: "MPhil Thesis"
    excerpt: "Research on OpenMP-based loop scheduling and load balancing for parallel workloads."
    url: "https://www.research.ed.ac.uk/files/534971113/RuanPhDLoadBalancingforParallelLoopScheduling.pdf"
    btn_label: "Open PDF"
    btn_class: "btn--primary"
---

{% include feature_row id="intro" type="center" %}

## Selected Git Projects

{% include feature_row id="projects_row" %}

## Paper Work

{% include feature_row id="papers_row" %}

## Technical Focus

* **Data engineering:** Python, SQL, Airflow, AWS/S3, Azure Blob Storage, Qdrant
* **Machine learning:** PyTorch, TensorFlow, ONNX Runtime, Hugging Face, DeepSpeed
* **Distributed systems:** Slurm, Kubernetes, OpenMPI, OpenMP, multi-node GPU training
* **Applied AI:** RAG and LLM pipelines, multimodal learning, behavioural data modelling
