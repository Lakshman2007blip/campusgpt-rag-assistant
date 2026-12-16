# CampusGPT RAG Architecture

```mermaid
graph TD
    A["User Question"] --> B["Dify Workflow"]
    B --> C["Knowledge Retrieval"]
    D["University Documents"] --> E["Text Embeddings"]
    E --> F["Vector Knowledge Base"]
    F --> C
    C --> G["Retrieved Chunks"]
    G --> H["GPT LLM"]
    H --> I["Answer with Citations"]
    I --> J["User"]
