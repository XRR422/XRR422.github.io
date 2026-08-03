---
permalink: /
title: "Who I Am"
layout: single
author_profile: true
excerpt: "Xingran Ruan is a Data and AI Engineer working on scalable data pipelines, RAG systems, distributed computing, and multimodal machine learning."
redirect_from:
  - /about/
  - /about.html
---

I am a Postdoctoral Research Associate and Application Consultant at EPCC, University of Edinburgh. I completed my PhD in Computer Science at the University of Edinburgh in 2025. My work sits at the intersection of data engineering, machine learning systems, and applied artificial intelligence.

My current research and engineering focus is reliable, observable AI infrastructure: workflow-orchestrated RAG and LLM systems, large-scale ETL pipelines, distributed experimentation, and multimodal modelling over real-world behavioural data.

## Research Areas and Interests

- Data pipelines, workflow orchestration, and observability
- Retrieval-augmented generation and reliable LLM systems
- Distributed machine learning and high-performance computing
- Multimodal AI and behavioural data modelling

## Technical stack

- **Programming and data:** Python, SQL, NumPy, Pandas, SciPy, scikit-learn
- **Data engineering:** Airflow, AWS, S3, SQLite, Qdrant, Azure Blob Storage, Microsoft Graph API
- **Machine learning:** PyTorch, TensorFlow, ONNX Runtime, Hugging Face Transformers, DeepSpeed
- **Distributed computing:** Slurm, Kubernetes, OpenMPI, OpenMP, multi-node GPU training

<h2 id="projects">Selected Project Contributions and Impact</h2>

The summaries below describe my technical contributions within each broader research or engineering project.

{% assign all_projects = site.portfolio | sort: "date" | reverse %}
{% for post in all_projects %}
<article class="xr-project-entry">
  <h3>{% if post.link %}<a href="{{ post.link }}">{{ post.title }}</a>{% else %}{{ post.title }}{% endif %}</h3>
  <p class="xr-project-meta">{{ post.venue }} · {{ post.date | date: "%Y" }}</p>
  {{ post.excerpt | markdownify }}
</article>
{% endfor %}

<h2 id="publications">Papers and theses</h2>

{% assign all_publications = site.publications | sort: "date" | reverse %}
<ol class="xr-reference-list">
{% for post in all_publications %}
  <li>
    {{ post.citation }}{% if post.paperurl %} <a href="{{ post.paperurl }}">[Paper]</a>{% endif %}
  </li>
{% endfor %}
</ol>
