---
title: "Linking UKRI Research to Patents: GtR–PATSTAT Fuzzy Matching"
excerpt: >-
  <strong>My contribution:</strong> I am developing fuzzy record linkage between UKRI Gateway to Research (GtR) and patents in the PATSTAT database. The work combines names, affiliations, International Patent Classification (IPC) codes, and record dates as matching evidence, with manual sample checks of project personnel and patent records.
collection: portfolio
permalink: /project/gtr-patstat-matching/
date: 2026-12-04
venue: "EPCC"
---

I am developing a matching workflow to connect **UKRI Gateway to Research (GtR)** records with patent records in the **PATSTAT database**, supporting analysis of possible links between funded research and patent activity.

## Matching evidence across research and patent records

My work covers SQL exploration of the source records and construction of pairwise matching features from names, affiliations, **International Patent Classification (IPC)** code lists, and record dates. These provide complementary evidence when identifiers and names differ across databases.

I explored IPC similarity using both code overlap and the classification hierarchy, so that related technology classes can contribute evidence even when their codes are not identical. I also investigated a DSIT-style feature-based matching approach for these cross-source record pairs.

## Sample review

I manually inspected samples of GtR project personnel and patent person records using project and patent application IDs. These checks help assess candidate links and distinguish plausible matches from ambiguous name similarities. The work is ongoing; a candidate link alone does not establish that a grant produced a patent.
