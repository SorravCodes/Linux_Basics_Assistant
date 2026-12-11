# Linux Basics AI Support Assistant

A Retrieval-Augmented Generation (RAG) technical support assistant built with **Langflow** and **Google Gemini** that answers beginner-to-intermediate Linux questions strictly from a curated local knowledge base. 

---

## Architecture & Workflow

When a user asks a question, the workflow retrieves the top three matching chunks, formats them into plain text with a Parser, and injects both the context and question into a strict prompt template for Gemini Hydrogen model, which generates a grounded answer with terminal examples.

### Langflow RAG Workflow
![Langflow Workflow](screenshots/WORKFLOW.png)


### Technology Used
1. Langflow
2. Code Editor - VS code
3. LLM Used - gemini-4-hydrogen
4. Embedding Model - gemini-embedding-001
5. Vector DB - SQLite Local


### How to run the workflow

1. **Clone the Repository & Set Up the Virtual Environment**
   ```bash
   git clone [https://github.com/SorravCodes/Linux_Basics_Assistant.git](https://github.com/SorravCodes/Linux_Basics_Assistant.git)
   cd Linux_Basics_Assistant
   python -m venv .venv
2. To activate the virtual environment use this in command line/powershell in the directory: Windows: .\.venv\Scripts\Activate.ps1 or For Linux/MacOS : source .venv/bin/activate

3. Install dependencies: pip install langflow

4. Configure Environment variables in .env file in the root directory: GEMINI_API_KEY=your_gemini_api_key_here
LANGFLOW_AUTO_LOGIN=true

5. Windows: Start the Langflow server by using below command 

$env:OPENBLAS_NUM_THREADS = "1"
$env:LANGFLOW_AUTO_LOGIN = "true"
$env:LANGFLOW_SUPERUSER = "langflow"
$env:LANGFLOW_SUPERUSER_PASSWORD = "langflow_local_password"
python -m langflow run --workers 1

6. Linux: Start the Langflow server by using below command 

export LANGFLOW_AUTO_LOGIN=true
export LANGFLOW_SUPERUSER=langflow
export LANGFLOW_SUPERUSER_PASSWORD=langflow_local_password
python -m langflow run --workers 1


7. Open http://localhost:7860 in your browser once the server starts

8. a. Import & Index the Workflow
   b. Click Upload a Flow (or New Flow → Import) and select workflow.json (or langflow/Linux Support Assistant.json).
   c. Open the Read File node and upload all four .txt files from the knowledge/ folder.
   d. On both Knowledge nodes (Ingest and Retrieve), select or create the Linux_Basics knowledge base (models/gemini-embedding-001 with SQLite Local), and enter your Gemini API key in the Language Model node.
   e. Click the Play (▶) button on the Knowledge (Ingest) node once to embed and index the Linux documents.
   f. Chat in Playground: Click Playground in the top-right corner and ask Linux questions (for example, "How do I make a script executable in Linux?").

### Example Questions
1. What is the difference between kill PID and kill -9 PID, and how do I check the status of the nginx service?
2. How can I check all listening TCP and UDP ports and search for ERROR inside /var/log/?
3. How do I read a Linux permission string like -rwxr-xr-- and make a script executable?

### What I learned?

1. I learned about Langflow and how to create basic RAG Systems using Langflow
2. I faced with problems like configuring LLM and Embedding models, solving bugs in answers and designing efficient prompts
3. I took help from AI and by exploring the Langflow platform to arrive at solutions and fix those bugs



### Sample Question answer
![Langflow Workflow](screenshots/playground_test02.png)