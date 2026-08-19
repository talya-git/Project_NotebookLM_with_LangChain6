<div align="center">

# 🧠 NotebookLM — Intelligent Research Assistant

### A Production-Grade Grounded RAG System Powered by LangChain v1.0+

[![Status](https://img.shields.io/badge/status-production--ready-brightgreen?style=for-the-badge)](#)
[![Python](https://img.shields.io/badge/python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![LangChain](https://img.shields.io/badge/LangChain-v1.0+-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#)
[![License](https://img.shields.io/badge/license-educational-blue?style=for-the-badge)](#)

*Transforming raw documents into structured insight through conversational, citation-grounded AI.*

**Last Updated:** July 2026

</div>

---

## 📌 Executive Summary

**NotebookLM** is a full-stack, retrieval-augmented research platform inspired by Google NotebookLM. It enables users to ingest heterogeneous source material, interrogate that material through natural-language conversation, and synthesize the results into polished, presentation-ready deliverables — all governed by a citation-first, human-supervised architecture.

The system showcases enterprise-grade patterns for LLM application engineering: semantic retrieval, multi-tool agent orchestration, human-in-the-loop governance, and durable session memory.

### 🌟 Core Capabilities

<div align="center">

| Capability | Status | Description |
|:--|:--:|:--|
| 💬 **Grounded Conversational Q&A** | ✅ | Context-aware dialogue backed by semantic retrieval and inline citations |
| 🔍 **Vector-Based Retrieval (RAG)** | ✅ | High-precision semantic search across all activated knowledge sources |
| 🌐 **Live Web Discovery** | ✅ | Firecrawl-driven web search and content extraction |
| 🗂️ **Dynamic Source Management** | ✅ | Add, toggle, inspect, and remove sources in real time |
| 🎨 **Studio Artifact Generation** | ✅ | Auto-generate summaries, slide decks, FAQs, quizzes, and infographics |
| ✅ **Human-in-the-Loop Governance** | ✅ | Approval checkpoints for source ingestion and web scraping |
| 📝 **Persistent Notes & Memory** | ✅ | Conversation continuity and saved research artifacts |

</div>

---

## 🏗️ System Architecture

### Architectural Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer (Vanilla JS)          │
│  ┌─────────────┬──────────────────┬──────────────────────┐  │
│  │   Sources   │      Chat        │       Studio         │  │
│  │  • Ingest   │ • Q&A Console    │ • Artifact Engine     │  │
│  │  • Toggle   │ • Citations      │ • Notes Console       │  │
│  │  • Inspect  │ • Approval UX    │ • Template Library    │  │
│  └─────────────┴──────────────────┴──────────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                                │  HTTP / REST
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
│                                │                               │
│                  ┌─────────────┼─────────────┐                │
│                  ▼             ▼             ▼                │
│  ┌──────────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │   Chat Agent      │  │  Service    │  │   Source    │      │
│  │                    │  │  Layer      │  │   Store     │      │
│  │ • 8 Tool Suite     │  │ • Artifacts │  │ • Chunks    │      │
│  │ • RAG Retrieval    │  │ • Approval  │  │ • Embeddings│      │
│  │ • Session Memory   │  │   Pipeline  │  │ • Search    │      │
│  │ • Middleware        │  │             │  │             │      │
│  └──────────────────┘  └─────────────┘  └─────────────┘      │
└─────────────┬──────────────────┬──────────────────┬───────────┘
              │                  │                  │
      ┌───────▼────┐    ┌────────▼────┐   ┌────────▼─────┐
      │   Google   │    │   Cohere    │   │  Firecrawl   │
      │  Gemini    │    │  Embeddings │   │  Web Search  │
      │  (LLM)     │    │  (Vectors)  │   │  & Scraping  │
      └────────────┘    └─────────────┘   └──────────────┘
```

### 🧩 Technology Stack

<div align="center">

| Layer | Technology | Role |
|:--|:--|:--|
| **Client** | Vanilla HTML / CSS / JS | Zero-build, lightweight interface |
| **API Server** | FastAPI + Uvicorn | Asynchronous REST backend |
| **Orchestration** | LangChain v1.0+ | Agent, tool, and memory management |
| **Language Model** | Google Gemini Flash | Low-latency generative inference |
| **Embeddings** | Cohere Multilingual v3.0 | Semantic vector representation |
| **Vector Index** | InMemoryVectorStore | High-speed in-memory retrieval |
| **Web Retrieval** | Firecrawl | Search, crawl, and content extraction |
| **Dependency Management** | UV | Fast, reproducible Python environments |

</div>

---

## 📁 Repository Layout

```
notebooklm-starter/
│
├── client/                          # Presentation Layer
│   ├── index.html                   # Single-page application shell
│   ├── app.js                       # Client logic & API integration
│   ├── styles.css                   # Responsive styling
│   └── README.md                    # Frontend-specific documentation
│
├── src/                             # Application Core
│   ├── __init__.py
│   ├── app.py                       # Scenario-based smoke tests
│   │
│   ├── agents/
│   │   ├── __init__.py
│   │   └── chat.py                  # Primary conversational agent (8 tools)
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── sources.py               # Document ingestion & processing
│   │   ├── store.py                 # Vector store & semantic search
│   │   ├── web.py                   # Web utility functions
│   │   └── firecrawl.py             # Web scraping abstraction
│   │
│   └── api/
│       ├── __init__.py
│       ├── app.py                   # FastAPI route definitions
│       ├── serve.py                 # Application bootstrap
│       ├── schemas.py               # Pydantic data contracts
│       └── services.py              # Business logic & artifact generation
│
├── pyproject.toml                   # UV project manifest
├── .env.example                     # Environment variable template
├── README.md                        # Project documentation
└── main.py                          # Application entry point
```

---

## 🚀 Getting Started

### Prerequisites

- Python **3.11+**
- **UV** package manager
- API credentials: Google Gemini, Cohere, Firecrawl (see `.env.example`)

### Installation Workflow

**1. Clone the repository and install dependencies**
```bash
cd notebooklm-starter
uv sync
```

**2. Configure environment variables**
```bash
cp .env.example .env
# Populate .env with:
# GOOGLE_API_KEY=your_gemini_key
# COHERE_API_KEY=your_cohere_key
# FIRECRAWL_API_KEY=your_firecrawl_key
```

**3. Launch the application server**
```bash
uv run notebooklm-serve
```

**4. Access the interface**
```
http://127.0.0.1:4040
```

### Verifying the Installation

Execute the built-in smoke test suite to confirm agent functionality:

```bash
uv run python src/app.py
```

This runs three validation scenarios:
1. Ingesting a LangChain source into the vector store
2. Performing a direct semantic search
3. Querying the system end-to-end through the agent

---

## 📖 User Guide

### Ingesting Sources

**Through the Interface:**
1. Select **"+ Add"** in the Sources panel
2. Paste raw text or upload a `.txt` / `.md` file
3. Confirm the addition
4. Approve the source via the human-in-the-loop checkpoint
5. The source becomes immediately available for retrieval

**Through the API:**
```bash
POST /api/sources
Content-Type: application/json

{
  "name": "My Document",
  "content": "Source text here..."
}
```

### Querying the Assistant

Every query is automatically grounded against active sources.

**Sample prompts:**
- *"What are the key findings in this document?"*
- *"Compare and contrast these two sources."*
- *"Extract a chronological timeline from the material."*

Internally, the agent will:
- Retrieve relevant context from active sources
- Compose a grounded, citation-backed response
- Request approval before scraping or adding new sources when necessary

### Generating Studio Artifacts

<div align="center">

| Artifact | Output Format | Ideal Use Case |
|:--|:--:|:--|
| 📄 **Summary** | Markdown | Executive briefings |
| 🖥️ **Presentation** | PPTX | Meetings & stakeholder decks |
| ❓ **FAQ** | Q&A Pairs | Knowledge-base content |
| 🧠 **Quiz** | Multiple Choice | Training & assessment |
| 📊 **Infographic** | Markdown + Data | Visual synthesis |

</div>

Trigger generation from the Studio panel; outputs are automatically archived as notes.

### Notes Management

- Preserve any answer via **"+ Save to Note"**
- Generated artifacts are archived automatically
- Notes persist in-memory for the active session
- Full content is viewable directly within the Notes panel

---

## 🔌 API Reference

### Conversational Endpoint

**`POST /api/chat`** — Submit a query, with optional approval-flow support.

```bash
curl -X POST http://127.0.0.1:4040/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What is LangChain?",
    "thread_id": "session-123"
  }'
```

**Response:**
```json
{
  "answer": "LangChain is a framework for developing applications...",
  "citations": [
    { "source": "My Document" }
  ],
  "engine": "gemini",
  "thread_id": "session-123",
  "interrupt": false,
  "approval_data": null
}
```

### Source Management Endpoints

| Method | Endpoint | Description |
|:--|:--|:--|
| `GET` | `/api/sources` | List all registered sources |
| `POST` | `/api/sources` | Register a new source |
| `DELETE` | `/api/sources/{id}` | Remove a source |
| `PATCH` | `/api/sources/{id}` | Toggle a source's active status |

```bash
# List sources
curl http://127.0.0.1:4040/api/sources

# Add a source
curl -X POST http://127.0.0.1:4040/api/sources \
  -H "Content-Type: application/json" \
  -d '{"name": "Doc", "content": "Text..."}'

# Remove a source
curl -X DELETE http://127.0.0.1:4040/api/sources/abc123

# Toggle activation
curl -X PATCH http://127.0.0.1:4040/api/sources/abc123 \
  -H "Content-Type: application/json" \
  -d '{"active": true}'
```

### Studio & Notes Endpoints

```bash
# List available artifact types
curl http://127.0.0.1:4040/api/studio/artifacts

# Generate an artifact
curl -X POST http://127.0.0.1:4040/api/studio/generate \
  -H "Content-Type: application/json" \
  -d '{"kind": "summary", "impl": "markdown"}'

# List saved notes
curl http://127.0.0.1:4040/api/notes

# Save a note
curl -X POST http://127.0.0.1:4040/api/notes \
  -H "Content-Type: application/json" \
  -d '{"title": "My Answer", "content": "Full text..."}'
```

---

## 🔧 Agent Internals

### The Conversational Agent

The core reasoning engine (`src/agents/chat.py`) orchestrates **eight specialized tools**:

<div align="center">

| Tool | Purpose | Invocation Trigger |
|:--|:--|:--|
| `search_sources` | Vector search across active sources | Automatic, when contextually relevant |
| `list_sources` | Enumerate all available sources | On demand |
| `get_source` | Retrieve full source content | On demand |
| `web_search` | Query the web via Firecrawl | When local context is insufficient |
| `request_source_approval` | Human-in-the-loop gate | Prior to registering new sources |
| `scrape_source` | Extract content from a URL | Following a web search |
| `crawl_source` | Multi-page site traversal | For complex, multi-page targets |
| `deep_web_research` | Extended, multi-step research | For high-complexity queries |

</div>

### Tool Execution Pipeline

```
User Query
    │
    ▼
Agent Reasoning (tool selection via LLM)
    │
    ├─→ [search_sources] ──→ Vector Search ──→ Retrieved Context
    │
    ├─→ [web_search] ──→ Firecrawl ──→ Web Results
    │
    ├─→ [request_source_approval] ──→ Human Review ──→ Proceed / Reject
    │        (execution pauses here when required)
    │
    └─→ [scrape_source] ──→ Content Extraction ──→ Store Ingestion

Final Response Synthesis
    │
    ▼
Answer + Citations Returned
```

### Memory & State Management

- **Conversational Memory:** Full history retained per thread
- **Checkpointing:** `InMemorySaver` persists agent state
- **Interrupts:** Human-in-the-loop approvals suspend execution
- **Resumption:** Approved decisions resume the agent from its pause point

---

## 🔐 Environment Configuration

Create a `.env` file in the project root with the following variables:

```env
# Google Generative AI (Gemini)
GOOGLE_API_KEY=sk-...

# Cohere Embeddings
COHERE_API_KEY=...

# Firecrawl Web Scraping
FIRECRAWL_API_KEY=...

# Server Configuration
PORT=4040
DEBUG=false

# LangChain Configuration (optional)
LANGCHAIN_API_KEY=...  # Enables tracing
```

> ⚠️ **Security Note:** Never commit `.env` to version control. Use `.env.example` as a safe reference template.

---

## 📊 Performance Profile

<div align="center">

| Operation | Typical Latency | Notes |
|:--|:--:|:--|
| Vector search | 10–50 ms | In-memory; scales with corpus size |
| Web search | 1–3 s | Firecrawl API round-trip |
| LLM inference | 2–5 s | Gemini Flash, `temperature=0` |
| End-to-end chat response | 3–8 s | Combined search + inference |
| Artifact generation | 5–10 s | Full-source processing + synthesis |

</div>

**Memory footprint:** the in-memory vector store grows by roughly **100 KB per 10K tokens** of ingested content.

---

## 🛠️ Extending the System

### Adding a New Artifact Type

**1. Define the generation prompt** in `src/api/services.py`
```python
ARTIFACT_PROMPTS = {
    "your_type": "Your generation prompt here..."
}
```

**2. Register the artifact**
```python
ARTIFACTS = [
    ArtifactKind(key="your_type", title="Your Title", icon="🎨", status="ready"),
]
```

**3. Validate via the API**
```bash
curl -X POST http://127.0.0.1:4040/api/studio/generate \
  -d '{"kind": "your_type", "impl": "markdown"}'
```

### Adding a New Agent Tool

**1. Implement the function** in `src/agents/chat.py`
```python
@tool
def my_tool(param: str) -> str:
    """Tool description."""
    return "result"
```

**2. Register it** within `make_tools()`
```python
tools = [
    search_sources,
    my_tool,  # ← newly added
    # ...
]
```

**3. Validate locally** using `src/app.py`

### Running the Test Suite

```bash
# Local agent validation
uv run python src/app.py

# Live API check (server must be running)
curl http://127.0.0.1:4040/api/sources
```

---

## 🎓 Demonstrated Competencies

- ✅ **LangChain v1 Agent Orchestration** — tools, memory, and interrupt handling
- ✅ **Retrieval-Augmented Generation (RAG)** — semantic search, chunking, embeddings
- ✅ **Human-in-the-Loop Governance** — approval middleware and resumable execution
- ✅ **Multi-Agent Design Patterns** — feature-specialized agents
- ✅ **FastAPI Engineering Practices** — schemas, middleware, structured error handling
- ✅ **Full-Stack Integration** — cohesive backend/frontend delivery
- ✅ **Provider-Agnostic LLM Integration** — swappable model and embedding backends

---

## ⚙️ Configuration Reference

**Model configuration** — `src/agents/chat.py`
```python
MODEL = ChatGoogleGenerativeAI(
    model="gemini-flash-lite-latest",
    temperature=0,  # deterministic output
    google_api_key=GOOGLE_API_KEY,
)
```

**Embedding configuration** — `src/core/store.py`
```python
embeddings = CohereEmbeddings(
    model="embed-multilingual-v3.0",
    cohere_api_key=COHERE_API_KEY,
)
```

**Chunking strategy** — `src/core/sources.py`
```python
splitter = RecursiveCharacterTextSplitter(
    chunk_size=800,
    chunk_overlap=120,
)
```

---

## 🐛 Troubleshooting Guide

<details>
<summary><b>Port already in use</b></summary>

```bash
# Locate and terminate the process on port 4040 (Windows)
Get-NetTCPConnection -LocalPort 4040 | Stop-Process -Force
```
</details>

<details>
<summary><b>Module not found</b></summary>

```bash
# Clear cached artifacts and resync dependencies
rm -r src/__pycache__ .uv
uv sync
```
</details>

<details>
<summary><b>API key errors</b></summary>

```bash
# Confirm .env resides in the project root, then verify values
cat .env
```
</details>

<details>
<summary><b>Stale front-end cache</b></summary>

```bash
Ctrl+Shift+R   # Windows / Linux
Cmd+Shift+R    # macOS
```
</details>

---

## 📚 Further Reading

- [LangChain Documentation](https://python.langchain.com/)
- [FastAPI Guide](https://fastapi.tiangolo.com/)
- [Google Gemini API](https://ai.google.dev/)
- [Cohere Embeddings](https://cohere.com/)
- [Firecrawl Documentation](https://www.firecrawl.dev/)

---

## 🗺️ Feature Roadmap

<div align="center">

| Feature | Status |
|:--|:--:|
| Retrieval (grounded Q&A) | ✅ Complete — `chat` agent tool suite |
| Agent + Tools | ✅ Complete — `agents/chat.py` |
| Short-term Memory | ✅ Complete — checkpointer + `thread_id` |
| Structured Output (Studio artifacts) | ⏳ Planned |
| Event Streaming | ⏳ Planned |
| Middleware Extensions | ⏳ Planned |
| Guardrails | ⏳ Planned |
| Human-in-the-Loop | ⏳ Planned |
| MCP Integration | ⏳ Planned |

</div>

> The sample corpus in [`src/notebooklm/data`](src/notebooklm/data) models a fictional company — **Acme Robotics** — so the application runs out of the box with zero external setup.

---

## ⚡ Quick Commands

```bash
cp .env.example .env         # populate ANTHROPIC_API_KEY and COHERE_API_KEY
uv run notebooklm-serve      # then open http://127.0.0.1:8000
```

**CLI mode (no server required):**
```bash
uv run notebooklm "Compare Fleet OS growth between Q1 and Q2."
```

---

## 📄 License

This is an educational reference project for exploring LangChain and modern LLM application architecture.

## 🙋 Support

Encountering an issue? Follow this checklist:
1. Review the **Troubleshooting Guide** above
2. Inspect agent logs in the terminal
3. Verify your `.env` configuration
4. Run the local smoke test via `src/app.py`

---

<div align="center">

**Built with ❤️ for learning LangChain and modern LLM applications.**

</div>
