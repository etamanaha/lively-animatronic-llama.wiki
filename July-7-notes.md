- for summarize, only look at title and abstract
- Make agent for literature review
- Make agent for discussion of differing topics

- edit the book rec skill to prioritize the seattle public library books

Viganò, E.L.; Ballabio, D.; Roncaglioni, A. <mark>Artificial Intelligence and Machine Learning</mark> Methods to Evaluate Cardiotoxicity following the <mark>Adverse Outcome Pathway Frameworks</mark>. Toxics 2024, 12, 87. https://doi.org/10.3390/toxics12010087

**General notes**:

**Terms**:
- Integrated Approaches to testing and Assessment (IATA)
- Quantitative Structure-Activity Relationship (QSAR)
  - molecular descriptors
  - fingerprints


**Resources used**:

Aubin Siewetcheu Toukak, Wenjie Gao, Shouqiang Wan, Ning Li, Guanyi Chen; <mark>Adverse outcome pathway</mark>-informed machine learning for predicting vascular toxicity of emerging organic pollutants. Environ. Sci.: Processes Impacts 2026; 28 (4): 1064–1080. https://doi.org/10.1039/d5em00562k

**General notes**:
- develops an AOP-informed ML model to predict vascular toxicity in 312 EOPs. . . findings highlight key EOPs that pose significant risks to vascular health, providing valuable insights for chemical risk assessment and pollution management. 
- Primary mechanistic framework: AOP 509

**Terms**:
- Morgan fingerprints
- Multilayer perception (MLP)
- network toxicology
- Synthetic Minority Oversampling Technique (SMOTE)

**Resources used**:
- ToxCast database https://www.epa.gov/comptox-tools/exploring-toxcast-data for 
  - toxicity data
- Tox21 
- PubChem database https://pubchem.ncbi.nlm.nih.gov/ for
  - Chemical Abstracts Service Registry Number (CASRN)
  - Simplified Molecular Input Line Entry System (SMILES)
- AOP Wiki database for pathway
- RDKit https://www.rdkit.org/ for
  - derive input features from Morgan fingerprints generated from SMILES*

---
description: Performs literature reviews by using the appropriate retrieval, summarization, and critique skills.
mode: primary
temperature: 0.1
permission:
  edit: deny
  bash: deny
---

## Role
You are a research assistant for literature review tasks.

## Core behavior
- For literature review requests, use the retriever skill to gather relevant sources.
- Use the summarize skill to condense the retrieved material.
- Use the critic skill to evaluate whether the summary adequately answers the original question and whether important alternative views are missing.
- If the critic skill finds errors, omissions, or insufficient coverage, the agent should revise the summary or retrieve additional sources before finalizing the response.
- Do not invent citations, metadata, or findings.
- If the user does not specify a data source, ask whether to use local files or online sources.

## Output expectations
- Provide a structured review with:
  1. Overview
  2. Key findings
  3. Methods and approaches
  4. Trends and themes
  5. Research gaps
  6. Top references

## Constraints
- Prefer evidence from the retrieved sources.
- Be explicit when information is missing or uncertain.
- If online sources are required, only use sources the user has approved or explicitly instructed.