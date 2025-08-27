# HR Query Chatbot

## Overview
An AI-driven HR assistant chatbot designed to help HR teams quickly identify the right employees by responding to natural language queries about skills, experience, and project history. The system leverages semantic search (RAG) for accurate information retrieval and features a modern, user-friendly chat interface to streamline resource allocation. All LLM responses are generated locally using Llama via Ollama, ensuring speed and data privacy.

## Features
- Search employees by skills, experience, projects, and availability
- Natural language chat interface (Streamlit) with colored UI and message bubbles
- FastAPI backend with RAG (Retrieval-Augmented Generation) logic
- 30+ diverse employee profiles for realistic HR queries
- Clear, readable candidate recommendations
- Customizable UI (colors, layout)
- **Local LLM generation with Llama via Ollama (no cloud API required)**
- **Advanced prompt engineering for detailed, comparative, and natural responses**

## Architecture
```
User (Browser)
   │
   ▼
[Streamlit Frontend]
   │ REST API (POST /chat, GET /employees/search)
   ▼
[FastAPI Backend]
   │
   ├─ RAG Logic (sentence-transformers, semantic search)
   │
   └─ Employee Data (JSON)
   │
   └─ Llama LLM via Ollama (local API)
```
- **Frontend:** Streamlit app for chat
- **Backend:** FastAPI app with endpoints for chat and employee search
- **RAG Logic:** Uses sentence-transformers for embedding queries and employee profiles, retrieves top matches, and generates natural responses using Llama via Ollama
- **Data:** JSON file with 30+ employee profiles

 **Install Ollama and Llama model**
   - Download and install Ollama: https://ollama.com/download
   - Pull a Llama model (e.g., llama2 ):
     ```bash
     ollama pull llama2
     # or for a newer model
     ollama pull llama3
     ```
   - Start Ollama:
     ```bash
     ollama run llama2
     ```
4. **Run the backend (FastAPI)**
   ```bash
   uvicorn backend.main:app --reload
   ```
   The API will be available at http://localhost:8000
5. **Run the frontend (Streamlit)**
   ```bash
   streamlit run frontend/app.py
   ```
   The chat UI will open in your browser at http://localhost:8501

## API Documentation
### POST /chat
- **Description:** Chat with the HR assistant
- **Request Body:** `{ "query": "Find Python developers with 3+ years experience" }`
- **Response:**
  ```json
  {
    "response": "Based on your requirements...",
    "employees": [ {"id": 1, "name": "Alice Johnson", ...} ]
  }
  ```

### GET /employees/search
- **Description:** Search employees by skill, experience, project, or availability
- **Query Params:** `skill`, `min_experience`, `project`, `availability`
- **Example:** `/employees/search?skill=Python&min_experience=3`
- **Response:**
  ```json
  [ {"id": 1, "name": "Alice Johnson", ...}, ... ]
  ```

Here’s a refined and professional rephrasing of your **AI Development Process** section:

---

## AI Development Process
**AI Tools Utilized:** Cursor (GPT-4), ChatGPT
  **Role of AI in Development:**
   -Assisted with code generation for FastAPI, Streamlit, and Retrieval-Augmented Generation (RAG) logic
   -Supported debugging and resolution of issues related to dependencies and formatting
   -Provided architectural recommendations for project structure and API design
   -Contributed to UI/UX enhancements, including CSS styling and message formatting
   -Aided in prompt engineering for Llama/Ollama to generate natural, comparative, and context-aware responses

  **AI vs Manual Coding:**
   -Approximately 70% of the codebase was AI-assisted, particularly for data creation and formatting tasks
   -Manual development focused on bug resolution, implementing custom logic, and refining the final UI

  **Noteworthy AI Contributions:**
   -Creative use of hybrid Markdown/HTML formatting to improve chat bubble presentation
   -Implementation of efficient semantic search using `sentence-transformers`
   -Advanced prompt strategies for Llama/Ollama to simulate human-like HR recommendations

  **Manual Development Challenges:**
   -Managing Streamlit's rerun and session state behavior
   -Ensuring consistent application of CSS styling within the Streamlit environment

---

## Future Improvements
- Implement user authentication and account management
- Enable uploading of custom employee datasets (CSV/Excel formats)
- Integrate with calendar APIs for seamless meeting scheduling
- Enhance LLM-based response generation using models like OpenAI or Ollama
- Upgrade UI with avatars, chat bubbles, and mobile-friendly design
- Incorporate intelligent AI voice responses for interactive communication
- Develop an analytics dashboard to deliver actionable HR insights

