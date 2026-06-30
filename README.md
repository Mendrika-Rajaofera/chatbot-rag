# Chatbot RAG (French)

A Retrieval-Augmented Generation (RAG) chatbot built to learn modern generative AI tooling — Python, LangChain, vector search, and LLM orchestration — as part of my Master 2 BIHAR (Big Data & AI) studies.

> 🚧 **Status: Work in progress.** This project is being built incrementally as a hands-on learning exercise. Steps and components below will be checked off as they're completed.

## Goal

Build a conversational assistant that answers questions grounded in a custom set of documents (instead of relying purely on the LLM's training data), and use it as a practical way to learn:

- Retrieval-Augmented Generation (RAG) fundamentals
- LangChain for orchestration
- Vector databases (ChromaDB) and embeddings
- Building a simple web interface with Streamlit
- (Next) LangGraph for multi-agent workflows, and MCP (Model Context Protocol)

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Orchestration | LangChain |
| Vector store | ChromaDB |
| Embeddings | Sentence Transformers (local, runs on GPU) |
| LLM | Anthropic Claude API |
| Interface | Streamlit |

## Project Structure

```
chatbot-rag/
├── data/              # Source documents (PDF/TXT) to be indexed
├── vectorstore/        # Persisted ChromaDB vector store
├── app.py              # Streamlit web interface
├── rag.py              # Core RAG logic (retrieval + generation chain)
├── ingest.py            # Script to load, chunk, and index documents
└── requirements.txt     # Python dependencies
```

## Progress

- [x] Environment setup (Python venv, dependencies)
- [x] Python fundamentals refresher
- [ ] Document ingestion pipeline (`ingest.py`)
- [ ] Vector store indexing with ChromaDB
- [ ] RAG retrieval + generation chain (`rag.py`)
- [ ] Streamlit interface (`app.py`)
- [ ] LangGraph multi-agent extension
- [ ] MCP integration

## Background

I come from a fullstack web development background (Laravel/PHP, PostgreSQL), with experience building an ERP stock management module and a leave management system during two internships. This project is my entry point into generative AI engineering, building on that foundation.

## Author

**Rajaofera Mendrika Nomena Fifaliana**
Master 2 — Computer Science, BIHAR (Big Data & AI), IT University / ESTIA
[LinkedIn](#) · [Email](mailto:rajaofera.mendrika@gmail.com)
