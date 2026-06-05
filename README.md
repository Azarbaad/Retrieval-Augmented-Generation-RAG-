# Retrieval-Augmented-Generation-RAG

# 📄 RAG from Scratch

A minimal **Retrieval Augmented Generation (RAG)** pipeline built in Python — no LangChain, no abstractions. Every step is written from scratch so you understand exactly what is happening under the hood.

Built as a learning project to understand how modern AI assistants ground their answers in real documents.

---

## 🧠 What is RAG?

RAG is a technique that gives an LLM access to external knowledge without retraining it. Instead of relying on what the model already knows, you:

1. **Retrieve** the most relevant pieces of a document
2. **Inject** them into the prompt as context
3. **Generate** an answer grounded in that context

This prevents hallucination and keeps answers traceable back to a source.

---

## 🗂️ Project Structure

```
rag-from-scratch/
├── rag_from_scratch.ipynb   # Main notebook — run this in Google Colab
├── requirements.txt          # All dependencies
└── README.md                 # This file
```

---

## ⚙️ Pipeline Overview

```
PDF file
   ↓
Extract text (PyMuPDF)
   ↓
Split into overlapping chunks
   ↓
Embed chunks → vectors (sentence-transformers)
   ↓
Store in FAISS vector index
   ↓
User asks a question
   ↓
Embed question → vector (same model)
   ↓
Find top-k similar chunks (L2 distance)
   ↓
Inject chunks into LLM prompt
   ↓
Generate grounded answer (OpenAI GPT-3.5)
```

---

## 🛠️ Tech Stack

| Component | Library | Purpose |
|---|---|---|
| PDF parsing | `pymupdf` | Extract text from PDF pages |
| Embedding model | `sentence-transformers` (all-MiniLM-L6-v2) | Convert text to vectors |
| Vector search | `faiss-cpu` | Store and search embeddings by similarity |
| LLM | OpenAI `gpt-3.5-turbo` | Generate answers from retrieved context |
| UI | `ipywidgets` | Interactive Q&A interface inside Colab |
| Math | `numpy` | Array operations for vector handling |

---

## 🚀 How to Run

### 1. Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

### 2. Set your OpenAI API key

In Colab, click the 🔑 key icon in the left sidebar and add a secret:

```
Name:  OPENAI_API_KEY
Value: your-key-here
```

### 3. Run cells top to bottom

Each cell is one step of the pipeline. Run them in order.

### 4. Upload your PDF

When prompted, click the upload button and select any PDF — a research paper, report, or article works well.

### 5. Ask questions

Use the interactive Q&A widget at the bottom of the notebook to ask questions about your document.

---

## 📦 Install Dependencies

```bash
pip install pymupdf sentence-transformers faiss-cpu openai transformers accelerate numpy ipywidgets
```

Or in Colab:

```python
!pip install pymupdf sentence-transformers faiss-cpu openai transformers accelerate
```

---

## 🔑 API Key Safety

This project reads the OpenAI key from Colab Secrets — it is **never hardcoded** in the notebook. Before pushing to GitHub, always verify:

```python
with open("rag_from_scratch.ipynb") as f:
    content = f.read()

if "sk-" in content:
    print("⚠️  WARNING: API key found — do not push")
else:
    print("✅ Safe to push")
```

---

## 💡 Key Concepts Demonstrated

**Chunking with overlap** — Text is split into fixed-size word windows with a small overlap between consecutive chunks. Overlap ensures that sentences spanning a chunk boundary are not lost.

**Semantic embeddings** — Each chunk is converted to a 384-dimension vector using a pre-trained transformer model. Texts with similar meaning produce similar vectors regardless of exact wording.

**Vector similarity search** — FAISS finds the k nearest chunk vectors to the query vector using L2 (Euclidean) distance. Lower distance means higher relevance.

**Context injection** — Retrieved chunks are injected into the LLM prompt with an explicit instruction to answer only from the provided context, which prevents hallucination.

**Source traceability** — Every answer is returned alongside the source chunks and their similarity scores, so you can verify where the answer came from.

---

## 🔄 What I Learned

- The difference between keyword search and semantic (meaning-based) search
- Why the same embedding model must be used for both chunks and queries
- How FAISS organises vectors and performs nearest-neighbour search
- How prompt design controls LLM behaviour — specifically how "answer only from context" suppresses hallucination
- API key security practices for public repositories

---

## 🗺️ What's Next

Possible extensions to this project:

- [ ] Add metadata filtering (e.g. search only within a specific page range)
- [ ] Add a re-ranking step to improve retrieval precision
- [ ] Support multiple PDFs simultaneously
- [ ] Replace FAISS with a persistent vector database like ChromaDB
- [ ] Build a Gradio or Streamlit web interface
- [ ] Swap GPT-3.5 for an open-source LLM via Ollama

---

## 👤 Author

Built by Azarbaad — Data Analyst & aspiring AI Agent Engineer based in Berlin.

Learning by building. This project is part of a series exploring AI agent architecture from the ground up.

---

## 📄 License

MIT — free to use, modify, and build on.
