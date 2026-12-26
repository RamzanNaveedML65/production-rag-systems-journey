<div align="center">

# 🚀 Production RAG Systems Journey

**From first principles to production: retrieval, generation, evaluation and deployment**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![PRs](https://img.shields.io/badge/PRs-Welcome-brightgreen)

</div>

---

## 📌 About

This repository documents my journey of building **Retrieval Augmented Generation (RAG)** systems the way industry expects: measured, observable, secure and deployable. Each stage explains a concept, implements it in Python and tests it.

**Principles**
- 📏 Measure before optimizing
- 🧱 Start simple and add complexity only when evaluation justifies it
- 🔍 Every answer should be traceable to its sources
- 🔐 Treat retrieved text as data, never as instructions

## 🏗️ Target Architecture

```mermaid
flowchart TB
    subgraph Ingestion["Ingestion pipeline (offline)"]
        A[Documents: PDF, HTML, Markdown] --> B[Parse and clean]
        B --> C[Chunk and add metadata]
        C --> D[Embed]
        D --> E[(Vector database)]
    end

    subgraph Query["Query pipeline (online)"]
        U([User]) --> API[FastAPI]
        API --> G[Guardrails and access control]
        G --> Q[Query rewriting]
        Q --> H[Hybrid search: BM25 + vectors]
        H --> R[Rank fusion and reranking]
        R --> P[Prompt builder]
        P --> L[LLM]
        L --> O([Answer with citations])
    end

    E --> H
    Query -.traces.-> M[Observability]
    M -.failed cases.-> V[Evaluation dataset]
```

### Component choices

| Layer | Primary | Alternatives |
|---|---|---|
| Language | Python 3.11+ | - |
| LLM provider | Together AI | OpenAI, Anthropic, local models |
| Embeddings | Sentence Transformers | Hosted embedding APIs |
| Vector database | Weaviate | Qdrant, pgvector |
| Reranker | Cross-encoder | ColBERT |
| Evaluation | Ragas + custom metrics | Custom LLM judge |
| Observability | Arize Phoenix | Langfuse |
| API and deployment | FastAPI, Docker | - |

## 🗺️ Roadmap

| Stage | Topic | What gets built | Status |
|---|---|---|---|
| 01 | RAG foundations | Minimal RAG from scratch | ⬜ |
| 02 | Information retrieval | TF-IDF, BM25, semantic and hybrid search, metrics | ⬜ |
| 03 | Vector databases | Chunking, ANN, query parsing, reranking | ⬜ |
| 04 | Generation | Prompting, sampling, citations, hallucination checks, agentic RAG | ⬜ |
| 05 | Production | Evaluation, tracing, cost, latency, security, multimodal | ⬜ |

## 💼 Projects

| # | Project | Skills shown | Status |
|---|---|---|---|
| 1 | Document Q&A with citations | Ingestion, chunking, grounding | ⬜ |
| 2 | E-commerce support assistant | Hybrid search, metadata filters, routing | ⬜ |
| 3 | Multi-tenant knowledge platform | Access control, tracing, evaluation, deployment | ⬜ |

## 📊 Evaluation

| Level | Metrics |
|---|---|
| Retrieval | Precision@k, Recall@k, MRR, MAP |
| Generation | Faithfulness, answer relevancy, citation quality |
| System | Latency (p50, p95), cost per query, error rate |

Results will be published here only after they are measured.

| Experiment | Recall@5 | Faithfulness | p95 latency |
|---|---|---|---|
| Baseline | - | - | - |
| + Hybrid search | - | - | - |
| + Reranking | - | - | - |

## 📁 Repository Structure

```
production-rag-systems-journey/
├── 01-foundations/
├── 02-retrieval/
├── 03-vector-databases/
├── 04-generation/
├── 05-production/
├── projects/
├── src/rag/          # reusable package
├── data/             # small public samples only
├── evals/            # golden datasets and eval scripts
├── tests/
├── .env.example
├── requirements.txt
└── README.md
```

## ⚡ Getting Started

```bash
git clone https://github.com/RamzanNaveedML65/production-rag-systems-journey.git
cd production-rag-systems-journey
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # add your API keys
```

> Runnable code is added stage by stage. Check the roadmap for progress.

## 🤝 Contributing

Issues and pull requests are welcome. Please open an issue before large changes.

## 👤 Author

**Ramzan Naveed**, 
GitHub: [@RamzanNaveedML65](https://github.com/RamzanNaveedML65)

## 📚 Acknowledgments

Learning path inspired by the Retrieval Augmented Generation course from DeepLearning.AI. All code here is my own work; no course assignment solutions are included.

## 📄 License

Released under the [MIT License](LICENSE).
