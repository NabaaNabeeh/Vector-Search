# Vector Search — ML Concepts

- **Task:** embed documents, store vectors, run semantic search
- **Embedding model:** all-MiniLM-L6-v2 (sentence-transformers), CPU only
- **Vector store:** ChromaDB
- **Docs:** 10 short ML/AI concept files (~250-320 words each)
- **Chunking:** by paragraph, grouped up to ~120 words per chunk
- **Good queries:** LoRA, gradient descent, precision/recall, attention — all correct
- **Wrong query:** "What is overfitting?" returned an underfitting chunk — near-mirrored sentence structure confused the embeddings
- **Files:** notebook, `docs/` (10 text files), `chroma_db/` (stored vectors)
- **Run:** open notebook → run cells in order → use `search("your question")`
