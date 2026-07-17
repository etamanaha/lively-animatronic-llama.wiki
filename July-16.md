# [Practical guide to Graph Neural Networks(GNN) | Part 1:Building blocks](https://medium.com/@nikitaprofessional01/practical-guide-to-graph-neural-networks-gnn-part-1-building-blocks-93c292fb77f3)
## Message passing
- MESSAGE: node -> neighbor
  - Every node uses a **function** to create a message to each neighbor consisting of its own features or also its neighbor's features.
- AGGREGATE: Collect message from all neighbors using a **permutation-equivariant function**
- UPDATE: Process collected information and update its features using a **function**
  - introduce a **self-loop**
- One hop: your neighbor
- two hops: your neighbor's neighbor
<img width="550" height="354" alt="Screenshot 2026-07-16 at 1 42 32 PM" src="https://github.com/user-attachments/assets/14b92231-dec8-498b-a4b0-23781374289d" />

## Message passing problems 
- scale problem: popular nodes get too much info
- info loss: node might lose their own features
### Solution
- **Self loops**: Have nodes talk to themselves
- **Degree normalization**: balance the influence of neighboring nodes relative to the number of connections each node has 
  - e.g. if 2 neighbors, then divide by $sqrt(2)$; if 100 neighbors, then divide by $sqrt(100)$

---

# [Artificial intelligence revolution in toxicology: Clinical precision, global equity, and the 2030 roadmap](https://www.sciencedirect.com/science/article/pii/S0378427426000548)
- early computational efforts were mostly QSAR 
- now integrating DL, multimodel architectures, and expanded databases 

## AI in clinical toxicology
- used as decision support tools, not diagnostic system
  - can rapidly integrate and analyze diverse data streams -> can supprot clinician data streams 
## AI in

## AI in toxicological research
- move beyond animal testing and in vitro assays
- new challenges: model validation, mechanistic interpretabilty, critical distinction between **predictive accuracy** and **mechanistic reliability**
  - **predictive accuracy**: the measue of how accurately a model predicts outcomes in a dataset
  - **mechanistic reliabiltity**: 
### New approach methodologies (NAMs)
#### current state
- DL models (e.g. DeepTox, GNNs) surpass QSAR for certain fields
- [Xie et al. (2025)](https://doi.org/10.3390/toxics13110953) introduced a heterogeneous toxicological knowledge graph (toxKG) integrated with GNNs to predict molecular toxicity
- traditional QSAR: molecular fingerprints, lose 3D information
- GNNs: can capture molecular topology and atom-level interactions -> more accurate predictions 
- **Physics-informed neural networks (PINNs)**: embed biochemical reaction kinetics 
- can prove if prediction is correct (predictive accuracy). harder to prove if the molecular parts identified by AI are the reasons for the toxicity (mechanistic reliability)
#### what to do
- implement **systematic verification frameworks**
- **"leave top1-out" approach**: remove the highest-ranked feature -> reduced dataset
- without these protocols, there will be high predictive accuracy and low mechanistic insight
### AI-powered drug toxicity prediction
- GNNs are often used for cardiotoxicity assessment (hERG)
  - **Graph Attention Networks**
  - **Gated Recurrent Units**
- **Multi-task deep neural networks (MTDNNs)**: enable simultaneous prediction of multiple toxicity endpoints
- **Pre-trained molecular embeddings**
- databases
  - **CompTox Chemicals Dashboard**
  - **DSSTox**
  - **ToxCast**


**Target prediction accuracy**
**Feature importance accuracy**
**Mechanistic reliability**
**Opaque**: the black box nature of AI models (the hidden layers between the input and output)
**Applicability domain**: defines the theoretical and empirical boundaries within which a predictive model generates reliable and accurate results (models can only be applied to data similar enough to the training data)
**Explainability (XAI) metrics**
- **SHapely Additive exPlanations (SHAP)**: based on game theory (model feature = player, model outcome = payoff)
- **Local Interpretable Model-Agnostic Explanations (LIME)**: approximate behavior of a complex model with a simpler, more interpretable model 
- **Advsere outcome pathway** 

transformer architectures
look into memory