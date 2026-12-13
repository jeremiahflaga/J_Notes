---
v-1.0.0: 2026-12-09 | 
---

# CHAPTER 7: Efficiently Adding Knowledge with RAG


## Augmenting with Documentation Chunks


## Getting into Search Engines, Retrieval, and RAG

The strategy I just outlined is known by a popular piece of jargon: **retrieval-augmented generation**, or **RAG** for short. This refers to some form of search technology that we use to **retrieve** information with which to **augment** our prompt. This, in turn, allows the LLM to **generate** an appropriate response.


## Searching with Meaning: Keywords Versus Semantics

RAG system or RAG pipeline

#### Heads Up: RAG Is a Vague Term

- Some define RAG more generally -> they’d count PACKing as a RAG technique

- there are others who define RAG more narrowly than I do. They use RAG to refer to knowledge-based prompt augmentation only when the search engine technology runs on a particular idea known as **embedding similarity**.


two different general approaches for search:

1. **keyword search** (also known as **lexical search** or **term search**)
2. **semantic search** (also known as **neural search**)

3. **hybrid search**


## Using Embedding-Similarity Search

embedding models

embedding vectors

#### Dive Deeper: Embedding Models

- Note that although embedding models and LLMs are both products of machine learning and share certain similarities, they’re not the same.


## Building a Starter Search Engine

Pinecone

### Set Up a Pinecone Account and Index

### Chunk and Insert Our Data

### Inspect the Relevance Quality


## Implementing a RAG Chatbot

### Choosing the Right Top-K