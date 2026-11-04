---
title: "AgenticRAG：多智能体混合检索 RAG 系统"
date: "2025-12-01"
weight: 1
tags: ["RAG", "LangChain", "多智能体"]
description: "AgenticRAG：多智能体混合检索 RAG 系统"
---

本项目实现了一套 Agentic RAG 架构：由规划智能体决定检索策略，混合检索层组合 BM25 稀疏召回与向量稠密召回，再经交叉编码器重排序（re-ranking）输出最终上下文。

# 主要特点：
- 混合检索：BM25 + 向量召回双通道
- 重排序：cross-encoder 精排
- 多智能体协作：规划 / 检索 / 生成角色分离
- 全链路 Python 实现

---

📦 **GitHub 仓库**：[zhysga/AgenticRAG](https://github.com/zhysga/AgenticRAG)
