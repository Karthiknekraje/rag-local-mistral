# RAG Project using Local Mistral

This project implements a Retrieval-Augmented Generation (RAG) system using:
- FAISS for vector search
- Sentence-Transformers for embeddings
- Local Mistral model via Ollama for LLM inference

## Features
- PDF document ingestion
- Semantic search with FAISS
- Local LLM inference (no API limits)
- Clean and modular pipeline

## How to Run
1. Install dependencies  
   pip install -r requirements.txt

2. Run Ollama  
   ollama run mistral

3. Start the RAG system  
   python connect_memory.py
