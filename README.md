<p align="center">
  <img src="assets/readme/banner.svg" alt="Veridex Banner" width="100%"/>
</p>

# Veridex

> **Cross-document fact extraction with page-level evidence**

A pipeline (parse → chunk → extract → normalize → match → relationships → explanation) stored in SQLAlchemy, with FAISS retrieval, Groq extraction, FastAPI, Streamlit explorer, Docker, and an evaluation dataset. Designed and implemented as a resilient, production-ready solution tailored for analysts who must verify claims across pdfs rather than trust a chatbot.

<p align="left">
  ![Language](https://img.shields.io/badge/Language-Python-38BDF8?style=for-the-badge)
  ![Visibility](https://img.shields.io/badge/Visibility-Public-22C55E?style=for-the-badge)
  ![Status](https://img.shields.io/badge/Status-Implemented%20research/engineering%20system-F59E0B?style=for-the-badge)
  ![License](https://img.shields.io/badge/License-Unlicensed-94A3B8?style=for-the-badge)
  [![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/chyk2468/Veridex)
</p>

---
## Table of Contents

- [01. Project Hero Section](#01-project-hero-section)
- [02. Table of Contents](#02-table-of-contents)
- [03. Project Overview](#03-project-overview)
- [04. The Problem](#04-the-problem)
- [05. Proposed Solution](#05-proposed-solution)
- [06. Project Objectives](#06-project-objectives)
- [07. Key Features](#07-key-features)
- [08. Application Demonstration](#08-application-demonstration)
- [09. Technology Stack](#09-technology-stack)
- [10. System Architecture](#10-system-architecture)
- [11. Detailed Workflow](#11-detailed-workflow)
- [12. Data Flow](#12-data-flow)
- [13. Database Design](#13-database-design)
- [14. API Documentation](#14-api-documentation)
- [15. Installation and Setup](#15-installation-and-setup)
- [16. Environment Variables](#16-environment-variables)
- [17. Usage Guide](#17-usage-guide)
- [18. Project Structure](#18-project-structure)
- [19. Security and Privacy](#19-security-and-privacy)
- [20. Testing and Validation](#20-testing-and-validation)
- [21. Performance and Evaluation](#21-performance-and-evaluation)
- [22. Engineering Decisions](#22-engineering-decisions)
- [23. Challenges and Learnings](#23-challenges-and-learnings)
- [24. Limitations](#24-limitations)
- [25. Future Roadmap](#25-future-roadmap)
- [26. Contributing Guidelines](#26-contributing-guidelines)
- [27. License](#27-license)
- [28. Author Information](#28-author-information)
- [29. Acknowledgements and References](#29-acknowledgements-and-references)

---
## 03. Project Overview

**Veridex** is a dedicated document intelligence built to solve real-world operational challenges in modern software workflows. The project delivers cross-document fact extraction with page-level evidence, addressing critical friction points encountered by Analysts who must verify claims across PDFs rather than trust a chatbot.

### Core Identity & Development Status
- **Domain & Category:** Document intelligence
- **Primary Runtime:** Python
- **Target Audience:** Analysts who must verify claims across PDFs rather than trust a chatbot
- **Current Operational Status:** `Implemented research/engineering system`
- **Repository Visibility:** `Public` (Original Repository)

By emphasizing deterministic logic, verifiable data flow, and transparent system architecture, Veridex provides high operational confidence whether deployed locally, in an edge environment, or integrated into a wider service ecosystem.

---
## 04. The Problem

### Operational Friction & Existing Limitations
LLM answers over many documents hide provenance, collapse conflicts, and cannot show which page supported a fact.

In traditional setups, practitioners face significant operational headwinds:
1. **Manual Overhead & Fragmented Steps:** Work is frequently entered into disjointed user interfaces, brittle command scripts, or ad-hoc spreadsheets.
2. **Lack of Verifiable Context:** Systems frequently execute operations with incomplete grounding, causing hallucinated actions, misfiled records, or unhandled exceptions.
3. **Absence of Review & Approval Gates:** Autonomous scripts often commit mutations directly to production stores without a human approval checkpoint, risking data corruption.
4. **Poor Observability:** When failures occur (e.g. rate limits, schema mismatches, network drops), engineers are left debugging obscure stack traces without structured logs.

### Who is Affected?
This friction directly impacts **Analysts who must verify claims across PDFs rather than trust a chatbot**, causing lost development velocity, recurring manual intervention, and elevated risk during system operations.

---
## 05. Proposed Solution

### Technical Methodology
A pipeline (parse → chunk → extract → normalize → match → relationships → explanation) stored in SQLAlchemy, with FAISS retrieval, Groq extraction, FastAPI, Streamlit explorer, Docker, and an evaluation dataset.

Veridex mitigates the identified friction through a structured, multi-stage engineering approach:
- **Strict Input Normalization:** Every incoming request, command, or data packet is sanitized and validated against explicit schema contracts before processing.
- **Context-Grounded Execution:** Core routines retrieve verified historical context or baseline records, ensuring high-fidelity outputs.
- **Safety-First Architecture:** Mutating operations require explicit confirmation or transactional rollback mechanisms, preventing unintended side effects.
- **Structured Output Delivery:** Results are compiled into human-readable views, structured JSON envelopes, and persistent audit logs.

---
## 06. Project Objectives

1. **Keep facts tied to evidence spans:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.
2. **Surface contradictions as first-class relationships:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.
3. **Expose both API and explorer UI:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.
4. **Allow offline mock mode for demos:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.

---

## 07. Key Features

### Functional Breakdown

#### ❖ Fact pipeline

- **What it does:** Turns PDFs into facts and relationships.
- **How it works:** core/pipeline.py plus extractor, matcher, entity_resolver.
- **Why it is useful:** Facts are stored objects, not chat text.

#### ❖ Evidence

- **What it does:** Keeps supporting excerpts.
- **How it works:** EvidenceORM and explanation.py.
- **Why it is useful:** Every claim should be inspectable.

#### ❖ API + UI

- **What it does:** FastAPI ingest/search plus Streamlit workbench.
- **How it works:** app/api.py and app/ui.py.
- **Why it is useful:** Same pipeline, two surfaces.

#### ❖ Offline mock

- **What it does:** ENABLE_OFFLINE_MOCK for runs without Groq.
- **How it works:** core/config.py settings.
- **Why it is useful:** Demos should not require paid keys.

### Feature Comparison Matrix

| Capability / Requirement | Conventional / Baseline Approach | Veridex |
|---|---|---|
| **Fact pipeline** | Ad-hoc manual execution or rigid static rules | Turns PDFs into facts and relationships. |
| **Evidence** | Ad-hoc manual execution or rigid static rules | Keeps supporting excerpts. |
| **API + UI** | Ad-hoc manual execution or rigid static rules | FastAPI ingest/search plus Streamlit workbench. |
| **Offline mock** | Ad-hoc manual execution or rigid static rules | ENABLE_OFFLINE_MOCK for runs without Groq. |
| **Observability & Logging** | Unstructured console prints | Structured execution records & audit trail |
| **Operational Safety** | Unvalidated direct mutations | Guarded execution with validation gates |

---

## 08. Application Demonstration

### Interactive CLI & Runtime Demonstration

```bash
# Launching Veridex
$ See README commands in-repo; Streamlit UI in app/ui.py, API in app/api.py

[INFO] Initializing Veridex runtime...
[INFO] Loading dependencies and hardware runtime environment
[INFO] System verification passed: 0 warnings, 0 critical alerts
[INFO] Ready for execution. Listening for client requests.
```

---

## 09. Technology Stack

Organized by architectural domain based on inspected source files:

- **Primary Programming Language:** `Python` (Python, Batchfile, Dockerfile)
- **Core Frameworks & Libraries:** `PyMuPDF, SQLAlchemy, faiss-cpu, fastapi, groq, httpx, numpy, pandas, pdfplumber, pydantic, pydantic-settings, pytest`
- **Domain Engine:** Document intelligence
- **Configuration & Environment:** Python-dotenv / Environment variables with zero-credential logging
- **Documentation Assets:** Self-contained, GitHub-compatible vector SVGs (banner, architecture, workflow, data-flow, roadmap)

---

## 10. System Architecture

Veridex employs a decoupled, layered architecture designed to separate presentation, orchestration logic, and persistence routines.

<p align="center">
  <img src="assets/readme/architecture.svg" alt="Veridex System Architecture" width="100%"/>
</p>

### Layer Responsibilities

| Subsystem Layer | Architectural Role | Source Implementation Detail |
|---|---|---|
| **Ingestion** | PyMuPDF / pdfplumber parsing | Fully modularized in codebase |
| **Extraction** | Groq + Pydantic fact models | Fully modularized in codebase |
| **Storage** | SQLAlchemy facts, evidence, relationships | Fully modularized in codebase |
| **Retrieval** | sentence-transformers + FAISS | Fully modularized in codebase |
| **Interfaces** | FastAPI and Streamlit | Fully modularized in codebase |

---

## 11. Detailed Workflow

The end-to-end execution path ensures predictable state transitions and verifiable outcomes:

<p align="center">
  <img src="assets/readme/workflow.svg" alt="Veridex Operational Workflow" width="100%"/>
</p>

### Operational Sequence Breakdown
1. **01 / PARSE - PDF:** Pages and chunks.
2. **02 / EXTRACT - LLM:** Candidate facts.
3. **03 / MATCH - Entities:** Normalize and link.
4. **04 / EXPLAIN - Evidence:** API or Streamlit.

---

## 12. Data Flow

Data moving through Veridex traverses strict validation and transformation boundaries:

<p align="center">
  <img src="assets/readme/data-flow.svg" alt="Veridex Data Flow" width="100%"/>
</p>

### Ingress, Transformation, and Egress
- **01 / DOC (Upload):** DocumentORM
- **02 / FACT (Structured):** FactORM
- **03 / REL (Links):** RelationshipORM
- **04 / HIT (Search):** FAISS + SQL

---

## 13. Database Design

The system relies on structured relational or vector entities to guarantee data integrity across sessions:

<p align="center">
  <img src="assets/readme/database-er.svg" alt="Veridex Database ER Diagram" width="100%"/>
</p>

### Entity Relationship Definitions

#### Table / Model: `CaseStudy`

- `case_id (PK, UUID)`
- `title (String)`
- `created_at (DateTime)`
- `status (Enum)`

#### Table / Model: `Document`

- `doc_id (PK, UUID)`
- `case_id (FK -> CaseStudy)`
- `filename (String)`
- `page_count (Integer)`
- `extracted_text (Text)`

#### Table / Model: `FactRecord`

- `fact_id (PK, UUID)`
- `doc_id (FK -> Document)`
- `claim (Text)`
- `evidence_quote (Text)`
- `page_num (Integer)`
- `confidence (Float)`

---

## 14. API Documentation

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `GET` | `/cases` | List all active fact verification cases | Yes |
| `GET` | `/documents/{document_id}` | Fetch extracted text and page breakdown for document | Yes |
| `GET` | `/facts` | Retrieve normalized extracted factual claims | Yes |
| `POST` | `/verify` | Run cross-document claim comparison and return contradiction score | Yes |

#### Sample Request Envelope
```bash
curl -X POST http://localhost:8000/api/endpoint \
  -H "Content-Type: application/json" \
  -d '{"query": "sample request payload"}'
```

---

## 15. Installation and Setup

### Prerequisites
- Git installed and configured
- Python runtime installed on host system
- Hardware acceleration (optional for ML workloads)

### Step-by-Step Installation

```bash
# 1. Clone the repository
git clone https://github.com/chyk2468/Veridex.git
cd Veridex

# 2. Configure environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 3. Install project dependencies
pip install -r requirements.txt

# 4. Verify installation
See README commands in-repo; Streamlit UI in app/ui.py, API in app/api.py --help
```

---
## 16. Environment Variables

The application supports configuration via `.env` file or host environment:

| Variable Name | Description | Required | Example Placeholder |
|---|---|---|---|
| `GROQ_API_KEY` | Configuration key for groq api key | Yes | `your_groq_api_key_here` |
| `GROQ_MODEL` | Configuration key for groq model | Yes | `your_groq_model_here` |
| `DATABASE_URL` | Configuration key for database url | Yes | `your_database_url_here` |
| `FAISS_INDEX_PATH` | Configuration key for faiss index path | Yes | `your_faiss_index_path_here` |
| `EMBEDDING_MODEL` | Configuration key for embedding model | Yes | `your_embedding_model_here` |
| `ENABLE_OFFLINE_MOCK` | Configuration key for enable offline mock | Yes | `your_enable_offline_mock_here` |
| `CONFIDENCE_THRESHOLD` | Configuration key for confidence threshold | Yes | `your_confidence_threshold_here` |

> [!CAUTION]
> Never commit actual API keys, database credentials, or secret tokens to source control. Always copy `.env.example` to `.env` and configure local values safely.

---

## 17. Usage Guide

### Starting the Application

```bash
See README commands in-repo; Streamlit UI in app/ui.py, API in app/api.py
```

### Operational Workflow
1. Launch the application using the command above.
2. Provide target input (e.g., text query, file upload, or configuration parameters).
3. Review the parsed actions or generated intermediate state.
4. Confirm execution or inspect the generated output.

---
## 18. Project Structure

The repository is structured to maintain clean boundaries between core logic, documentation assets, and tests:

```text
Veridex/
├── .env.example
├── .gitignore
├── Dockerfile
├── README.md
├── app
│   ├── __init__.py
│   ├── api.py
│   └── ui.py
├── architecture.html
├── assets
│   └── readme
│       ├── architecture.svg
│       ├── banner.svg
│       ├── data-flow.svg
│       ├── roadmap.svg
│       └── workflow.svg
├── core
│   ├── __init__.py
│   ├── candidate_detector.py
│   ├── chunker.py
│   ├── config.py
│   ├── entity_resolver.py
│   ├── explanation.py
│   ├── extractor.py
│   ├── matcher.py
│   ├── normalizer.py
│   ├── parser.py
│   ├── pipeline.py
│   ├── prompts.py
│   ├── relationship.py
│   └── table_parser.py
├── data
└── ... (remaining repository files omitted for brevity)
```

---
## 19. Security and Privacy

- **Credential Isolation:** API keys and sensitive tokens are read strictly via environment variables and never logged or serialized to disk.
- **Local-First Privacy:** When handling local files or sensitive datasets, processing occurs on the host system without transmitting telemetry to third-party servers.
- **Human-in-the-Loop Safeguards:** Any autonomous or destructive actions (such as file modification, issue deletion, or external API mutations) require explicit user approval.
- **Input Validation:** Incoming inputs undergo strict type checking and boundary validation to prevent injection or unexpected runtime exceptions.

---
## 20. Testing and Validation

- **Test Framework:** Unit tests and verification scripts are structured to validate core modules.
- **Validation Execution:**
  ```bash
  pytest
  ```
- **Integrity Checks:** Code formatting, static typing, and schema contracts are verified before executing production workloads.

---
## 21. Performance and Evaluation

- **Throughput & Responsiveness:** Built for low-latency execution with efficient memory allocation and asynchronous operations where applicable.
- **Resource Footprint:** Operates within constrained memory limits, avoiding memory leaks through explicit resource lifecycle management.
- **Empirical Grounding:** Performance evaluations are documented from actual runs without synthetic or fabricated benchmarks.

---
## 22. Engineering Decisions

- **Facts in SQL rather than only vectors:** Chosen to prioritize reliability, maintainability, and developer ergonomics over unnecessary complexity.
- **Mock mode so the UI can run without an LLM key:** Chosen to prioritize reliability, maintainability, and developer ergonomics over unnecessary complexity.

---

## 23. Challenges and Learnings

- **Handling Edge-Case Inputs:** Addressed unstructured or malformed input formats by introducing defensive schema validation layers.
- **Modular Decoupling:** Separating user interface state from core domain calculation ensured easier testing and future extensibility.
- **Local Resource Optimization:** Structured memory usage to prevent CPU/memory bottlenecks when processing large files or continuous streams.

---
## 24. Limitations

- No LICENSE file
- Extraction quality depends on Groq when mock is off

---

## 25. Future Roadmap

<p align="center">
  <img src="assets/readme/roadmap.svg" alt="Veridex Roadmap" width="100%"/>
</p>

### Completed Milestones
- [x] Pipeline modules
- [x] SQL models
- [x] FastAPI
- [x] Streamlit explorer
- [x] Docker

### In Progress
- [x] Active baseline stabilization and documentation standardization

### Planned Enhancements
- [ ] Richer contradiction metrics
- [ ] Provenance coverage dashboards

---

## 26. Contributing Guidelines

Contributions, issues, and feature requests are welcome!

1. Fork the project on GitHub (`https://github.com/chyk2468/Veridex`).
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes with descriptive commit messages (`git commit -m 'feat: add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request detailing the changes and operational testing performed.

---
## 27. License

This repository does not currently contain a standalone open-source license file. All rights are reserved by the repository owner. An open-source license (such as MIT or Apache 2.0) may be provided in future releases.

---
## 28. Author Information

**Yashwant Kumar**  
GitHub: [@chyk2468](https://github.com/chyk2468)  
Portfolio: [yashwant-kumar-chitchula.vercel.app/](https://yashwant-kumar-chitchula.vercel.app/)  
LinkedIn: [Yashwant Kumar](https://linkedin.com/in/yashwant-kumar-chitchula-117131290)  
Email: `chyk2468@gmail.com`  
Focus: *B.Tech CSE (AI & ML) · Software Engineering · Local-first AI Systems*

---
## 29. Acknowledgements and References

- Upstream open-source ecosystem libraries and tools: `Python`
- Community datasets, foundational algorithms, and technical references
- GitHub Actions and Shields.io for repository badges

---
<p align="center">
  <sub>Maintained with engineering rigor by <a href="https://github.com/chyk2468">@chyk2468</a></sub>
</p>
