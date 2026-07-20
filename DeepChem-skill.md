https://machinelearningmastery.com/building-agentic-workflows-in-python-with-langgraph/
LangGraph 
- node: unit of work
  - plain python function
  - takes current state re argument, returns dictionary of fields it wants to update
- edge: defines what runs next
- shared state object: carries complete message history through every step
  - TypedDict that acts as shared memory
  - ndes read from it and write updates to it
- the model runs inside a node

**register a function**: adding it to a central registry or lookup table so another system can invoke it later
**MessagesState**: TypedDict with a single messages field that uses the add_messages reducer instead of plain overwriting
- every time a node returns a new message, they get appended 
**thread_id**

**invocation**: the execution of a component or workflow


**Molecular ML**: application of AI to analyse, predict, and design chemical and biological structures
- translates complex molecular structures into mathematical formats
**MoleculeNet**: a prominent, large-scale open-source benchmark and suite of datasets designed to evaluate and train ML models on chemical and biological data
- Example datasets:
  - **Tox21**
  - **BBBP**: standard ML benchmark dataset used in drug discovery
**benchmark**: a standardized test used to evaluate and compare the performance of different technologies. In AI, it provides a fixed set of data and rules, allowing researchers to prove that their new algorithm performs better, faster, or more accurately than previous methods. 
**[PyTorch](https://pytorch.org/get-started/locally/)**: open-source ML and DL framework primarily developed by Meta's AI Research Lab. 
**TorchDrug**: open-source, PyTorch-native ML toolbox specifically designed for drug discovery and molecular science
**[TensorFlow](https://www.tensorflow.org/)**: free, open-source software library developed by Google Brain for ML and AI
**[JAX](https://docs.jax.dev/en/latest/notebooks/thinking_in_jax.html)**: open-source Python library developed by Google used primarily for numerical computing and large-scale ML research

**Core dependency**: foundational piece of software, service, or system that a primary application requires to function.

**Featurizer**: a tool, script, or algorithm that transforms raw unstructured data into clean numerical representations (called features) that ML models can understand and process. 
**Loader**: built-in data processing API used to read raw scientific data, transform the raw information into ML-friendly formats, and package it into a DeepChem dataset
- Example
  - CSVLoader: utility used to read tabular data from CSV files, automatically featuriz the chemical or biological inputs, and convert them into DeepChem's DiskDataset format for ML
**SMILES**: compact text string to represent molecular connectivity
**SDF**: structured data format that records detailed atom coordinates along with associated metadata and properties 

**Transfer learning**: ML technique where a model developed for a specific task is reused as the starting point for a new, but related, task
- **ChemBERTa**
- **GROVER**
- **MolFormer**

**Circular fingerprint**: a mathematical representation of a molecule's structure used to discover local properties andd compare chemical similarities

**Receiver Operating Characteristic - Area Under the Curve (ROC-AUC)**: performance metric used to evaluate binary classification models

What goes into AGENTS.md?
- README/md for agents
- dedicated, predictable palce to provide the context and instructions


