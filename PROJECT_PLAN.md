# LLM Capstone Project - Production RAG Application

## Project Overview
Build a production-ready RAG (Retrieval-Augmented Generation) application for course FAQ assistance with hybrid search, monitoring, and deployment.

---

## 🎯 Goals
- [x] Project initialization
- [ ] Elasticsearch text search
- [ ] Qdrant vector search
- [ ] Hybrid search (text + vector)
- [ ] FastAPI backend
- [ ] Streamlit frontend
- [ ] Docker deployment
- [ ] Monitoring dashboard
- [ ] User feedback collection

---

## 🏗️ Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Streamlit  │────▶│   FastAPI    │────▶│ Elasticsearch│
│   Frontend  │     │    Backend   │     │  (Text Search)│
└─────────────┘     └──────────────┘     └─────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │    Qdrant    │
                    │ (Vector DB)  │
                    └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  OpenAI API  │
                    │   / Ollama   │
                    └──────────────┘
```

---

## 📁 Project Structure

```
llm-capstone/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py           # FastAPI app
│   │   ├── rag.py            # RAG pipeline
│   │   ├── search.py         # Hybrid search
│   │   ├── models.py         # Pydantic models
│   │   └── utils.py          # Helpers
│   ├── tests/
│   │   ├── test_rag.py
│   │   └── test_search.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── app.py                # Streamlit app
│   ├── requirements.txt
│   └── Dockerfile
├── docker/
│   ├── elasticsearch.yml
│   └── qdrant.yml
├── docker-compose.yml
├── .env.example
├── README.md
└── Makefile
```

---

## 🚀 Quick Start

### 1. Clone and Setup
```bash
cd /home/deeone/projects/zoomcapstone
git init
git checkout -b main
```

### 2. Start Services
```bash
docker-compose up -d
```

### 3. Run Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 4. Run Frontend
```bash
cd frontend
pip install -r requirements.txt
streamlit run app.py
```

---

## 📊 Features

### Phase 1: Core RAG (Week 1)
- [ ] Data ingestion pipeline
- [ ] Elasticsearch indexing
- [ ] Qdrant vector indexing
- [ ] Basic RAG pipeline
- [ ] OpenAI integration

### Phase 2: Search (Week 2)
- [ ] Text search (Elasticsearch)
- [ ] Vector search (Qdrant)
- [ ] Hybrid search combination
- [ ] Re-ranking
- [ ] Query rewriting

### Phase 3: API & Frontend (Week 3)
- [ ] FastAPI endpoints
- [ ] Streamlit UI
- [ ] Chat interface
- [ ] History tracking
- [ ] Export functionality

### Phase 4: Production (Week 4)
- [ ] Docker containerization
- [ ] Docker Compose orchestration
- [ ] Monitoring dashboard
- [ ] User feedback collection
- [ ] Analytics
- [ ] Documentation

---

## 🔧 Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | FastAPI, Python 3.11 |
| Frontend | Streamlit |
| Text Search | Elasticsearch 8.x |
| Vector DB | Qdrant |
| LLM | OpenAI API / Ollama |
| Embeddings | sentence-transformers |
| Deployment | Docker, Docker Compose |
| Monitoring | Custom dashboard |

---

## 📈 Metrics to Track

### Search Quality
- Hit Rate @ K
- MRR (Mean Reciprocal Rank)
- NDCG (Normalized Discounted Cumulative Gain)

### User Experience
- Response time
- User satisfaction (thumbs up/down)
- Session duration
- Return rate

### System Performance
- API latency (p50, p95, p99)
- Error rate
- Throughput (requests/sec)
- Resource usage

---

## 🎓 Learning Outcomes

After completing this project, you will have:
1. ✅ Built a production-ready RAG system
2. ✅ Implemented hybrid search (text + vector)
3. ✅ Deployed with Docker Compose
4. ✅ Created monitoring and analytics
5. ✅ Portfolio piece for job applications

---

## 📝 Next Actions

1. **Today**: Create project structure
2. **Tomorrow**: Setup Elasticsearch + Qdrant
3. **Week 1**: Complete data ingestion
4. **Week 2**: Implement hybrid search
5. **Week 3**: Build frontend
6. **Week 4**: Deploy and monitor

---

**Status**: 🏗️ Project Initialized  
**Next**: Create Docker Compose configuration
