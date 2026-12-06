# AI-RAG-Chatbot

[![CI](https://github.com/AdarshVerma21/AI-RAG-Chatbot/actions/workflows/ci.yml/badge.svg)](https://github.com/AdarshVerma21/AI-RAG-Chatbot/actions/workflows/ci.yml)

Multi-user Retrieval-Augmented Generation (RAG) backend built with FastAPI, LangChain LCEL, ChromaDB, HuggingFace embeddings, and Groq LLM inference with JWT authentication and PDF source citations.

---

## Architecture

```mermaid
flowchart LR
  A["Client & JWT Auth (routers/auth.py)"] --> B["PDF Upload (routers/pdf.py)"]
  B --> C["PyPDF + Text Splitter (services/pdf_service.py)"]
  C --> D["HuggingFace Embeddings (all-MiniLM-L6-v2)"]
  D --> E["ChromaDB Vector Store (Per-User Collection)"]
  A --> F["Chat Query (routers/chat.py)"]
  F --> E
  E --> G["LCEL RAG Chain & Groq LLM (llama-3.3-70b-versatile)"]
  G --> H["Grounded Answer + Source Citations"]
```

---

## Tech Stack

- **API & Validation:** FastAPI (`fastapi==0.115.0`), Uvicorn (`uvicorn[standard]==0.30.6`), Pydantic (`pydantic==2.9.2`), `python-multipart==0.0.12`
- **RAG & LLM Orchestration:** LangChain (`langchain==0.3.7`, `langchain-community==0.3.5`), Groq (`langchain-groq==0.2.1`, `llama-3.3-70b-versatile`)
- **Embeddings & Vector Store:** HuggingFace (`langchain-huggingface==0.1.2`), SentenceTransformers (`sentence-transformers==3.2.1`, `all-MiniLM-L6-v2`), ChromaDB (`chromadb==0.5.20`, `langchain-chroma==0.1.4`)
- **Document Parsing:** PyPDF (`pypdf==5.1.0`)
- **Auth & Persistence:** SQLAlchemy (`SQLAlchemy==2.0.35`, SQLite), JWT (`python-jose[cryptography]==3.3.0`), Bcrypt (`passlib[bcrypt]==1.7.4`), `email-validator==2.2.0`
- **Runtime & Config:** Python 3.11.9 (`runtime.txt`), `python-dotenv==1.0.1`

---

## Quickstart

### 1. Clone & Install

```bash
git clone https://github.com/AdarshVerma21/AI-RAG-Chatbot.git
cd AI-RAG-Chatbot
pip install -r requirements.txt
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
JWT_SECRET_KEY=your_jwt_secret_key
```

### 3. Run the FastAPI Server

```bash
uvicorn main:app --reload
```

Open `http://localhost:8000/docs` for the interactive Swagger UI covering authentication (`routers/auth.py`), PDF upload (`routers/pdf.py`), and RAG chat (`routers/chat.py`).
