# Dynamic Topological RAG Execution Graph Engine

An enterprise-grade, DAG-based runtime environment engineered to orchestrate Retrieval-Augmented Generation (RAG) pipelines, semantic token segmentation, and high-dimensional vector data streams.

## Core Architectural Concepts
Instead of executing steps sequentially, this engine treats individual tasks as specialized functional blocks inside a Directed Acyclic Graph (DAG). 

The engine evaluates dependencies, performs a topological sorting pass to compute an error-free execution tree, and steps through tasks asynchronously while piping state forward.

## Visual Pipeline Execution Trace
- **DocumentLoader:** Ingests unformatted operational source parameters into localized state blocks.
- **TextSplitter:** Implements slicing frameworks with token window constraints.
- **VectorEmbedder:** Projects discrete token indices onto hyper-dimensional coordinate systems.
- **VectorRetriever:** Runs programmatic vector-space math using Cosine Similarity models.
- **LLMGenerator:** Combines contexts into final structured output matrices.

## Setup
```bash
npm install