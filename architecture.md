# Architecture — Enterprise AI Knowledge Assistant

## Overview

This system uses **Retrieval-Augmented Generation (RAG)** to ground LLM responses in real documents. Instead of relying on the model's training data, every answer is fetched from your uploaded knowledge base.

## Pipeline

```
Documents (PDF / TXT / DOCX)
        │
        ▼
   [ingest.py]
   Text Splitting (RecursiveCharacterTextSplitter)
   chunk_size=500, overlap=100
        │
        ▼
   Sentence Transformer Embeddings
   (all-MiniLM-L6-v2 — runs locally, no API needed)
        │
        ▼
   FAISS Vector Index (saved to disk)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
At query time:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   User Query
        │
        ▼
   Embed query (same model)
        │
        ▼
   FAISS similarity search → Top 4 chunks
        │
        ▼
   LangChain RetrievalQA (stuff chain)
   Prompt: "Answer only from context. Cite source."
        │
        ▼
   LLM (OpenAI GPT-3.5 or Ollama Mistral)
        │
        ▼
   Answer + Source filenames → Streamlit UI
```

## Key Design Decisions

| Decision | Reason |
|---|---|
| FAISS over ChromaDB | No server needed; file-based; fast for small-medium corpora |
| `all-MiniLM-L6-v2` embeddings | Free, runs locally, strong semantic similarity |
| chunk_size=500, overlap=100 | Balances context richness vs. retrieval precision |
| `stuff` chain type | Simple and fast for short context windows |
| Ollama fallback | Enables fully offline/free usage with Mistral |

## Scalability Notes

- For 1,000+ documents, switch FAISS to **Pinecone** or **Weaviate**
- For multi-user production, wrap in a **FastAPI** backend and deploy on **AWS EC2** or **Azure App Service**
- Add **authentication** via Azure AD or Okta for enterprise deployment
