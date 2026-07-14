## Graph Neural Network-Based Toxicity Prediction by Integrating Molecular Fingerprints and Knowledge Graph Features 
https://pmc.ncbi.nlm.nih.gov/articles/PMC12656225/

- Current ML models of **QSAR**: SVM, RF, NN 
  - perform toxicity classification by extracting molecular fingerprints 
  - no consideration of complex interactions -> can limit accuracy 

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

## Machine Learning for Toxicity Prediction Using Chemical Structures
https://pubs.acs.org/doi/10.1021/acs.chemrestox.5c00033
We focus on discussing the role of ML models in predicting in vitro toxicity assays, in vivo animal study outcomes, and human-relevant toxicity throughout the drug discovery process.

### 1. Data set selection 
- In vivo toxicity data for 80,000 compounds against a total of 59 acute systemic toxicity end points https://pubs.acs.org/doi/10.1021/acs.jcim.8b00685
  - in vivo is only available at advanced stages. in vitro is used for early screening

### 2. Structural representations
**Graph Neural Networks (GNNs)**
- can directly learn molecular representations from chemical structures on the fly as the model is trained rather than relying on manually engineered fingerprints or descriptors
- **message passing** iteratively updates atom/bond representations using local neighborhood information
  - ensures that all operations performed by the model are independent of any particular ordering of the constituent nodes
  **Chemprop**: message-passing neural entwork
- molecules are initially featurized graphs, atoms are nodes and bonds are adges 
- atoms and edges are initially described by simple physicochemical prperties
- **2D GNNs**: only simple atom and bond properties 
- **3D GNNs**: additionally incorporate 3D coordinates (spatial information)
- can serve as encoder that processes a molecular graph


### 3. Model algorithm
- Most models make predictions for a data point (chemical) by using that data point's features and a set of model parameters that need to be fitted (trained) to the data 
- deep learning can overcome bias-variance trade-off with double decent
  - **NeuralDock**

- **Neural Networks (NNs, multilay perception/feedforward)**

### 4. Model validation 

### 5. Translation of predictions to decision-making

### Challenges in Translating Preclinical Toxicity Data to Human-Relevant Predictions

**Quantitative Structure Activity/Property Relationship (QSAR/QSPR) models**
ML-based QSAR/QSPR models
- chemical structure is used as the basis for predictions https://www.sciencedirect.com/science/article/pii/S2472555222137147?pes=vor&utm_source=acs&getft_integrator=acs
- molecules are encoded with predefined representation

### Terms
Box 1: Feature Space, Information content, Chemical Space, Overfitting, Applicability Domain, Prospective validation

**On-target toxicity**: a drug affects its intended target and this itself causes adverse effects.  
**Off-target toxicity**: interactions of the drug with unintended biological targets.  
**Pharmacokinetic (PK) properties**: how the body interacts with administered substances
  Observed through the 4 parameters: **Absorption, Distribution, Metabolism, and Excretion (ADME)**

**bias-variance trade-off**: trade-off between having lower prediction power and overfitting.  
**Double decent**: a point where highly overparameterized models can generalize well seen in DL 

