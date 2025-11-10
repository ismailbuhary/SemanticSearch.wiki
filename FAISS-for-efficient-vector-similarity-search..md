## Purpose and Scope

This document describes the Facebook AI Similarity Search(FAISS) component of the semantic search system, which enables efficient similarity search across 1.3 million product embeddings. FAISS serves as the vector database layer, storing 384-diamentional product embeddings and preforms rapid nearest neighbour searches to retrieve relevant products based on semantic similarity.

## Overview

**FAISS **(Facebook similarity search is a library developed by Meta AI for efficient similarity search and clustering of dense vectors. In this semantics search system, FAISS indexs 1.3 millon product embeddings and enables sub-second retrival of the most semantically similar products to user query.

Role in the System : 
  1. **Vector Storage **: Maintains an optimized index of all 1.3M product embeddings in 384-demntional space.

  2. **Similarity Search** : Performs effcient nearest neighbor search using cosine similarity.

  3. **Top-K Retrieval **: Returns the K most similar product IDs for subsequent filtering and ranking.

The system uses cosine similarity to match query and product embeddings, enabling semantic understanding beyond keyword matching.

![FAISS](https://github.com/user-attachments/assets/d0087c03-352b-4877-893e-614e130d1d24)
