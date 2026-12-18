<div align="center">

# Akshaya Narayandas

### Applied AI, built to be trusted — *grounded answers, testable systems*

[![Portfolio](https://img.shields.io/badge/Portfolio-akshaya--narayandas.github.io-0F766E?style=for-the-badge&logo=githubpages&logoColor=white)](https://akshaya-narayandas.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Akshaya_Narayandas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akshaya-narayandas/)

**Incoming Software Engineer @ JPMorgan Chase** · Hyderabad, India · B.Tech CSE '27, VNRVJIET

</div>

---

I build the layer underneath AI products — **retrieval, reasoning and the backend spine** — so answers stay grounded in real documents, systems stay testable, and impact can be measured instead of claimed. At JPMorgan Chase I built a RAG-powered prediction and decision-support system end to end: ingestion, chunking, embeddings, semantic indexing and contextual retrieval with Python, Azure OpenAI and ChromaDB. It earned me a pre-placement offer — SEP attachment intern Jan–Jul 2027, full-time Software Engineer from **31 July 2027**.

```python
class Akshaya:
    role       = "Incoming Software Engineer @ JPMorgan Chase"
    based      = "Hyderabad, India"
    builds     = ["RAG pipelines", "LLM applications", "semantic search",
                  "AI agents", "Spring Boot / FastAPI backends"]
    principles = ["ground every answer", "tests before claims",
                  "honest, labelled metrics", "ship end to end"]
    currently  = "9 systems built from scratch · 477 tests · CI green"
```

| 🎯 Ground it | 🧪 Prove it | 🚀 Ship it |
|---|---|---|
| Retrieval first, generation second — answers cite the documents they came from | 477 tests across 9 systems, CI green on Python 3.11 & 3.12 | Full-stack delivery: React frontends, Spring Boot / FastAPI services, real databases |

### 🧠 How I architect an AI system

```mermaid
flowchart LR
    A[📄 Documents & data] --> B[✂️ Preprocess & chunk]
    B --> C[🧬 Embeddings]
    C --> D[🗄️ Vector store<br/>ChromaDB · HNSW]
    D --> E[🔎 Hybrid retrieval<br/>keyword + semantic]
    E --> F[🤖 LLM reasoning<br/>Azure OpenAI · agents]
    F --> G[✅ Grounded answer<br/>with sources]
    G --> H[📊 Eval & drift checks]
    H -->|iterate| A
```

**What “production-minded” means in my repos**

- **Retrieval you can measure:** hybrid keyword + vector search fused and ranked, scored on labelled sample sets — recall and MRR reported with exactly what they were measured on.
- **Agents with guardrails:** capability-based routing, schema-validated tool calls, retries with backoff, per-attempt timeouts and a structured execution trace for every run.
- **LLM infra that degrades gracefully:** ordered provider fallback, token-bucket rate limiting and cost tracking — mock providers clearly labelled as simulated, never dressed up as live traffic.
- **No vaporware:** every metric below says whether it came from sample, synthetic or simulated data. If it isn't measured, it isn't claimed.

---

## 🚀 9 systems. Built from scratch. Tested, CI green.

<div align="center">

[![RAG Hybrid Search](https://github-readme-stats.vercel.app/api/pin/?username=akshaya-narayandas&repo=rag-hybrid-search-pipeline&theme=transparent&title_color=0F766E&text_color=334155&icon_color=D97706&hide_border=true)](https://github.com/akshaya-narayandas/rag-hybrid-search-pipeline)
[![Agent Orchestration](https://github-readme-stats.vercel.app/api/pin/?username=akshaya-narayandas&repo=agent-orchestration-system&theme=transparent&title_color=0F766E&text_color=334155&icon_color=D97706&hide_border=true)](https://github.com/akshaya-narayandas/agent-orchestration-system)

[![LLM Gateway](https://github-readme-stats.vercel.app/api/pin/?username=akshaya-narayandas&repo=llm-gateway-fallback-router&theme=transparent&title_color=0F766E&text_color=334155&icon_color=D97706&hide_border=true)](https://github.com/akshaya-narayandas/llm-gateway-fallback-router)
[![Portfolio](https://github-readme-stats.vercel.app/api/pin/?username=akshaya-narayandas&repo=akshaya-narayandas.github.io&theme=transparent&title_color=0F766E&text_color=334155&icon_color=D97706&hide_border=true)](https://akshaya-narayandas.github.io/)

</div>

| System | What it demonstrates | Proof |
|---|---|---|
| 🔎 [**rag-hybrid-search-pipeline**](https://github.com/akshaya-narayandas/rag-hybrid-search-pipeline) | BM25 + hashing embeddings from scratch, reciprocal-rank fusion, ranking + evaluation | **53 tests** · recall@5 0.933, MRR 1.000 (10-question labelled sample) |
| 🤖 [**agent-orchestration-system**](https://github.com/akshaya-narayandas/agent-orchestration-system) | Multi-agent routing to least-loaded agent, validated tool calls, retries, timeouts, execution trace | **54 tests** · CI ✅ |
| 🔀 [**llm-gateway-fallback-router**](https://github.com/akshaya-narayandas/llm-gateway-fallback-router) | Provider fallback routing, token-bucket rate limits, simulated cost tracking (mock providers, labelled) | **51 tests** · CI ✅ |
| 🧪 [**llm-eval-harness**](https://github.com/akshaya-narayandas/llm-eval-harness) | Pluggable scorers, regression comparison between runs, JSON/HTML reports | **55 tests** · CI ✅ |
| ⚡ [**semantic-cache-llm**](https://github.com/akshaya-narayandas/semantic-cache-llm) | Cache LLM answers by meaning, similarity threshold, hit/miss metrics | **56 tests** · 71.4% hit rate (5/7 sample queries) |
| 🧭 [**hnsw-vector-database**](https://github.com/akshaya-narayandas/hnsw-vector-database) | HNSW approximate nearest-neighbour index from scratch, benchmarked vs exact search | **52 tests** · recall@10 0.971 (synthetic vectors) |
| 📡 [**ml-drift-detection-monitor**](https://github.com/akshaya-narayandas/ml-drift-detection-monitor) | Data/feature drift statistics and alerting, planted drift vs stable feature | **57 tests** · CI ✅ |
| 🔌 [**mcp-server-toolkit**](https://github.com/akshaya-narayandas/mcp-server-toolkit) | MCP-style tool server from scratch — JSON-RPC, schema validation, request handling | **55 tests** · 10 methods |
| 🎛️ [**lora-fine-tuning-from-scratch**](https://github.com/akshaya-narayandas/lora-fine-tuning-from-scratch) | Low-rank adapters, trainable-parameter math, training loop on sample data (labelled) | **44 tests** · 70.8% fewer trainable params (exact math) |

> **477 tests passing · 9 systems · CI green on Python 3.11 / 3.12** — every repo is public, original, and runnable offline with no API keys. Clone one and break it.

### 🎓 Selected academic builds

- **WardrobeIQ AI** — smart closet assistant: multimodal item recognition + knowledge graph, ML wear-history model, citation-backed RAG, multi-agent styling advice *(React · FastAPI · PostgreSQL · Vector DB)*
- **FindIt** — lost & found platform with JWT role auth, admin claim verification, secure uploads, paginated REST APIs *(Java · Spring Boot · Spring Security · PostgreSQL)*
- **No Food Wastage** — redistribution platform: NLP hunger-spot detection, geospatial matching, ETA + volunteer/driver assignment *(Python · NLP · Geospatial APIs)*

---

## 🏦 Experience

- **JPMorgan Chase & Co. — SEP Intern, Hyderabad (Jun–Aug 2026):** built an automated prediction and decision-support system using RAG — end-to-end ingestion and retrieval pipelines with Python, Azure OpenAI, embeddings and ChromaDB; preprocessing, chunking, semantic indexing and contextual retrieval for grounded LLM reasoning. **PPO received** → SEP attachment intern Jan–Jul 2027 → full-time Software Engineer from 31 July 2027.
- **VNRVJIET — B.Tech CSE (2023–2027), CGPA 8.8:** NSS volunteer (blood-donation & medical camps), student club leader with ISTE & CSI.

## 🏆 Recognition — *numbers, not adjectives*

| 1 of 14 | Finalist | Finalist | 1 of 500 | 477 | 8.8 |
|---|---|---|---|---|---|
| NASSCOM Foundation Optum Research STEM Scholars, across India | Code for Good Hackathon, JPMorgan Chase Hyderabad | Smart India Hackathon 2025, Health domain | FFE Scholars across India | tests across 9 systems built from scratch | CGPA, B.Tech CSE |

Also: Top Female Coders, AFE Amazon Future Engineer Bootcamp · 2nd Runner-up, 46th Jawaharlal Nehru National Science Competition (“CO₂ to Electricity”) · Certifications: AI & Python (Zuvy/FFE), Java & DSA 10 months (Zuvy/AFE), Coursera Introduction to AI Agents, Walmart USA Advanced Software Engineering Job Simulation.

---

## 🧰 Toolbox

<div align="center">

[![Skills](https://skillicons.dev/icons?i=py,java,c,js,react,spring,fastapi,nodejs,postgres,mysql,mongodb,docker,git,githubactions,linux&perline=15)](https://skillicons.dev)

</div>

**Languages:** Python · Java · C · JavaScript

**AI/ML:** RAG · LLMs · Azure OpenAI · Embeddings · ChromaDB · Semantic Search · AI Agents · NLP · Knowledge Graphs · Prompt Engineering

**Backend:** Spring Boot · Spring Security · Spring Data JPA · REST APIs · FastAPI · Node.js · Express

**Data & tools:** PostgreSQL · MySQL · MongoDB · Oracle · Docker · Git · Postman · Tableau

```text
Applied AI / RAG / LLMs   ████████████████████  retrieval · agents · evals
Backend engineering       ████████████████████  Spring Boot · FastAPI · REST
Semantic search           ██████████████████░░  embeddings · vector DBs · HNSW
Full-stack delivery       █████████████████░░░  React · PostgreSQL · Docker
```

---

## 🤝 Let's build something grounded

**Portfolio:** [akshaya-narayandas.github.io](https://akshaya-narayandas.github.io/) — gravity-title, photos, projects and honours, all in one place.
**LinkedIn:** [linkedin.com/in/akshaya-narayandas](https://www.linkedin.com/in/akshaya-narayandas/)

<div align="center">

*Ground every answer. Test every claim. Ship it end to end.*

</div>
