## Code-based vs no-code agentic AI workflows 

https://www.scoutos.com/blog/code-vs-no-code-agentic-ai-pros-cons-and-key-insights
https://medium.com/@pranavnairop090/the-ultimate-guide-to-agentic-ai-frameworks-in-2025-code-vs-no-code-showdown-542a8570eb8e

### Code-based
- require programming expertise 
- provide foundation for scalable, customizable AI systems 
- **Advantages*: Flexibility, Scalability, Granular control
- **Disadvantages**: Complex setup, Ongoing Maintenance

**LangGraph**
https://medium.com/@tahirbalarabe2/%EF%B8%8Flangchain-vs-langgraph-a-comparative-analysis-ce7749a80d9c
https://docs.langchain.com/oss/python/langgraph/overview
https://medium.com/@ashutoshsharmaengg/getting-started-with-langgraph-a-beginners-guide-to-building-intelligent-workflows-67eeee0899d0 (How to setup)
- LangChain: Chaining LLM operations, linear workflows
  - each step depends on the output of the previous one 
  - modularity: can mix and match components (e.g. use different LLMs for different sections)
  - example of process good for LangChain: retrieve data -> summarize -> generate response
  - directed acyclic graph (DAG): tasks are executed in specific order
- LangGraph: good for nonlinear workflows
  - example of nonlinear workflow: task management assistant
  - Extension of LangChain with <mark>graph-based execution flows</mark>
    - Can structure agent workflows as graphs, where nodes represent actions or functions, and edges represent the transitions between actions
      - Each node performs a specific action or represents an AI agent (e.g. an LLM call, tool invocation, python function)
        - Entry point: node that marks where execution begins; Finish point: node that marks where execution ends 
      - Once a node completes its action, an edge determines which node is executed next 
        - **Conditional edges**: decision points. Based on the output of a node and the state, the graph can choose to go down different paths 
        - **Direct "normal" edges**: straightforward connections. THe workflow moves from one node to the next
    - allows for loops and revisiting previous states -> good for interactive system 
  - Focused entirely on agent orchestration 
  - good for applications that require maintained context over long periods of time, multi-agent systems, nonlinear workflow
  - made up of nodes, edges, and <mark>states</mark>
  - Builing conversational chains
    - Messages

https://medium.com/@omeryalcin48/langgraph-notes-state-management-62ea5b5a5cdd
<mark>State management</mark>
- <mark>LangGraph State</mark>: shared memory accessible to all nodes
   - how to define it: https://medium.com/@omeryalcin48/langgraph-notes-state-management-62ea5b5a5cdd
- Provides constant context 
- State consists of schema (input to all nodes and edges) and reducer function (applied after nodes emit updates to the state)
- State lifecycle 
  - traditional chain pattern: each node only sees previous node's output
  - LangGraph state pattern: <mark>each node can see and modify the complete shared state</mark> -> robust state management
- reducers: pure functions that define how new data combines with existing data

<mark>text splitter</mark>: Used to break large documents into smaller chunks

**
### No-Code 
- drag-and-drop modules
- visual AI workflows
- **Advantages**: Less programming knowledge, Faster implementation, fewer specialized developers -> reduced costs
- **Disadvantages**: Limited customization, Lack of unification, Scalability concerns 


### Combining the two

## RAG (retrieval augments generation)
- framework that allows LLMs to retrieve facts from an external database before answering a question
- augmentation: retrieved information is combined with user question and any additional context
- instead of relying solely on pre-trained knowledge

### Vector-only RAG
- vector search over text embeddings (numerical vector representations)
- the response's content is confined to the text fragments in the retrieved chunks -> incomplete or fragmented answers 
- Basic RAG: based on semantic search in vector databases 
  - fails to capture context

### GraphRAG
https://neo4j.com/blog/genai/what-is-graphrag/
- Uses knowledge graphs to represent and connect information to capture not only more data points but also their relationships
- cannot explain the sources of the gathered information 
- combines knowledge graph, vector search, and graph data science
<img width="757" height="389" alt="Screenshot 2026-07-13 at 4 29 46 PM" src="https://github.com/user-attachments/assets/1fb6935e-5261-449c-9761-63e54796a0ec" />
- **Advantages**: 
  - by following relevant relationships, GraphRAG can retrieve information that may not be directly mentioned in the initial set 
  - can filter and rank retireved info -> improves quality
  - better explainability -> easier to trace sources
  - can integrate structured and unstructured data
- **Retriever types**: can be combined or sequenced
  - listed in https://neo4j.com/blog/genai/what-is-graphrag/
  - 
- Lexical graph
- Domain graph

**How to make a GraphRAG**

**Knowledge graph**
https://neo4j.com/blog/genai/what-is-knowledge-graph/
- in a RAG system, the knowledge graph serves as the flexible memory companion to the language skills of LLMs, such as summarization, translation, and extraction
- facts and entities are represented as nodes, attributes connected with typed relationships 
- typically stored in a graph database, which natively stores the relationships between data entities
- entities can represent objects, events, situations, or concepts 
- the relationships between these entities capture the context and meaning of how they are connected
- stores data, relationships, and <mark>organizing principles</mark>

**How they work**: https://neo4j.com/blog/genai/what-is-knowledge-graph/
- **Nodes** (aka vertices): denote and store details about entities
  - Each node as at least 1 label to identify the **node type** and may have at 1 or more **properties** (attributes)
- **Entity**: people, place, object, institution
- **Relationships (aka edges)**: link two nodes together 
  - show how entities are related 
  - each relationship has a label identifying the **relationship type** and may hvae 1 or more **properties**
  - e-commerce knowledge graph ex: nodes represent entities such as people, products, and orders. There's a "placed order" relationship between the customer and order nodes 
- **Organizing principle(s)**: framework or schema that organizes nodes and relationships according to fundamental concepts


## Tools overview

## Testing the literature-search-europepmc skill again
**in build***: opencode -s ses_0a2ca65ceffefYKIb7g1cmVeBw
- amphetamines and adhd
- the 10 references match

**in info-fetcher**: opencode -s ses_0a2adf11fffeVvbWnLbc20zswG
- gave the the incorrect references and more than the amoutn in the json
- opencode -s ses_0a291c744ffeFx1IQf9BSwi1Og: go 9 refrences correct
- opencode -s ses_0a2865b87ffeTT7EzeQ1fZOSEA

**info-ftcher after python addition**: opencode -s ses_0a2768d40ffeCKxXqpslwxaD1f
- still asks me how many references even though I specified
- it works

**researcher**: opencode -s ses_0a2704605ffeyBDAsk9Y32XKkk
- still says it will use lieterature-search-europepmc
- sumamries are still bad 
- still downloading the full text 

**researcher in gemma**: opencode -s ses_0a246474fffe3sR3LM0hja2V5f
- still says it will use literature-search-europepmc
- asks for approval after plan which devstral does not
- i don't want to download the full text 
- didn't save the technical and final reports as md 
- names for the files
- In short: Summarizing online is faster for a single paper, but for a formal research project with multiple papers and a synthesis phase, the Download $\rightarrow$ Local Process pipeline is the "gold standard" for accuracy and reproducibility.

Amphetamines-and-adhd: first successful (using first 5 refrences)
caffeine: second successful (info-fetcher uses bash)
PFAS-gemma: successful with gemma