---
title: "Agentic-ImpactLens: Evidence-Verified Multi-Agent RAG for Research Intelligence"
excerpt: >-
  <strong>My contribution:</strong> I helped design and implement a monitored multi-agent RAG workflow that replaced the original single-pass LLM assessment. A meta-monitoring layer checks impact claims against positive and negative precedents retrieved from Qdrant, combining an independent LLM reviewer, semantic-similarity checks, and human review. This evidence-verification architecture improved faithfulness from 0.85 to 0.95 and reduced hallucinated over-claiming from 0.30 to 0.17.
collection: portfolio
permalink: /project/impact-lens-airflow/
date: 2025-09-02
venue: "EPCC"
link: "https://github.com/XRR422/Verified-RAG-based-LLM-Long-form-Generation"
---

I helped design and implement a monitored multi-agent RAG workflow that replaced the original single-pass LLM assessment. The system first generates broad, recall-oriented evidence judgements, then checks each proposed impact claim through a meta-monitoring layer.

This layer retrieves semantically similar positive and negative precedent cases from a Qdrant vector database and combines an independent LLM reviewer, semantic-similarity checks, and human review for disputed cases. The retrieved precedents are fed back to the judgement agent, which can retain, revise, downgrade, or remove claims before generation. Dedicated agents subsequently review each impact area, ensuring that only sufficiently supported evidence reaches the final synthesis.

This architecture reduced the tendency to infer demonstrated impact from research aims or weak evidence, improving **faithfulness from 0.85 to 0.95** and reducing **hallucinated over-claiming from 0.30 to 0.17**.
