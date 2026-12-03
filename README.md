# RAG Academic Advisor

An AI-powered web application that helps university students find accurate academic information in **Arabic** and **English** using **Retrieval-Augmented Generation (RAG)** grounded in official PDF documents uploaded by an Admin, with source citations (document name and page number).

## Overview
Academic regulations, course prerequisites, credit hours, and study plans are spread across multiple PDF files. **RAG Academic Advisor** retrieves relevant sections from official documents and generates grounded answers—explicitly stating when information is unavailable rather than guessing.

## Key Features
- **Bilingual Q&A:** Supports questions and answers in Arabic and English.
- **Grounded Answers & Citations:** Provides document name, page number, and supporting context for answers.
- **Role-Based Access (RBAC):**
  - **Student:** Register, log in/out, submit academic questions, view answers with sources, and maintain temporary session context.
  - **Admin:** Log in, upload, view, replace, and delete PDF documents, and track processing status (`processing`, `ready`, `failed`).
- **Privacy-First Session Context:** Conversation history is not stored permanently; active session context is kept temporarily in memory.

## System Architecture
Layered client-server architecture with a modular backend exposing a REST API:
- **Presentation Layer:** Student / Admin Web UI in the browser.
- **Application Layer:** Application API, Authentication & RBAC, Document Management, PDF Ingestion Pipeline, RAG Question Answering, Semantic Retriever, and Session Context Manager.
- **Data Layer:** PostgreSQL with `pgvector` (Metadata Store + Vector Index) and File Storage (original PDF files).
- **External AI Services (HTTPS):** Bilingual Embedding Model and LLM Answer Generation.

## Tech Stack
- **Frontend:** React / HTML, CSS, JavaScript
- **Backend:** Python + FastAPI
- **Database & Vector Search:** PostgreSQL + `pgvector`
- **Containerization:** Docker
- **AI Services:** Cloud Bilingual Embedding API & LLM API

## Project Structure
text
Rag-academic-advisor/
├── docs/
│   ├── architecture/
│   └── analysis-design/
├── backend/
├── frontend/
└── README.md


## Team & Deliverables
- **Architecture & Diagrams (`KAN-14`, `KAN-15`, `KAN-16`):** Architecture Overview, Component Diagram, Deployment Diagram — *Sara Sameh*
- **Requirements & State Machine (`KAN-7`, `KAN-8`):** SRS & Document State Machine — *Warda Gamal*
- **Data & Scope (`KAN-4`, `KAN-5`, `KAN-6`):** Project Overview, Initial Entities, ERD & Schema — *Khaled Assem*
- **Use Cases & Sequence (`KAN-9`, `KAN-10`, `KAN-11`):** Actors, Use Case Specifications, Use Case & Sequence Diagrams — *Noorr Harbii*
- **Activity Diagrams (`KAN-12`):** Activity Diagrams — *Yara Talat*
- **Class Diagram (`KAN-13`):** Class Diagram — *Omar Mohamed*
- **Final Documentation & Consistency Review (`KAN-17`):** Final Documentation & Consistency Review — *Project Team*
