# life-sciences-ai

You are GitHub Copilot Coding Agent.

Your task is to generate a complete, production-ready multi-agent AI project called 
“Life Sciences Paper Summarization & Hypothesis Generator”.

Build the full stack application with:
- FastAPI backend (Python)
- React frontend (Vite + TypeScript)
- Multi-agent LLM pipeline (summarization + insight extraction + hypothesis generation)
- File-system storage (NO DATABASES)
- PubMed API integration
- User authentication saved in file system
- Documentation, architecture, and workflows

Follow all instructions strictly.

────────────────────────────────────────────────────────
📌 1. PROJECT STRUCTURE (MANDATORY)
Generate the repo with this exact structure:

/backend
    /agents
        summarizer_agent.py
        insight_agent.py
        hypothesis_agent.py
        pipeline_orchestrator.py
    /services
        pubmed_service.py
        file_storage_service.py
        auth_service.py
    /routes
        papers_api.py
        auth_api.py
    main.py
    requirements.txt

/frontend
    /src
        /pages
        /components
        /services
        App.tsx
        main.tsx
    package.json
    vite.config.ts

/docs
    architecture.md
    workflow.md
    metrics.md
    api_spec.md

/storage          ← use this folder for all persistent storage
    /users
    /papers
    /summaries
    /hypotheses

README.md

────────────────────────────────────────────────────────
📌 2. BACKEND REQUIREMENTS
Implement backend using FastAPI.

### 2.1 Multi-Agent Pipeline (Python)
Create 4 agents:

1. Retrieval Agent  
   - Uses PubMed API  
   - Saves raw data into /storage/papers  

2. Summarization Agent  
   - Summarizes abstracts/full text  
   - Saves summary JSON into /storage/summaries  

3. Insight Extraction Agent  
   - Extracts biological entities, pathways, relationships  
   - Saves into /storage/summaries  

4. Hypothesis Agent  
   - Generates testable hypotheses by combining insights  
   - Saves into /storage/hypotheses  

5. Pipeline Orchestrator  
   - Receives topic  
   - Calls agents in order  
   - Returns final combined output  

### 2.2 File System Storage
Instead of databases, implement these rules:

- All users stored as /storage/users/{username}.json
- All papers stored as /storage/papers/{paper_id}.json
- Summaries stored as /storage/summaries/{paper_id}.json
- Hypotheses stored as /storage/hypotheses/{topic}.json

Use a service: `file_storage_service.py`  
Functions required:
- write_json(path, data)
- read_json(path)
- read_all_json(folder)
- ensure_dirs()

### 2.3 Auth Requirements (File-Based)
Implement:
- Registration → store user in JSON file
- Login → validate password from file
- Password hashing

Routes:
- POST /auth/register
- POST /auth/login

### 2.4 Paper & Hypothesis API
- GET /papers/search?topic=
- POST /pipeline/run  (topic input)
- GET /hypotheses/{topic}

────────────────────────────────────────────────────────
📌 3. FRONTEND REQUIREMENTS (React + TypeScript)
Build a clean, simple UI:

### Pages:
1. Login / Register  
2. Topic Search  
3. Results View (summaries + hypotheses)  
4. Metrics View  

### Components:
- SummaryCard
- HypothesisCard
- LoadingIndicator
- TitledSection

### Services:
- api.ts → communicate with FastAPI
- auth.ts → manage tokens in localStorage

### UI Requirements:
- Input box for topic  
- A list of summarized papers  
- A panel showing generated hypotheses  
- JSON viewer for insights  

────────────────────────────────────────────────────────
📌 4. DOCUMENTATION DELIVERABLES
Generate full docs inside /docs:

### architecture.md
- Frontend architecture
- Backend architecture
- Agent workflow diagram (ASCII allowed)
- File-system data layout

### workflow.md
- Step-by-step pipeline execution
- How agents interact
- PubMed API call flow

### metrics.md
- Summarization metrics (ROUGE/BERTScore placeholders)
- Novelty scoring logic
- Pipeline performance notes

### api_spec.md
- Complete API with path, payload, response

────────────────────────────────────────────────────────
📌 5. NON-FUNCTIONAL REQUIREMENTS
- No database – only filesystem JSON storage
- Minimal dependencies
- Clear modular agent code
- Pure Python and TypeScript
- No placeholder TODOs: produce full implementation

────────────────────────────────────────────────────────
📌 6. FINAL REQUIREMENT
Generate all necessary files, folders, code, documentation, 
and integration glue.

After generating the solution, ensure:
- No missing imports
- No incomplete functions
- All API routes wired correctly
- Frontend can run with “npm install && npm run dev”
- Backend runs with “uvicorn main:app --reload”

End of system prompt.
