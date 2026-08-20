# 🧠 NotebookLM — Intelligent Research Assistant

A Production-Grade Grounded RAG System Powered by LangChain v1.0+

Transforming raw documents into structured insight through conversational, citation-grounded AI.  
*Last Updated: July 2026*

---

## 📌 Executive Summary

NotebookLM is a full-stack, retrieval-augmented research platform inspired by Google NotebookLM. It enables users to ingest heterogeneous source material, interrogate that material through natural-language conversation, and synthesize the results into polished, presentation-ready deliverables—all governed by a citation-first, human-supervised architecture.

The system showcases enterprise-grade patterns for LLM application engineering: semantic retrieval, multi-tool agent orchestration, human-in-the-loop governance, and durable session memory.

---

## 🌟 Core Capabilities

| Capability | Status | Description |
|---|---|---|
| **Grounded Conversational Q&A** | ✅ | Context-aware dialogue backed by semantic retrieval and inline citations |
| **Vector-Based Retrieval (RAG)** | ✅ | High-precision semantic search across all activated knowledge sources |
| **Live Web Discovery** | ✅ | Firecrawl-driven web search and content extraction |
| **Dynamic Source Management** | ✅ | Add, toggle, inspect, and remove sources in real time |
| **Studio Artifact Generation** | ✅ | Auto-generate summaries, slide decks, FAQs, quizzes, and infographics |
| **Human-in-the-Loop Governance** | ✅ | Approval checkpoints for source ingestion and web scraping |
| **Persistent Notes & Memory** | ✅ | Conversation continuity and saved research artifacts |

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                      │
│  ┌─────────────┬──────────────────┬──────────────────────┐  │
│  │   Sources   │      Chat        │       Studio         │  │
│  │  • Ingest   │ • Q&A Console    │ • Artifact Engine    │  │
│  │  • Toggle   │ • Citations      │ • Notes Console      │  │
│  │  • Inspect  │ • Approval UX    │ • Template Library   │  │
│  └─────────────┴──────────────────┴──────────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTP / REST
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                 FastAPI Application Layer (:4040)             │
│  ┌──────────────────────────────────────────────────────┐    │
│  │                  Route Handlers                      │    │
│  │ POST /api/chat              GET  /api/sources         │   │
│  │ POST /api/studio/generate   POST /api/sources         │   │
│  │ GET  /api/studio/artifacts  DELETE /api/sources/{id}  │   │
│  │ POST /api/notes             GET  /api/notes           │   │
│  └──────────────────────────────────────────────────────┘    │
│                               │                              │
│                 ┌─────────────┼─────────────┐                │
│                 ▼             ▼             ▼                │
│  ┌──────────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │   Chat Agent     │  │   Service   │  │   Source    │      │
│  │                  │  │   Layer     │  │   Store     │      │
│  │ • 8 Tool Suite   │  │ • Artifacts │  │ • Chunks    │      │
│  │ • RAG Retrieval  │  │ • Approval  │  │ • Embeddings│      │
│  │ • Session Memory │  │   Pipeline  │  │ • Search    │      │
│  │ • Middleware     │  │             │  │             │      │
│  └──────────────────┘  └─────────────┘  └─────────────┘      │
└─────────────┬──────────────────┬──────────────────┬───────────┘
              │                  │                  │
      ┌───────▼────┐    ┌────────▼────┐   ┌────────▼─────┐
      │   Google   │    │   Cohere    │   │  Firecrawl   │
      │   Gemini   │    │ Embeddings  │   │  Web Search  │
      │   (LLM)    │    │  (Vectors)  │   │  & Scraping  │
      └────────────┘    └─────────────┘   └──────────────┘

      ---

## 🧩 Technology Stack

| Layer | Technology | Role |
|---|---|---|
| **Client** | Vanilla HTML / CSS / JS | Zero-build, lightweight interface |
| **API Server** | FastAPI + Uvicorn | Asynchronous REST backend |
| **Orchestration** | LangChain v1.0+ | Agent, tool, and memory management |
| **Language Model** | Google Gemini Flash | Low-latency generative inference |
| **Embeddings** | Cohere Multilingual v3.0 | Semantic vector representation |
| **Vector Index** | InMemoryVectorStore | High-speed in-memory retrieval |
| **Web Retrieval** | Firecrawl | Search, crawl, and content extraction |
| **Package Management** | UV | Fast, reproducible Python environments |

---

## 🚀 Getting Started

### Prerequisites
* Python 3.11+
* UV package manager
* API credentials: Google Gemini, Cohere, Firecrawl

### Installation Steps

1. **Clone and install dependencies:**
   ```bash
   uv sync
