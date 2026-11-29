<p align="center">
  <img src=".github/readme/banner.svg" alt="Veridex" width="100%"/>
</p>

<h1 align="center">Veridex</h1>

<p align="center"><b>Cross-document fact extraction with page-level evidence</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Groq_LLM-F55036?style=for-the-badge" alt="Groq LLM"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="FAISS"/>
  <img src="https://img.shields.io/badge/PyMuPDF-00A3E0?style=for-the-badge" alt="PyMuPDF"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Parsing** | PyMuPDF, pdfplumber |
| **LLM** | Groq + Pydantic validation |
| **Storage** | SQLAlchemy |
| **Retrieval** | FAISS |
| **API/UI** | FastAPI + web UI |

## ❗ Problem Statement

> Checking facts across many PDFs (contracts, reports) by hand is slow, and LLM answers without sources cannot be trusted.

## 💡 Solution

Veridex parses documents, extracts facts and entities with an LLM, links them across documents and explains every claim with the exact page it came from.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Upload PDFs
2. Parse pages
3. Chunk text
4. Extract facts with LLM
5. Normalise and match entities
6. Build relationships
7. Explain with page evidence

</details>

## 🧩 Code Snippet

From [`core/candidate_detector.py`](core/candidate_detector.py):

```python
class CandidateDetector:
    """Evaluates whether an evidence block is a candidate for fact extraction."""

    @staticmethod
    def is_candidate(text: str) -> bool:
        """Return True if text contains numbers, currencies, percentages, or key domain terms."""
        if not text or len(text.strip()) < 3:
            return False
        
        # Fast regex scan
        for pattern in COMPILED_PATTERNS:
            if pattern.search(text):
                return True
        return False

    @staticmethod
    def filter_candidate_evidence(evidence_list: List[Evidence]) -> List[Evidence]:
        """Filter a list of evidence items to retain only plausible candidates."""
        candidates = []
        for ev in evidence_list:
            if ev.evidence_type == "table" or CandidateDetector.is_candidate(ev.text):
                candidates.append(ev)
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/Veridex.git
cd Veridex
pip install -r requirements.txt
```

## 📁 Project Structure

```text
Veridex/
├── app/  (3 files)
├── assets/  (6 files)
├── core/  (14 files)
├── data/  (3 files)
├── docs/  (7 files)
├── evaluation/  (3 files)
├── models/  (5 files)
├── providers/  (3 files)
├── retrieval/  (3 files)
├── scripts/  (5 files)
├── storage/  (5 files)
├── tests/  (7 files)
├── .env.example
├── architecture.html
├── docker-compose.yml
├── Dockerfile
├── README.md
├── requirements.txt
└── … 2 more
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
