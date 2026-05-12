# Enterprise AI Knowledge Assistant (RAG)

An AI-powered knowledge assistant that answers IT and operational queries using internal documentation — built with Retrieval-Augmented Generation (RAG), LangChain, and FAISS.

---

## Demo

> **User:** "How do I reset a user password in the Active Directory?"  
> **Assistant:** "To reset a password in Active Directory, navigate to ADUC → find the user → right-click → Reset Password. Ensure the user is notified and prompt them to change it on next login. [Source: IT_SOP_v2.pdf, Page 4]"

---

## Features

- Upload internal documents (PDF, TXT, DOCX) as your knowledge base
- Semantic search using FAISS vector store
- Accurate, cited answers grounded in your documents (no hallucination)
- Reduces repetitive L1 IT support queries via self-service
- Simple Streamlit UI for end-users

---

## Architecture

```
User Query
    │
    ▼
Embedding Model (sentence-transformers)
    │
    ▼
FAISS Vector Store ──► Retrieve Top-K Chunks
    │
    ▼
LangChain QA Chain + LLM (OpenAI / Ollama)
    │
    ▼
Answer + Source Citation
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Language | Python 3.10+ |
| RAG Framework | LangChain |
| Vector Store | FAISS |
| Embeddings | sentence-transformers (`all-MiniLM-L6-v2`) |
| LLM | OpenAI GPT-3.5 / Ollama (local) |
| UI | Streamlit |
| Document Loaders | PyMuPDF, python-docx |

---

## Project Structure

```
enterprise-ai-knowledge-assistant/
├── src/
│   ├── ingest.py          # Load and chunk documents into FAISS
│   ├── retriever.py       # Semantic search logic
│   ├── qa_chain.py        # LangChain QA pipeline
│   └── app.py             # Streamlit UI
├── data/
│   └── sample_docs/       # Place your PDF/TXT/DOCX files here
├── docs/
│   └── architecture.md    # Detailed design notes
├── requirements.txt
├── .env.example
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/enterprise-ai-knowledge-assistant.git
cd enterprise-ai-knowledge-assistant
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

```bash
cp .env.example .env
# Edit .env and add your OpenAI API key (or configure Ollama for local use)
```

### 4. Add your documents

Place your PDF, TXT, or DOCX files inside `data/sample_docs/`.

### 5. Ingest documents into the vector store

```bash
python src/ingest.py
```

### 6. Run the app

```bash
streamlit run src/app.py
```

Open your browser at `http://localhost:8501`

---

## Running Locally Without OpenAI (Free)

You can run this entirely offline using [Ollama](https://ollama.ai):

```bash
ollama pull mistral
```

Then in `.env`, set:
```
USE_OLLAMA=true
OLLAMA_MODEL=mistral
```

---

## Use Cases

- IT helpdesk self-service portal
- HR policy Q&A bot
- Onboarding assistant for new employees
- Compliance and SOP document search

---

## Author

**Navinkarthik**  
BCA – Artificial Intelligence & Data Science, Dr. MGR University  
[LinkedIn](https://linkedin.com/in/navinkarthik55) · [Email](mailto:navinkarthik55@gmail.com)

---

## License

MIT License — free to use and modify.
