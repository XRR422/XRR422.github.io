---
permalink: /
title: "Xingran Ruan"
layout: splash
author_profile: false
excerpt: "Git projects, research papers, and thesis work in machine learning systems, multimodal AI, and data pipelines."
header:
  overlay_color: "#102331"
  overlay_filter: 0.45
  actions:
    - label: "View Projects"
      url: "/projects/"
    - label: "View Papers"
      url: "/publications/"
redirect_from: 
  - /about/
  - /about.html
intro:
  - excerpt: "I build practical machine learning systems around real-world data, from multimodal modelling to RAG pipelines, workflow orchestration, and distributed experimentation."
projects_row:
  - title: "Impact Lens Airflow"
    excerpt: "A multi-stage RAG and long-form generation pipeline using Airflow, SQL, and Qdrant with validation and monitoring."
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
  - title: "PhD Thesis"
    excerpt: "Doctoral work on multimodal behaviour recognition and cognitive state modelling from real-world educational video data."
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

## What This Site Is For

This site is now focused on two things only:

* Git projects and engineering work
* Papers, theses, and PDF-based research outputs
