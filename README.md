# UdaPlay – AI Research Agent for the Video Game Industry

**UdaPlay** is an *AI Research Agent* designed to explore and answer complex queries about the video game industry. It showcases an **agentic workflow** that combines structured knowledge with language model reasoning to support intelligent information retrieval and research tasks. 

---

## 📌 Project Overview

The goal of UdaPlay is to build a **stateful AI agent** capable of:
- Understanding questions related to video games  
- Retrieving and aggregating relevant knowledge  
- Producing coherent and accurate responses  
- Maintaining conversational context across queries

This project demonstrates practical usage of a local vector database for semantic search, integration with a language model for reasoning, and an orchestrated agent architecture for dynamic workflows.

---

## 🚀 Key Features

✔ **Local Vector Search**  
Uses a vector database (e.g., ChromaDB) to store and retrieve game knowledge efficiently.

✔ **AI Agent Workflow**  
Combines semantic search with language model reasoning to answer research‑style questions about games.

✔ **Tool Integration**  
Includes mechanisms to trigger search tools and incorporate external sources when needed.

✔ **Session Memory**  
Maintains conversational context for follow‑up questions.

✔ **Modular Design**  
Agent logic and tools are separated for clarity and extensibility. :contentReference[oaicite:3]{index=3}

---

## 🧰 Technologies Used

| Category | Tools / Libraries |
|----------|------------------|
| Language Model | OpenAI‑compatible models |
| Vector Database | Local vector store (e.g., ChromaDB) |
| Orchestration | Python state machine agents |
| Data Storage | JSON game metadata |
| Interaction | Chat loop or notebook interface |

---

## 📁 Repository Structure

```text
├── data/            ← Game knowledge JSON files  
├── notebooks/       ← Jupyter notebooks driving the agent logic  
├── lib/             ← Reusable agent and tool modules  
├── utils/           ← Helper scripts and functions  
└── README.md        ← Project documentation
