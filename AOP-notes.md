<mark>add the colab</mark>

# AOP overiew
Gerald T. Ankley, Richard S. Bennett, Russell J. Erickson, Dale J. Hoff, Michael W. Hornung, Rodney D. Johnson, David R. Mount, John W. Nichols, Christine L. Russom, Patricia K. Schmieder, Jose A. Serrrano, Joseph E. Tietge, Daniel L. Villeneuve, <mark>Adverse outcome pathways: A conceptual framework to support ecotoxicology research and risk assessment, Environmental Toxicology and Chemistry</mark>, Volume 29, Issue 3, 1 March 2010, Pages 730–741, https://doi.org/10.1002/etc.34

Article provides case examples

<mark>Natural language processing</mark> in toxicology: Delineating adverse outcome pathways and guiding the application of new approach methodologies
https://www.sciencedirect.com/science/article/pii/S266653442200023X?via%3Dihub

- AOPs are conceptual frameworks that tie an initial perturbation (MIE) to a *phenotypic toxicological manifestation* (adverse outcome), through a series of steps (key events).
- An outcome is considered an AO if it is relevant for hazard and risk assessment
- KERs can be causal, mechanistic, inferential, or correlation-based

**AOP criteria**
1. Biological plausibility of KERs: what is the level of understanding and acceptance of the biology behind a given KER?
2. Empirical support for KERs: dose-response, temporality, and incidence
3. Essentiality of KEs: blocking an upstream KE results in the downstream KE not occuring. This can also be proved reversibly, in other words removing the block on the upstream KE leads to the downstream KE happening again.

## Terminology

**Adverse outcome (AO)**: The terminal event in a chain of biological changes caused by a stressor.   
**Adverse outcome pathway (AOP)**: Framework to organize existing knowledge pertaining to the mechanisms by which adverse effects are triggered in human organisms.  
**Key event (KE)**: the change in biological or physiological state that is both measurable and essential to the progression of a defined biological perturbation leading to a specific adverse outcome.  
**Key event relationship (KER)**: describes the relationship between the upstream KE and downstream KE.  
**Molecular initiating event (MIE)**: the initial point of chemical/stressor interaction at the molecular level within the organism that results in a perturbation that starts the AOP.  
**New approach methodologies (NAMs)**: Any non-animal-based method, whether in vitro or in silico.  
**Weight of evidence (WoE)**: systematic method used to evaluate the credibility and strength of a biological pathway.  


# Agentic AI for science

## Co-Scientist agents

Gottweis, J., Weng, WH., Daryin, A. et al. Accelerating scientific discovery with Co-Scientist. Nature (2026). https://doi.org/10.1038/s41586-026-10644-y

Methods: https://www.nature.com/articles/s41586-026-10644-y#Sec22
Supplementary Note: https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-10644-y/MediaObjects/41586_2026_10644_MOESM1_ESM.pdf

<mark>**Supervisor agent**</mark>: parses the user's natural language research goal and dynamically allocates resources to specialized worker agents within an asynchronous <mark>task queue</mark>
- Periodically computes and writes to the context memory a comprehensive suite of statistics
  - number of hypotheses generated
  - progress of the tournament

### Agents to mirror scietific method

**Generation**: Generate hypotheses that address research goal
- <mark>Literarture exploration through web search</mark> *example prompt 9.1
- Simulated scientific debates  
```
Initial contribution: Propose three distinct hypotheses.
Subsequent contributions:
* Pose clarifying questions if ambiguities or uncertainties arise
* Critically evaluate the hypotheses proposed thus far, addressing the following aspects:
  - Adherence to criteria
  - Utilitiy and practicality 
  - Level of detail and specificity
[...]
Termination condition:
When sufficient discussion has transpired (typically 3-5 conversational turns, with a maximum of 10 turns) and all relevant questions have been thoroughly addressed, conclude the process by writing "HYPOTHESIS" (in all capital letters) followed by a concise and self-contained exposition of the finalized idea. 
[...]
```
- Iterative assumptions identification
  - Iteratively identifies testable intermediate assumptions
- Research expansion
  - reviews existing hypotheses and the research overview and feedback provided by the Meta-review agent in the previous iteration 

**Reflection**: <mark>Simulates the role of a scientific peer reviewer </mark>
- Initial review
  - initial review assessing correctness, quality, novelty, and a preliminary assessment of safety of the generate hypotheses
- Full review
  - Identify relevant articles for improved reasoning and grounding
  - Evaluates correctness, quality and novelty using full literature search
- Deep verification review
  - Decomposes hypothesis into constituent assumptions
  - Assumptions are further broken down into subassumptions
  - Evaluated for correctness
- <mark> Observation review </mark>
  - Explores whether the hypothesis can provide insights on existing experimental findings 
```
Instructions:
1. Observation extraction: list relevant observations from the article.
2. Casual analysis: for each observation 
  a. State if its cause is already established
  b. Assess if the hypothesis could be a casual factor
[...]
Scoring:
* Alreadye explained: hypothesis consistent, but causes are known. No novele explanation.
[...]
```
- Simulation review
  - review hypotheses by simulationg them in a step-wise manner
- Recurrent/tournament review
  - Identifies recurring issues and improvement opportunities
    - critically examining the correctness, quality, and novelty of the generated hypotheses and research proposals
    - Evaluates the potential of each hypothesis to provide an imporved explanation for existing research observations 

**Ranking**: Orchestrates an Elo-based tournament to assess and rank the generated hypotheses, providing rationale
```
You are an expert evaluator tasked with comparing two hypotheses.
Evaluate the two provided hypptheses and determine who one is superior based on the specified. 
[...]
```
```
You are an expert in comparative analysis, simulating a panel of domain experts engaged in a structured discussion to evaluate two competeing hypotheses.
[...]
Debate procedure:
The discussion will unfold in a series of turns, typically ranging from 3 to 5, with a maximum of 10.
[...]
Termination and judgment:
Once the discussion has reached a point of sufficient depth [...]
```

**Proximity**: calculates the similarity between hypotheses and builds a proximity graph

**Evolution**: Refines existing hypotheses 
- Enhancement through grounding 
- Coherence, practicality and feasibility improvements
- Inspiration from existing hypotheses 
- Combination 
- Simplification 
- Out-of-box thinking

**Meta-review**: summarizes common patterns identified in reviews and scientific debates in the tournament matches. Provides feedback to Reflection 

Li, B., Saini, A.K., Hernandez, J.G. et al. Agentic AI and the rise of in silico team science in biomedical research. Nat Biotechnol 44, 711–725 (2026). https://doi.org/10.1038/s41587-026-03035-1

<mark>**Current biomedical applications**</mark>  
https://www.nature.com/articles/s41587-026-03035-1/figures/2
- literatuve review
  - still have issues with 'figure-to-text'
- figure comprehension
- hypothesis generation
- experimental design
- data analysis

# Other links

## AI, LLMs, etc.  
The GPT-3 Architecture, on a Napkin https://dugas.ch/artificial_curiosity/GPT_architecture.html  
Improving Language Understanding by Generative Pre-Training https://www.cs.ubc.ca/~amuham01/LING530/papers/radford2018improving.pdf  
Language Models are Few-Shot Learners https://arxiv.org/pdf/2005.14165  
Understanding the Context Window in RAG and Agentic RAG https://medium.com/@dewasheesh.rana/by-dewasheesh-rana-b8404b0acb85  

## Agentic AI, machine learning for science  
Evaluating agentic AI for biological discovery in autonomous and copilot settings https://pmc.ncbi.nlm.nih.gov/articles/PMC13278126/    
Adverse outcome pathway-informed machine learning for predicting vascular toxicity of emerging organic pollutants https://pubs.rsc.org/em/article/28/4/1064/1236146/Adverse-outcome-pathway-informed-machine-learning  
Machine learning prediction model combined with network toxicology analysis identifies potential cardiotoxic components and mechanisms among 741 pesticides https://www.sciencedirect.com/science/article/pii/S0160412025006117  
Artificial Intelligence and Machine Learning Methods to Evaluate Cardiotoxicity following the Adverse Outcome Pathway Frameworks https://www.mdpi.com/2305-6304/12/1/87  


## AOPs
Development and analysis of an adverse outcome pathway network for human neurotoxicity https://link.springer.com/article/10.1007/s00204-019-02551-1  
Adverse outcome pathways for chemical toxicity and their applications to workers’ health: a literature review https://pmc.ncbi.nlm.nih.gov/articles/PMC7222038/  
Users' Handbook supplement to the Guidance Document for developing and assessing Adverse Outcome Pathways https://www.oecd.org/content/dam/oecd/en/publications/reports/2018/02/users-handbook-supplement-to-the-guidance-document-for-developing-and-assessing-adverse-outcome-pathways_g17a284f/5jlv1m9d1g32-en.pdf  
Increasing Scientific Confidence in Adverse Outcome Pathways: Application of Tailored Bradford-Hill Considerations for Evaluating Weight of Evidence https://www.sciencedirect.com/science/article/pii/S0273230015000744  
Agentic AI for literature reviews: The complete guide https://anara.com/blog/agentic-ai-for-literature-reviews


- Make agent for literature review
- Make agent for discussion of differing topics

- edit the book rec skill to prioritize the seattle public library books

