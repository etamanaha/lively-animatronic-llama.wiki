# Descriptions of the Six GNN Models

This document summarizes the six Graph Neural Network (GNN) models discussed in the article:

1. **GCN** — Graph Convolutional Network  
2. **GAT** — Graph Attention Network  
3. **R-GCN** — Relational Graph Convolutional Network  
4. **HRAN** — Heterogeneous Relation Attention Network  
5. **HGT** — Heterogeneous Graph Transformer  
6. **GPS** — Graph Positioning System  

The first two, **GCN** and **GAT**, are used as homogeneous graph baselines. The remaining four, **R-GCN**, **HRAN**, **HGT**, and **GPS**, are designed to work with heterogeneous knowledge graph information.

---

## 1. GCN — Graph Convolutional Network

### What it is

A **Graph Convolutional Network (GCN)** is a GNN that updates each node by aggregating information from its neighboring nodes.

In a molecular or biological graph, a node may represent a compound, gene, pathway, or another entity. The GCN learns a representation for each node by combining that node’s own features with features from its neighbors.

### How it works conceptually

A GCN performs a graph version of convolution. For each node, it collects information from adjacent nodes, applies learned transformations, and updates the node representation.

Simplified:

```text
New representation of node A
= function(node A features + aggregated neighbor features)
```

In a basic GCN, neighboring nodes are often aggregated in a relatively uniform way. This means the model does not inherently distinguish between many different biological relationship types unless the graph or features are modified to encode them.

### In this article

The article uses **GCN** as a baseline model. It is trained mainly using molecular fingerprint-derived features rather than the full heterogeneous toxicological knowledge graph.

Its role is to answer the question:

> How well does a standard graph model perform without explicit biological relation-type modeling?

### Strengths

- Simple and efficient.
- Widely used baseline for graph learning.
- Can capture local neighborhood structure.
- Useful for comparing against more complex heterogeneous GNNs.

### Limitations

- Does not naturally distinguish different biological relationship types.
- Less suitable for heterogeneous knowledge graphs with many node and edge types.
- May miss important semantic differences, such as:
  - chemical–gene interaction
  - gene–pathway membership
  - chemical–assay activity
  - pathway–adverse outcome association

### Summary

GCN is a strong and simple graph baseline, but it is limited when the graph contains many biologically distinct relationship types.

---

## 2. GAT — Graph Attention Network

### What it is

A **Graph Attention Network (GAT)** is a GNN that uses attention mechanisms to assign different importance weights to different neighboring nodes.

Unlike GCN, which often aggregates neighbors more uniformly, GAT learns which neighbors are more relevant for a prediction.

### How it works conceptually

For each node, GAT calculates attention scores over neighboring nodes. These scores determine how much influence each neighbor has on the updated node representation.

Simplified:

```text
Node A attends strongly to important neighbor B
Node A attends weakly to less relevant neighbor C
Updated node A = weighted combination of neighbor information
```

### In this article

The article uses **GAT** as another homogeneous graph baseline. It tests whether attention over neighboring nodes improves toxicity prediction compared with GCN.

The reported results suggest that GAT can capture some attention-based dependencies, but it does not clearly outperform GCN on the Tox21 toxicity tasks.

### Strengths

- Learns that some neighboring nodes are more important than others.
- More flexible than simple neighborhood averaging.
- Can provide attention weights that may help interpret local graph influence.
- Useful when different neighbors contribute unequally to a prediction.

### Limitations

- Standard GAT does not fully model heterogeneous relation types unless extended.
- Attention over neighbors is not the same as explicit biological relation modeling.
- Attention weights should not automatically be interpreted as causal explanations.
- In this article, GAT performs slightly worse overall than GCN in the baseline comparison.

### Summary

GAT improves on GCN by weighting neighbors differently, but in this study it does not fully capture the heterogeneous biological information needed for the best toxicity prediction performance.

---

## 3. R-GCN — Relational Graph Convolutional Network

### What it is

A **Relational Graph Convolutional Network (R-GCN)** extends GCN to handle graphs with multiple types of relationships.

This makes R-GCN better suited for knowledge graphs, where edges have different meanings.

### How it works conceptually

In a normal GCN, all edges are usually treated similarly. In an R-GCN, each relation type can have its own transformation.

Example relationship types:

```text
chemical → binds gene
chemical → active in assay
gene → participates in pathway
pathway → associated with adverse outcome
```

R-GCN learns how to pass messages differently depending on the type of relationship.

Simplified:

```text
Message from gene through "chemical-binds-gene" edge
≠
Message from pathway through "gene-in-pathway" edge
```

### In this article

The article uses **R-GCN** as one of the heterogeneous graph models that incorporates ToxKG knowledge graph information.

R-GCN performs strongly across several Tox21 endpoints and shows clear improvement over homogeneous baselines.

### Strengths

- Designed for multi-relation graphs.
- Explicitly models edge types.
- Better suited than GCN/GAT for toxicological knowledge graphs.
- Can capture biological semantics encoded in relation types.
- Performs strongly in the article’s experiments.

### Limitations

- Can become parameter-heavy when there are many relation types.
- May need regularization or parameter sharing.
- More complex than GCN.
- Still may not fully capture long-range or global graph dependencies.

### Summary

R-GCN is useful when the graph contains different kinds of biological relationships. It improves toxicity prediction by allowing the model to treat different relation types differently.

---

## 4. HRAN — Heterogeneous Relation Attention Network

### What it is

A **Heterogeneous Relation Attention Network (HRAN)** is a heterogeneous GNN model that uses attention over different relation types.

It is designed to learn which types of biological relationships are most important for the prediction task.

### How it works conceptually

HRAN extends the idea of relation-aware graph learning by adding attention over heterogeneous relations.

Instead of only learning separate transformations for different edge types, HRAN learns which relation types deserve more attention.

Simplified:

```text
For one toxicity endpoint:
chemical–gene relations may be most important

For another toxicity endpoint:
gene–pathway relations may be more important
```

The model can dynamically emphasize different relation types depending on the prediction context.

### In this article

The article evaluates **HRAN** as one of the heterogeneous graph models that incorporates ToxKG features.

HRAN outperforms homogeneous baselines in some receptor tasks, but it is not the strongest overall model in the study.

### Strengths

- Handles heterogeneous graphs.
- Uses attention to weight relation types.
- Can emphasize biologically relevant relationships.
- Potentially improves interpretability by identifying influential relation categories.
- More expressive than standard GCN or GAT.

### Limitations

- More complex than GCN and R-GCN.
- Attention weights may not always correspond to true biological mechanisms.
- In this study, HRAN performs slightly below GPS and R-GCN overall.
- May require careful tuning and sufficient data.

### Summary

HRAN is designed to learn which types of biological relationships matter most. It adds relation-level attention, improving flexibility and interpretability, although it is not the top-performing model in the article.

---

## 5. HGT — Heterogeneous Graph Transformer

### What it is

A **Heterogeneous Graph Transformer (HGT)** is a transformer-style graph model designed for heterogeneous graphs.

It uses attention mechanisms while accounting for different node types and edge types.

### How it works conceptually

HGT applies transformer-like attention to graph neighborhoods. However, unlike a standard transformer, it is designed for graphs where nodes and relations have different semantic types.

In ToxKG, node types may include:

```text
Chemical
Gene
Pathway
Assay
Adverse outcome
Molecular initiating event
```

Relation types may include:

```text
chemical-binds-gene
chemical-active-in-assay
gene-in-pathway
key-event-triggered-by
```

HGT learns attention patterns while preserving this type information.

Simplified:

```text
Chemical node attends to gene nodes, pathway nodes, and assay nodes
while accounting for node type and relation type
```

### In this article

The article evaluates **HGT** as one of the heterogeneous graph models. It performs strongly and stably across several Tox21 endpoints, although GPS is reported as the best overall model.

### Strengths

- Designed for heterogeneous graphs.
- Uses transformer-style attention.
- Can model complex semantic interactions.
- Handles multiple node and edge types.
- More expressive than standard GCN or GAT.
- Strong performance in several endpoints.

### Limitations

- More computationally complex.
- Requires more careful implementation.
- May require more data than simpler models.
- Attention-based interpretability can be misleading if treated as causal.
- Less simple to replicate than GCN or R-GCN.

### Summary

HGT brings transformer-style attention to heterogeneous graphs. It is well suited for toxicological knowledge graphs because it can model different biological entities and relationships in a flexible way.

---

## 6. GPS — Graph Positioning System

### What it is

**Graph Positioning System (GPS)** is the strongest-performing model reported in the article.

The article describes GPS as combining advantages of GNNs and transformers. It integrates local graph message passing with broader graph-level or transformer-style representation learning.

### How it works conceptually

GPS-style models typically combine two forms of graph learning:

1. **Local message passing**
   - Learns from nearby graph neighborhoods.
   - Captures local biological and structural patterns.

2. **Global attention or transformer-style learning**
   - Captures longer-range dependencies.
   - Learns broader graph context.

Simplified:

```text
Local GNN component:
captures nearby graph structure

Global transformer-like component:
captures broader graph context

Combined representation:
supports stronger toxicity prediction
```

### In this article

The article reports that **GPS** achieves the best overall performance among the six evaluated models.

It achieves a reported AUC of **0.956** on the **NR-AR** endpoint and strong performance on other Tox21 receptor tasks.

The authors interpret this as evidence that combining molecular fingerprints with heterogeneous biological knowledge graph information improves toxicity prediction.

### Strengths

- Best-performing model in the article.
- Combines local and global graph learning.
- Integrates molecular fingerprint information with ToxKG features.
- Benefits from both GNN-style message passing and transformer-style attention.
- Strong generalization across multiple Tox21 endpoints.
- Potentially useful for mechanism-informed toxicity prediction.

### Limitations

- More complex than GCN, GAT, or R-GCN.
- Requires more implementation detail for exact replication.
- Computationally more demanding.
- Generalizability still needs external validation on real-world toxicity datasets.
- Applicability-domain analysis and uncertainty quantification remain needed.
- Interpretability is improved but not fully solved.

### Summary

GPS is the article’s strongest model because it combines local graph learning with broader contextual learning. It appears especially effective when molecular structural features are combined with heterogeneous biological knowledge graph information.

---

# Side-by-Side Comparison of the Six Models

| Model | Full Name | Graph Type | Main Mechanism | Role in Article | Main Takeaway |
|---|---|---|---|---|---|
| **GCN** | Graph Convolutional Network | Homogeneous | Aggregates neighbor information | Baseline | Simple and stable, but limited without relation-type modeling |
| **GAT** | Graph Attention Network | Homogeneous | Uses attention over neighboring nodes | Baseline | More flexible than GCN, but did not clearly outperform it |
| **R-GCN** | Relational Graph Convolutional Network | Heterogeneous | Uses relation-specific graph convolution | KG-integrated model | Strong performance because it explicitly models edge types |
| **HRAN** | Heterogeneous Relation Attention Network | Heterogeneous | Uses attention over relation types | KG-integrated model | Learns which biological relations matter, but not best overall |
| **HGT** | Heterogeneous Graph Transformer | Heterogeneous | Transformer-style attention over node and edge types | KG-integrated model | Strong and stable for complex heterogeneous graphs |
| **GPS** | Graph Positioning System | Heterogeneous / global graph | Combines local message passing with global attention | Best-performing model | Highest reported performance; strongest integration of structure and KG context |

---

# Overall Interpretation

The six models differ mainly in how well they handle graph complexity.

- **GCN** and **GAT** are simpler homogeneous graph models.
- **R-GCN**, **HRAN**, **HGT**, and **GPS** are designed to handle heterogeneous knowledge graph information.
- The article finds that models incorporating ToxKG biological relationships generally outperform models based only on molecular structural features.
- **GPS** performs best overall, likely because it combines local graph learning with broader transformer-like graph context.

In short:

```text
GCN/GAT:
learn mostly from structural graph features

R-GCN/HRAN/HGT/GPS:
learn from molecular features plus biological knowledge graph relationships

GPS:
best combines local and global graph information
```