# Mini RAG – PDF Question Answering (in progress)

A small Retrieval-Augmented Generation app I'm building to learn how RAG works end to end.

## Status
🚧 Early development. Code is not yet committed.

## Planned features
- Upload a PDF and extract its text
- Split text into chunks and embed them into a FAISS index
- Retrieve the most relevant chunks for a question
- Generate an answer with an LLM, grounded in those chunks
- Simple Streamlit interface

## Tech stack
Python, Streamlit, LangChain, FAISS, an LLM API

## Background
Before building this, I studied the ingestion and chunking pipeline of
[RAGFlow](https://github.com/infiniflow/ragflow) (open source, by InfiniFlow).
