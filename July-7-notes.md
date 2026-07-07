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

**Inputs to lit_test.md**:
use the PubMed database to review recent discoveries in mRNA vaccines - took long

Use the PubMed database to find 8–10 recent papers from 2023–2025 on mRNA vaccine safety in adults, and summarize the main findings in 5 bullets. - worked

Added in retriever skill: If online sources are used, ensure a time range and number of papers is specified.

- skill for initial notes
- make opinions
- debate 
- then summarize

use the pubmed database to find recent papers on mRNA vaccine - worked. didn't ask for date range or number of papers. 
- didn't use retriever skill
- didn't use critique skill
