# Retrieval-Augmented Generation (RAG) Pipeline — Step-by-Step Implementation

This repository documents a practical, end-to-end implementation of a Retrieval-Augmented Generation (RAG) system. It covers the full workflow: from understanding RAG fundamentals to building a working pipeline using ChromaDB as the vector store.

---

## Overview

The purpose of this project is to understand and implement the essential components of a traditional RAG system.
This repository includes code and notes for:

* Core concepts behind RAG
* Document ingestion and parsing
* Generating vector embeddings
* Working with vector databases
* Building a functional RAG pipeline using ChromaDB
* Initial experimentation with LCEL (LangChain Expression Language)

This project will continue to expand as additional sections are completed.

---

## Features

* Data ingestion and cleaning
* Document parsing and chunking
* Vector embedding generation
* Comparison of vector stores and hands-on ChromaDB usage
* Semantic similarity search
* Traditional RAG workflow: retrieval, augmentation, and generation
* Modular layout for clarity and extensibility

---

## Project Structure

```
rag-pipeline/
 ├── data/                 # Raw and processed documents
 ├── ingestion/            # Parsing, chunking, cleaning
 ├── embeddings/           # Embedding generation scripts
 ├── vector_store/         # ChromaDB setup and operations
 ├── rag_pipeline/         # Traditional RAG workflow
 ├── notebooks/            # Exploratory work
 └── README.md
```

(If your structure differs, tell me and I’ll adjust this section.)

---

## How It Works

1. Data ingestion
   Load and preprocess documents, including cleaning and chunking.

2. Embedding generation
   Convert text chunks into dense vector embeddings.

3. Store embeddings in ChromaDB
   Create collections, upsert vectors, and attach metadata.

4. Similarity search
   Retrieve semantically relevant chunks based on vector distance.

5. Query augmentation
   Combine retrieved context with the user query.

6. Response generation
   Pass the augmented input to an LLM to produce grounded answers.

---

## Tech Stack

* Python
* ChromaDB
* LangChain / LCEL (initial usage)
* Embedding models (e.g., Sentence Transformers or OpenAI models)

---

## Status

This repository reflects the current progress through the course.
More features, including LCEL pipelines and evaluation methods, will be added as the project continues.

---
