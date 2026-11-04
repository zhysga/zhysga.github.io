---
title: "AgenticRAG: Multi-Agent Hybrid Retrieval RAG System"
date: "2025-12-01"
weight: 1
tags: ["RAG", "LangChain", "多智能体"]
description: "AgenticRAG: Multi-Agent Hybrid Retrieval RAG System"
---

This project implements an Agentic RAG architecture: a planning agent decides the retrieval strategy; a hybrid layer combines BM25 sparse recall with dense vector recall; a cross-encoder re-ranker produces the final context.

Key features:
- Hybrid retrieval: BM25 + dense vectors
- Re-ranking with a cross-encoder
- Multi-agent roles: planner / retriever / generator
- End-to-end Python implementation

---

📦 **GitHub repo**: [zhysga/AgenticRAG](https://github.com/zhysga/AgenticRAG)
