# Linux Basics AI Support Assistant

A Retrieval-Augmented Generation (RAG) technical support assistant built with **Langflow** and **Google Gemini** that answers beginner-to-intermediate Linux questions strictly from a curated local knowledge base. 

---

## Architecture & Workflow

Users can ask questions to the assistant using Langflow Playground feature -> The assistant uses the Knowledge base to answer the queries based on the documents provided to refer to answer -> The LLM structures the queries and provide output in the chat. Below is the screenshot of the workflow and a sample question answer. 

### Langflow RAG Workflow
![Langflow Workflow](screenshots/WORKFLOW.png)

### Sample Question answer
![Langflow Workflow](screenshots/playground_test02.png)