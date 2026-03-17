# LLM Zoomcamp Capstone Project - RAG Application

## Project Overview
Build a production-ready RAG (Retrieval-Augmented Generation) application for course FAQ assistance.

## Features
- [ ] Elasticsearch for text search
- [ ] Qdrant for vector search
- [ ] Hybrid search (text + vector)
- [ ] FastAPI backend
- [ ] Streamlit frontend
- [ ] Docker deployment
- [ ] Monitoring dashboard

## Tech Stack
- **Backend**: FastAPI, Python 3.11
- **Search**: Elasticsearch 8.x, Qdrant
- **LLM**: OpenAI API / Ollama
- **Frontend**: Streamlit
- **Deployment**: Docker, Docker Compose
- **Monitoring**: User feedback, analytics

## Project Structure
```
llm-capstone/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── rag.py
│   │   ├── search.py
│   │   └── utils.py
│   ├── tests/
│   └── Dockerfile
├── frontend/
│   ├── app.py
│   └── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Timeline
- Week 1: Setup and data ingestion
- Week 2: RAG pipeline implementation
- Week 3: Frontend and deployment
- Week 4: Monitoring and evaluation

## Status
- [x] Project initialized
- [ ] Data ingestion pipeline
- [ ] RAG pipeline
- [ ] API endpoints
- [ ] Frontend UI
- [ ] Docker deployment
- [ ] Monitoring
