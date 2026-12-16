# CampusGPT RAG Architecture

```mermaid
flowchart TD
    A[User asks a question] --> B[Dify Workflow]
    B --> C[Knowledge Retrieval]
    D[University Documents] --> E[Text Embeddings]
    E --> F[Vector Knowledge Base]
    F --> C
    C --> G[Retrieved Document Chunks]
    G --> H[LLM - GPT]
    H --> I[Answer with Source Citations]
    I --> J[User]
