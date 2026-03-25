# Production RAG System
> A production-grade Retrieval-Augmented Generation system with hybrid search, reranking, and automated evaluation. No hallucinations. No tutorials. Deployed.

---

## What This Solves

Most RAG demos work on toy data. This one is built for production: it handles messy real-world documents, enforces citation grounding, evaluates itself automatically, and tracks cost per query. It is the kind of system you would actually put in front of users.

---

## Architecture

```
User Query
    ↓
Hybrid Retriever (BM25 + Vector Search)
    ↓
Cross-Encoder Reranker
    ↓
Context Builder (with citation enforcement)
    ↓
LLM Response Generator
    ↓
DeepEval Hallucination Check
    ↓
Final Response + Citations
```

---

## Stack

| Layer | Tool |
|---|---|
| Embedding | OpenAI text-embedding-3-small |
| Vector Store | ChromaDB / Pinecone |
| BM25 Retrieval | rank_bm25 |
| Reranker | cross-encoder/ms-marco-MiniLM |
| LLM | OpenAI GPT-4o / Gemini |
| Framework | LangChain |
| Evaluation | DeepEval, RAGAS |
| API | FastAPI |
| Deployment | Railway / Render |

---

## Performance Metrics

| Metric | Target | Current |
|---|---|---|
| Retrieval Accuracy | >85% | In progress |
| Hallucination Rate | <5% | In progress |
| Avg Latency | <2s | In progress |
| Cost per Query | <$0.01 | In progress |

*(Updated as build progresses)*

---

## Live Demo

Coming soon — will be deployed on Railway with a public API endpoint.

---

## Progress Log

| Date | Milestone |
|---|---|
| March 26, 2026 | Repo initialized, architecture planned |

---

## Part of the Agentic AI Engineer Roadmap

This is **Project 1 of 5** in my public journey to become a production-ready Agentic AI Engineer.
Follow the full roadmap: [ai-learning-journal](https://github.com/SESHANKCH7171/ai-learning-journal)
