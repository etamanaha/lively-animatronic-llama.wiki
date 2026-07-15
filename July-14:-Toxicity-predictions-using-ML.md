## Recent Advances in Toxicity Prediction: Applications of Deep Graph Learning (2023)
https://pubs.acs.org/doi/10.1021/acs.chemrestox.2c00384

#### General preliminaries
- in 1930s, invention of **quantitative structure-activity relationships (QSAR)**: "a mathematical or computational framework for revealing relationships between chemical structures and biological activities of molecules"
- 1980s ML algorithms + QSAR = traditional/shallow learning methods
  - vector machines (SVM), random forests (RF), K-nearest neighbors (KNNs), decision trees (DTs)
  - rely on statistical principles to identify relationships
- in 2000s, DL started outperforming shallow learning methods 
  - natural language processing (NLP), computer vision (CV), medical image analysis, bioinformatics
- **molecular descriptors**: quantitative representations of molecules, typically in the form of numerical values or vectors
  - **1D Molecular Descriptor**: symbolic representation 
    - physicochemical parameters (e.g. MW, pH, EC)
    - cheminformatic tools (e.g. RDKit) are used to predict descriptor values
  - **2D Molecular Descriptor**: structure fragments or substructure fragments 
  - **3D Molecular Descriptor**: also include 3D conformation properties 
- **molecular representations**: structural depictions of molecules, such as sequences and graphs
  - **Molecular fingerprints**: 2D representation descriptor 
    - **structural keys**: provide fingerprints in the format of the binary bit string 
      - MACCS is widely used structural key
        - 166 public fragments -> fingerprint is vector of 166 dimensions
    - **hashed fingerprint**
      - **path-based fingerprints**:
      - **circular fingerprints**: use atom neighbors (e.g. ECFP)
  - **Sequence representation**
    - **Simplified molecular input line entry system (SMILES)**: describes connectivity and chirality
  - **Graph representations**: denote molecular 2D topology containing nodes, edges, and their connectivity
    - can be obtained from sequence representations like SMILES using RDKit
    - atoms = nodes, bonds = edges, properties of atoms = atom features (e.g. formal charge, atomic number), bond properties = edge features (e.g. bond types)
    - **Graph convolutional neural networks (GCNs)**
    - **Message passing neural networks (MPNN)**
  - **Geometry representations**: includes 3D structure information
    - **Equivariant graph neural networks (EGNN)**
#### Data sets
Current public toxicity datasets can be divided into 4 parts
1. <mark>traditional toxicitiy prediction data sets</mark> (e.g. Tox21, SIDER, ToxCast, ClinTox)
2. regression tasks about the experimental results (e.g. LD50, IGC50)
  - test amount that could cause mortality
3. drug-induced liver injury (e.g. DILIrank, DILIst)
4. record whether a chemical will block hERG channels (e.g. hERGCentral)
---

## Graph Neural Network-Based Toxicity Prediction by Integrating Molecular Fingerprints and Knowledge Graph Features 
https://pmc.ncbi.nlm.nih.gov/articles/PMC12656225/

### Integrate knowledge graphs with Graph Neural Networks (GNNs)
- "GNNs can effectively extract features from molecular graph structures"
  - exisitng GNN models focus on structual feature learning and do not capture complex relationships -> not generalizable 
- "KGs can effectively integrate heterogeneous biological information from multiple sources -> providing richer semantic context and structured prior knowledge"

### Construction of the Toxicological Knowledge Graph ToxKG
- constructed a toxicological knowledge graph (ToxKG)
  - **heterogeneous graph models**
  - based on ComptoxAI knowledge graph https://pubs.acs.org/doi/10.1021/acs.chemrestox.2c00074
    - imported data into a Neo4j graph database
    - converted to PubChem CIDs
    - integrated **Reactome database**
- **entity types**: chemical, gene, pathway, KeyEvent, AOP, MolecularInitiating Event, AdverseOutcome, Assay (Table 1)
- **relationship types**: chemical binds gene, chemical decrease expression, chemical increasing expression, gene in pathway, gene interacts with gene (Table 2)
- **node types**: chemical, gene, pathway 

### Construction of Node and Edge Feature Matrices
- **GNN Models**
  - **Homogeneous graphs**: using molecular fingerprints -> can noot distinguish between different types of relationships
    - Graph Convolutional Network (GCN)
    - Graph Attention Network (GAT)
  - **Heterogeneous graphs**: incorporating knowledge graph features
    - Relational Graph Convolutional Network (R-GCN)
      - **relation-specific convolution mechanisms**
    - Heterogeneous Representation Aggregation NEtwork (HRAN)
      - R-GCN + **attention mechanism**
    - Heterogeneous Graph Transformer (HGT)
      - Transformer architecture
    - Graph Positioning System (GPS)
      - GNNs + Transformers 

### Training code and model parameters
https://github.com/xiejunjie1010-sudo/Molecular-toxicity-prediction.git

---

## Machine Learning for Toxicity Prediction Using Chemical Structures
https://pubs.acs.org/doi/10.1021/acs.chemrestox.5c00033
- How ML can be used to predict molecular toxicity from chemical structures, especially in drug discovery.
- ML models can help by predicting toxicity earlier, before compounds are synthesized or expensive biological testing
- 5 critical pillars for success using ML tools for toxicity prediction
  1. Data set selection 
  2. Structural representations
  3. Model algorithm
  4. Model validation 
  5. Translation of predictions to decision-making

### 1. Choosing relevant **toxicity datasets** and endpoints
- In vivo toxicity data for 80,000 compounds against a total of 59 acute systemic toxicity end points https://pubs.acs.org/doi/10.1021/acs.jcim.8b00685
#### Choosing relevant assay end points 
- **End point**: specific outcome being predicted
- **Proxy end point**: experimentally measurable endpoint used as a substitute for a harder-to-measure real-world endpoint
    - e.g. hERG channel inhibitor assays are used as a proxy end point for some cardiotoxicity signals such as QT prolongation
- Table 2. *Data Sets Examined by Authors of This Study That Are Recommended for Machine Learning Models as They Represent Large Data Sets with Well-Defined End Points*

### 2. <mark>Encoding **chemical structures** into meaningful features</mark>
- **Molecular descriptor**: A numerical value calculated from a molecule
#### Molecular keys and fingerprints
- **Structural keys**: binary vectors where each bit indicates whether a predefined substructure is present
  - **MACCS keys**: type of structural key
- **Chemical fingerprint**: numerical representation of molecular structure as a binary or count-based vector
  - **Extended Connectivity Fingerprints (ECFPs)**: type of fingerprent (Morgan fingerprint)
#### 2D Descriptors
- calculated from molecular connectivity 
#### 3D Descriptors
- calculated using the 3D structure of a molecule
- all previous methods did not take into account 3D information
#### <mark>Graph-based representations</mark>
**Graph Neural Networks (GNNs)**: neural network designed to wr on graph-structured data
- molecule = graph
- atoms = nodes
- bonds = edges
- atom properties = node features
- bond properties = edge features
- **2D GNNs**: uses molecular connectivity and atom/bond features
- **3D GNNs**: additionally incorporate 3D coordinates (spatial information)
- <mark>Represent the molecules as atoms and bonds -> Assign initial atom and bond features -> Pass message between neighboring atoms -> Update atom embeddings -> Pool atom embeddings into a molecular embedding -> Use that embedding for prediction</mark>
- **message passing** iteratively updates atom/bond representations using local neighborhood information
  - **Chemprop**: message-passing neural entwork

### 3. Selecting an appropriate **model algorithm**
- Most models make predictions for a data point (chemical) by using that data point's features and a set of model parameters that need to be fitted (trained) to the data 
- deep learning can overcome bias-variance trade-off with double decent
  - **NeuralDock**

- **Neural Networks (NNs, multilay perception/feedforward)**

### 4. **Validating models** properly

### 5. Translating predictions into **real-world decisions**

### Challenges in Translating Preclinical Toxicity Data to Human-Relevant Predictions

### Terms
Box 1: Feature Space, Information content, Chemical Space, Overfitting, Applicability Domain, Prospective validation

**On-target toxicity**: a drug affects its intended target and this itself causes adverse effects.  
**Off-target toxicity**: interactions of the drug with unintended biological targets.  
**Pharmacokinetic (PK) properties**: how a compound moves through the body over time
  Observed through the 4 parameters: **Absorption, Distribution, Metabolism, and Excretion (ADME)**

**bias-variance trade-off**: trade-off between having lower prediction power and overfitting.  
**Double decent**: a point where highly overparameterized models can generalize well seen in DL 

