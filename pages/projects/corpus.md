---
title: Corpus — AI-Powered Personal Knowledge Memory
description: Full-stack AI second brain with semantic search, page-by-page PDF indexing, and GenAI summaries and auto-tagging.
date: 2026-08-01
---

## Corpus — AI-Powered Personal Knowledge Memory

A full-stack AI second brain to save and search links, notes and PDFs, with encrypted storage and a background job queue.

- **Live Demo**: [mycorpusai.in](https://www.mycorpusai.in/)
- **Source Code**: [github.com/dSAxmonis/Corpus](https://github.com/dSAxmonis/Corpus)
- **Tech Stack**: React, Node.js, Express.js, MongoDB Atlas, LangChain.js, Gemini Embeddings, MongoDB Atlas Vector Search, Groq API

### Key Highlights & Engineering

- **Semantic Search with LangChain.js**: Recursive text chunking, Gemini embeddings and MongoDB Atlas Vector Search (cosine similarity, per-user filters), so users find items by meaning, not keywords.
- **Page-by-Page PDF Indexing**: PDFs are indexed one page at a time with map-reduce LLM summaries, so search matches specific pages with snippets.
- **GenAI Summary & Auto-Tagging Pipeline**: Runs on the Groq API with multi-model fallback and a per-item opt-out that keeps private items away from AI.
- **Encrypted Storage & Background Jobs**: Saved content is stored encrypted, and a background job queue handles processing.
