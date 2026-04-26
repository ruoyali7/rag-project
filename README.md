# 🧠 RAG-Based Knowledge Assistant

A Retrieval-Augmented Generation (RAG) system that answers user questions based on a custom knowledge base using semantic search and reranking.

---

## 🚀 Overview

This project implements a full RAG pipeline:

1. **Document Processing** → Split documents into chunks
2. **Embedding** → Convert text into vector representations
3. **Retrieval (ChromaDB)** → Find top-k relevant chunks
4. **Reranking (Cross-Encoder)** → Improve relevance scoring
5. **Generation (LLM)** → Generate grounded answers from retrieved context

The system ensures responses are **accurate, context-aware, and minimizes hallucination** by constraining the model to retrieved knowledge.

---

## 🏗️ Tech Stack

| Component       | Technology                             |
| --------------- | -------------------------------------- |
| Language        | Python                                 |
| Vector Database | ChromaDB                               |
| Embeddings      | Sentence Transformers                  |
| Reranker        | Cross-Encoder (HuggingFace)            |
| LLM             | Google Gemini                          |
| Environment     | uv (Python package manager)            |
| Notebook        | Jupyter                                |

---

## ⚙️ Architecture

```
User Query
   ↓
Embedding Model
   ↓
Vector Search (ChromaDB)
   ↓
Top-K Chunks
   ↓
Cross-Encoder Reranking
   ↓
Top-N Relevant Context
   ↓
LLM (Gemini)
   ↓
Final Answer
```

---

## 📦 Installation

### 1. Install dependencies

Make sure you have:

* uv: [https://docs.astral.sh/uv/getting-started/installation/](https://docs.astral.sh/uv/getting-started/installation/)
* Jupyter: [https://jupyter.org/install](https://jupyter.org/install)

---

### 2. Set up environment variables

Create a `.env` file in the project root:

```
GOOGLE_API_KEY=your_gemini_api_key
```

---

### 3. Install Python packages

```
uv add sentence_transformers chromadb google-genai python-dotenv openai
```

---

## ▶️ Run the Project

Launch Jupyter Notebook:

```
uv run --with jupyter jupyter lab
```

Then open and run:

```
main.ipynb
```

---

## 💡 Key Features

* 🔍 Semantic search using vector similarity (cosine similarity)
* 🧠 Cross-encoder reranking for higher precision
* 🔗 Grounded generation (answers based only on retrieved context)
* 🔄 Pluggable LLM backend (Gemini)
* ⚡ Modular pipeline design

---

## 🧪 Example Workflow

```python
query = A question related to the context
chunks = retrieve(query)
reranked_chunks = rerank(query, chunks)
answer = generate(query, reranked_chunks)

print(answer)
```

---

## 📁 Project Structure

```
.
├── main.ipynb          # Main pipeline notebook
├── doc.md              # Source knowledge base
├── .env                # API keys (ignored)
├── pyproject.toml      # Dependencies
├── README.md
```

---

## 🧠 What I Learned

* How RAG pipelines work end-to-end
* Difference between bi-encoder (retrieval) and cross-encoder (reranking)
* How to integrate LLM APIs into real systems
* Trade-offs between speed, cost, and accuracy


