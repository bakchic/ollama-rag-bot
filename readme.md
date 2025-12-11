# RAG Chatbot (Spring Boot + LangChain4j + Ollama)

## Overview
This project is a **fully local Retrieval-Augmented Generation (RAG) chatbot** built using **Spring Boot**, **LangChain4j**, and **Ollama**. It allows you to upload documents and get context-aware answers from your own data, without sending anything to the cloud.

## Features
- Simple chat with LLM (`/chat` endpoint)
- Document-based Q&A (`/chat/load` endpoint)
- Streaming responses using Spring WebFlux
- Local embeddings and vector store for private data
- Fully offline operation with Ollama LLM

## Tech Stack
- Java 21 + Spring Boot
- LangChain4j for LLM orchestration
- Ollama for local LLM inference
- Docker (optional) for vector database
- Maven for dependency management

## Getting Started
1. Install Java 21, Maven, Docker, and Ollama.
2. Pull/run a local Ollama model (e.g., `llama3`).
3. Clone this repo and run:
   ```
   mvn spring-boot:run
   ```
4. Open the UI at `http://localhost:8080/index.html`.
5. Test chat or upload documents to see context-aware responses.

## Notes
- Ensure Ollama server is running before starting the app.
- Increase timeout for large documents in Ollama config if needed.

---
**Enjoy building private, intelligent chatbots with your own data!**
