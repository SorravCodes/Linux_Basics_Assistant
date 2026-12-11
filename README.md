# Linux Basics AI Support Assistant

A Retrieval-Augmented Generation (RAG) technical support assistant built with **Langflow** and **Google Gemini** that answers beginner-to-intermediate Linux questions strictly from a curated local knowledge base.

---

## Architecture & Workflow

```text
[Read File (4 .txt files)] ──▶ [Split Text (500 / 50)] ──▶ [Knowledge (Ingest → Linux_Basics SQLite)]
                                                                               │
[Chat Input] ──▶ [Knowledge (Retrieve, Top K=3)] ──▶ [Parser (Stringify)] ──▶ [Prompt Template] ──▶ [Gemini LLM (Temp 0.2)] ──▶ [Chat Output]


### Langflow RAG Workflow
![Langflow Workflow](screenshots/WORKFLOW.png)