# GenAI Lab — From Foundations to Production

This repository is a hands-on engineering lab where I’m building, experimenting, and scaling end-to-end **Generative AI systems** — from basic concepts to production-ready architectures.

The goal is to gain deep practical expertise in **LLM frameworks, RAG pipelines, orchestration systems, deployment workflows, and observability tools** — while maintaining modular, scalable code.

I’m currently exploring these topics step by step, starting with **LangChain**, **LangGraph**, and **RAG pipelines**, then moving towards **cloud deployment**, **DevOps integration**, and **real-time monitoring**.

---

## 📂 Folder Structure

```bash
genai-lab/
├── 01_langchain_basics/
│   ├── 01_intro_langchain.ipynb
│   ├── 02_prompt_templates.ipynb
│   ├── 03_llms_and_chains.ipynb
│   └── notes.md
├── 02_langgraph_basics/
│   ├── 01_intro_langgraph.ipynb
│   ├── 02_state_and_nodes.ipynb
│   └── notes.md
├── 03_rag_pipeline/
│   ├── 01_text_embedding.ipynb
│   ├── 02_vector_db_chroma.ipynb
│   ├── 03_retrieval_pipeline.ipynb
│   └── notes.md
├── 04_scaling_to_production/
│   ├── modular_code/
│   │   ├── data_loader.py
│   │   ├── retriever.py
│   │   ├── generator.py
│   │   └── pipeline.py
│   ├── notebooks/
│   │   ├── 01_end_to_end_pipeline.ipynb
│   │   ├── 02_monitoring_and_metrics.ipynb
│   │   └── 03_optimizations.ipynb
│   └── 05_deployment/
│       ├── docker/
│       │   ├── Dockerfile
│       │   └── docker-compose.yml
│       ├── ci_cd/
│       │   └── github_actions.yml
│       ├── cloud/
│       │   ├── aws/
│       │   ├── gcp/
│       │   └── azure/
│       ├── 06_observability_and_monitoring/
│       │   ├── grafana_setup/
│       │   ├── prometheus_config/
│       │   └── log_pipeline.md
│       └── README.md

---

## Tech Stack and Tools

### LLM & GenAI Frameworks
- LangChain, LangGraph, LlamaIndex
- OpenAI API, Ollama, Anthropic Claude
- Hugging Face Transformers

### Vector Databases
- Pinecone
- Chroma
- FAISS
- Weaviate

### Cloud Platforms
- AWS (S3, Lambda, ECS, SageMaker)
- Google Cloud (Vertex AI, Cloud Run)
- Azure AI Services

### DevOps and Deployment
- Docker, Docker Compose
- CI/CD (GitHub Actions)
- Streamlit & FastAPI (for app serving)
- Nginx (reverse proxy)
- Kubernetes (for scaling microservices)

### Monitoring and Observability
- Prometheus
- Grafana
- OpenTelemetry
- ELK Stack (Elasticsearch, Logstash, Kibana)

### Data & Supporting Tools
- Pandas, NumPy
- scikit-learn
- PyTorch, TensorFlow
- JSON, YAML configurations

---

## Learning & Workflow Roadmap

| Phase | Focus Area | Description |
|-------|-------------|--------------|
| Phase 1 | Foundations | Core understanding of LangChain, LangGraph, and prompt engineering. |
| Phase 2 | Retrieval-Augmented Generation | Building robust RAG systems using embeddings and vector databases. |
| Phase 3 | Modular Architecture | Refactoring notebooks into production-grade Python modules. |
| Phase 4 | Deployment | Containerization and CI/CD pipelines with GitHub Actions and Docker. |
| Phase 5 | Cloud Integration | Deploying pipelines on AWS/GCP using managed AI and container services. |
| Phase 6 | Observability | Setting up monitoring dashboards with Grafana, Prometheus, and logs. |
| Phase 7 | Optimization | Improving latency, scalability, and reliability of the end-to-end system. |

---

## Development Style

- All experiments begin in **Jupyter notebooks** for quick prototyping.  
- Stable, reusable logic is migrated into **modular Python scripts (.py)** for scalability.  
- Version control is maintained topic-by-topic with meaningful commits.  
- Each major concept is independently executable and documented.

---

## Current Focus

Currently revising and documenting all **LangChain** and **LangGraph** concepts from scratch — including prompt templates, chains, tools, memory, agents, and graph-based workflows.

Daily progress is updated through individual commits for each topic.

---

## Goal

To build a public repository that demonstrates practical engineering capability in **AI system design, orchestration, deployment, and monitoring** — suitable for **AI Engineer** and **LLM Engineer** roles.

This repository is not just for learning — it’s a step-by-step journey from experimentation to production-level readiness.
