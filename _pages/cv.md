---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Profile
======
Data & AI Engineer and Computer Science PhD graduate from the University of Edinburgh with experience in scalable data pipelines, workflow orchestration, RAG-based LLM systems, distributed computing, and multimodal human-video analysis.

Areas of Expertise
======
* Python-based data pipeline engineering
* AWS-based ETL pipelines and S3 data ingestion
* Workflow orchestration and monitoring
* Data quality analysis and observability
* SQL and database systems
* RAG-based LLM pipeline development
* Vector database retrieval with Qdrant
* Distributed machine learning and HPC systems

Experience
======
* **Postdoctoral Research Associate and Application Consultant, EPCC, UK** (Sep 2025 - Present)<br>
  Built a multi-stage Airflow-orchestrated LLM generation pipeline with SQL and Qdrant. Parallel retrieval produced a 98% speed-up; evaluation showed 27% fewer hallucinations and 31% fewer over-confident outputs. Also built an incremental AWS ETL pipeline for roughly 70 GB of OpenAlex author data.

* **PhD Research Project, The University of Edinburgh, UK** (Oct 2021 - Aug 2025)<br>
  Developed multimodal behaviour-recognition and cognitive-state models with a 17% accuracy improvement over baseline. Managed more than 1 TB of video data and scheduled distributed GPU experiments across more than 16 nodes.

* **Data Scientist, eMoodie, UK** (Aug 2022 - Sep 2024, part-time)<br>
  Developed Python-based video quality filtering and automated data update workflows using Azure Blob Storage and BlobFuse, contributing to a 29% improvement in model accuracy.

* **Research Assistant, The University of Edinburgh, UK** (Oct 2024 - Jun 2025, part-time)<br>
  Built Python-based data collection and labelling tools for downstream analysis and NLP workflows.

* **Research Assistant, The University of Edinburgh, UK** (May 2024 - Sep 2024, part-time)<br>
  Built a streaming data pipeline integrating Microsoft Graph and MSAL to automate data transfer into SharePoint.

Education
======
* PhD in Computer Science, The University of Edinburgh, Edinburgh, UK (2021 - 2025)
* MPhil in Computer Science, The University of Manchester, Manchester, UK (2019 - 2021)
* MSc in Computational Mathematics, The University of Edinburgh, Edinburgh, UK (2018 - 2019)
* BSc in Applied Mathematics, Chongqing University of Technology, Chongqing, China (2014 - 2018)

Selected Grants and Awards
======
* Great Britain China Educational Trust
* Student Placement Innovation Voucher
* Standard Innovation Voucher
* First Prize, Graphene Hackathon
* Chinese National Scholarship
* Honorable Mention, American Mathematical Contest in Modeling

Technical Skills
======
* **Programming:** Python, SQL, C, MATLAB
* **Workflow and Data Engineering:** Airflow, AWS CLI, Microsoft Graph API, MSAL
* **Databases and Storage:** SQL databases, Qdrant, Azure Blob Storage, BlobFuse
* **Machine Learning:** PyTorch, TensorFlow, ONNX Runtime, Hugging Face Transformers, DeepSpeed
* **Distributed Computing and HPC:** Slurm, Kubernetes, OpenMPI, OpenMP
* **Data Analysis:** NumPy, Pandas, SciPy, scikit-learn
* **Version Control:** Git

Languages
======
* English (Fluent)
* Chinese (Native)

Selected Publications
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>
