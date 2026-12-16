CampusGPT Architecture

Overview

CampusGPT uses a Retrieval-Augmented Generation (RAG) architecture to answer questions using a collection of university knowledge documents.

Architecture Flow

1. User submits a question through the chatbot.
2. Dify sends the question to the Knowledge Retrieval node.
3. The knowledge base searches for relevant document chunks using vector retrieval.
4. Retrieved chunks are passed to the LLM as context.
5. The LLM generates an answer grounded in the retrieved information.
6. The chatbot displays the answer with source citations.

Components

- User Interface: Dify Chat Application
- Orchestration: Dify Workflow
- Knowledge Base: Three fictional university sample documents
- Embedding Model: OpenAI text-embedding-3-small
- Retrieval: Vector Search
- Language Model: GPT model
- Output: Context-grounded answers with citations

Design Principle

The assistant should prioritize retrieved knowledge and acknowledge when requested information is unavailable rather than inventing university policies.

Note

This architecture describes an educational demonstration project, not a production university system.
