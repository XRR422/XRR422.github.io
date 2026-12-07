---
title: "M2K2M: Author Disambiguation Across GtR and OpenAlex"
excerpt: >-
  <strong>My contribution:</strong> I developed author disambiguation and cross-source identity grouping for M2K2M, linking UKRI Gateway to Research (GtR) personnel with OpenAlex authors. The work identifies potential new links and groups duplicate or fragmented identities within both sources, supporting more coherent researcher-level datasets.
collection: portfolio
permalink: /project/m2k2m-author-disambiguation/
date: 2026-12-04
venue: "EPCC"
---

I developed author disambiguation workflows for **M2K2M**, connecting personnel records in **UKRI Gateway to Research (GtR)** with **OpenAlex** author records. The task includes both identifying cross-source matches and recognising when several IDs within one source may represent the same person.

## Cross-source matching and identity grouping

My work includes candidate matching, pairwise feature construction, and clustering records into cross-source identity groups. I investigated a DSIT-style feature-based matching approach and compared the resulting identity links with existing DSIT GtR–OpenAlex associations.

The initial clustering identified potential links for previously unlinked GtR personnel and grouped suspected duplicate GtR identities and fragmented OpenAlex author profiles. These are algorithmic identity inferences requiring validation; grouping records for analysis does not change the original source records.

This work supports researcher-level analysis by bringing funding records and publication identities together, including cases where a researcher's activity is spread across multiple identifiers.
