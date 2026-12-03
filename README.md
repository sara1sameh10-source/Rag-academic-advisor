# 🎓 RAG Academic Advisor

An AI-powered Arabic/English academic assistant built for the **Faculty of Computers and Artificial Intelligence (AI & CS Departments)** using **Retrieval-Augmented Generation (RAG)** to answer student questions grounded in official university PDF documents with page citations.

## 📌 Project Overview
University regulations, course prerequisites, credit hours, and study plans are distributed across multiple PDF files. **RAG Academic Advisor** retrieves the most relevant sections from official documents and generates accurate Arabic responses backed by document and page references—explicitly stating when information is unavailable rather than guessing.

### ✨ Core Features (MVP v1.0)
- **Arabic RTL Chat Interface:** Clean, responsive conversational UI supporting Arabic and English academic terminology.
- **Department-Based Retrieval:** Supports **Artificial Intelligence (AI)** and **Computer Science (CS)** departments alongside shared faculty documents.
- **Grounded Answers & Citations:** Every answer returns the supporting document name and page number.
- **Hallucination Control:** Refuses to invent regulations when retrieved evidence is insufficient.
- **Privacy-First:** No permanent chat history or user tracking in the MVP.

## 🏗️ System Architecture & Tech Stack
- **Frontend:** HTML5, CSS3 (RTL), Vanilla JavaScript (Fetch API)
- **Backend:** Python 3.10+, FastAPI, Uvicorn
- **Database & Vector Search:** PostgreSQL + `pgvector` + SQLAlchemy
- **PDF & AI Pipeline:** PyMuPDF (`fitz`), Multilingual Sentence Transformers, Gemini / OpenAI API
- **Deployment & Version Control:** Docker, Git & GitHub

## 📂 Repository Structure
    Rag-academic-advisor/
    ├── backend/
    │   ├── main.py              # FastAPI app initialization & CORS
    │   ├── database.py          # PostgreSQL + pgvector connection
    │   ├── models.py            # SQLAlchemy models
    │   ├── schemas.py           # Pydantic request/response schemas
    │   ├── chat.py              # POST /chat & GET /health endpoints
    │   ├── rag.py               # Vector search & LLM prompt orchestration
    │   ├── ingestion.py         # Offline script to extract, chunk & embed PDFs
    │   ├── requirements.txt     # Python dependencies
    │   └── .env.example         # Environment variables template
    ├── frontend/
    │   ├── index.html           # Main Arabic RTL chat page
    │   ├── style.css            # Responsive RTL styling
    │   └── app.js               # Department selector & Fetch API integration
    ├── data/
    │   └── pdfs/                # Official AI, CS & shared faculty PDF documents
    ├── docs/                    # Software architecture, SRS, UML diagrams & final documentation
    ├── docker-compose.yml       # PostgreSQL (pgvector) + Backend container setup
    └── README.md

## 🚀 How to Run the Project
1. **Start Database:** Run PostgreSQL with `pgvector` enabled (`docker-compose up -d`).
2. **Setup Backend:**
   - `cd backend`
   - `python -m venv venv`
   - `pip install -r requirements.txt`
   - Copy `.env.example` to `.env` and add `DATABASE_URL` and `LLM_API_KEY`.
3. **Ingest PDFs:** Put official PDFs in `data/pdfs/` and run `python ingestion.py`.
4. **Run Server:** `uvicorn main:app --reload` (API runs on `http://127.0.0.1:8000`).
5. **Run Frontend:** Open `frontend/index.html` in your browser, select **AI** or **CS**, and ask your question.

## 👥 Team & Responsibilities
- **Member 1 (Frontend Developer):** Arabic RTL Chat UI, Department Selector & Fetch API Integration
- **Member 2 (Backend Developer):** FastAPI Setup, Validation & `/chat` + `/health` Endpoints
- **Member 3 (Database Developer):** ERD, PostgreSQL, `pgvector` & SQLAlchemy Models
- **Member 4 (RAG Engineer):** PDF Extraction (`PyMuPDF`), Chunking, Embeddings & Semantic Retrieval
- **Member 5 (LLM Engineer):** System Prompt Engineering, Arabic Generation & Source Attribution
- **Member 6 (Integration & Testing):** API Contracts, End-to-End Testing, Docker & Documentation
