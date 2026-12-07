---
title: "Tracking Stars and Unicorns: UKRI Research Intelligence Platform"
excerpt: >-
  <strong>My contribution:</strong> I engineered research intelligence infrastructure connecting UKRI Gateway to Research with OpenAlex, including an incremental AWS ETL pipeline processing approximately 70 GB of author data. My modelling work includes joint training of graph attention networks (GATs) and Markov chain models for researcher trajectories, alongside GPU workflows for entity extraction and topic classification.
collection: portfolio
permalink: /project/tracking-stars-and-unicorns/
date: 2025-09-01
venue: "EPCC"
---

I engineered data and analytics infrastructure connecting UKRI Gateway to Research records with OpenAlex. I developed GPU inference and model-evaluation workflows for entity extraction and research-topic classification, alongside an incremental AWS ETL pipeline processing approximately **70 GB of OpenAlex author data**.

## Research data engineering

The pipeline included Python and SQL ingestion, relational data modelling, fuzzy candidate search, and researcher disambiguation. I also created researcher-level portfolio datasets and statistical analyses across funding councils and career stages, transforming large-scale raw data into reproducible features for analysis and modelling.

## Joint GAT and Markov chain training

I am developing joint training of **graph attention networks (GATs)** and **Markov chain models** to model researcher trajectories. This connects learned researcher representations with probabilistic modelling of transitions between states.

The Markov component uses researcher embeddings to weight a set of learned transition matrices, forming a researcher-specific transition matrix for next-state prediction. My implementation work covers batched transition prediction and trajectory generation from an initial state.

Related entity-resolution work is described in [M2K2M author disambiguation]({{ '/project/m2k2m-author-disambiguation/' | relative_url }}) and [GtR–PATSTAT patent matching]({{ '/project/gtr-patstat-matching/' | relative_url }}).
