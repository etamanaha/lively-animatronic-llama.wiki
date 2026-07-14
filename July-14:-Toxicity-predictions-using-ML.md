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
- Current method is **Quantitative Structure Activity Relationship (QSAR) models**: "a mathematical model that relates the chemical structure of a molecule to its physicochemical properties or biological activity" -> can predict properties and activity 
- ML-based QSAR/QSPR models
  - chemical structure is used as the basis for predictions https://www.sciencedirect.com/science/article/pii/S2472555222137147?pes=vor&utm_source=acs&getft_integrator=acs
  - molecules are encoded with predefined representation

### 1. Choosing relevant **toxicity datasets** and endpoints
- In vivo toxicity data for 80,000 compounds against a total of 59 acute systemic toxicity end points https://pubs.acs.org/doi/10.1021/acs.jcim.8b00685
#### Choosing relevant assay end points 
- **End point**: specific outcome being predicted
- **Proxy end point**: experimentally measurable endpoint used as a substitute for a harder-to-measure real-world endpoint
    - e.g. hERG channel inhibitor assays are used as a proxy end point for some cardiotoxicity signals such as QT prolongation
- Table 2. *Data Sets Examined by Authors of This Study That Are Recommended for Machine Learning Models as They Represent Large Data Sets with Well-Defined End Points*
#### 
### 2. Encoding **chemical structures** into meaningful features
**Graph Neural Networks (GNNs)**: neural network designed to wr on graph-structured data
- atoms = nodes
- bonds = edges
- atom properties = node features
- bond properties = edge features


- can directly learn molecular representations from chemical structures on the fly as the model is trained rather than relying on manually engineered fingerprints or descriptors
- **message passing** iteratively updates atom/bond representations using local neighborhood information
  - ensures that all operations performed by the model are independent of any particular ordering of the constituent nodes
  **Chemprop**: message-passing neural entwork
- atoms and edges are initially described by simple physicochemical prperties
- **2D GNNs**: only simple atom and bond properties 
- **3D GNNs**: additionally incorporate 3D coordinates (spatial information)
- can serve as encoder that processes a molecular graph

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

