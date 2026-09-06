# 🚀 Multi-Agent RAG Assistant

An end-to-end **Agentic AI Assistant** built using **LangGraph**, **LangChain**, **Groq LLMs**, **FAISS**, and **Streamlit**. The system combines Retrieval-Augmented Generation (RAG), real-time web search, financial intelligence, mathematical reasoning, and persistent conversational memory into a single intelligent platform.

Unlike traditional chatbots, the assistant dynamically analyzes user intent and autonomously selects the most appropriate tool or agent to answer queries accurately and efficiently.

---

## 🌟 Features

### 🧠 Multi-Agent Orchestration

* Built using LangGraph for graph-based agent workflows.
* Dynamically routes queries to specialized tools.
* Supports autonomous tool selection and execution.

### 📄 Advanced PDF RAG

* Upload and chat with PDF documents.
* Semantic document retrieval using FAISS.
* Context-aware answers grounded in document content.
* Supports document summarization and question answering.

### 🌐 Real-Time Web Search

* Integrated DuckDuckGo Search for current information retrieval.
* Handles queries beyond the LLM knowledge cutoff.

### 📈 Financial Intelligence Tool

* Retrieves stock market information using ticker symbols.
* Supports companies such as AAPL, TSLA, NVDA, MSFT, and more.

### 🧮 Calculator Tool

* Dedicated arithmetic tool for reliable calculations.
* Reduces hallucinations in mathematical operations.

### 💾 Persistent Conversational Memory

* SQLite-based checkpointing.
* Thread-specific conversation history.
* Resume previous chats without losing context.

### 🎨 Interactive Streamlit Interface

* Clean and responsive chat interface.
* PDF upload functionality.
* Conversation thread management.
* Real-time response generation.

---

# 🏗️ Architecture

```text
User Query
     │
     ▼
LangGraph Orchestrator
     │
 ┌───┼───────────────┬───────────────┐
 │   │               │               │
 ▼   ▼               ▼               ▼

PDF RAG Agent   Web Search    Stock Agent

                    ▼
             Calculator Agent

                    ▼
           Response Generation

                    ▼
           SQLite Memory Store
```

---

# 🛠️ Tech Stack

| Category        | Technology                 |
| --------------- | -------------------------- |
| Language        | Python                     |
| LLM Framework   | LangChain                  |
| Agent Framework | LangGraph                  |
| LLM             | Groq (ChatGroq)            |
| Embeddings      | HuggingFace Embeddings     |
| Vector Store    | FAISS                      |
| Search          | DuckDuckGo Search          |
| Database        | SQLite                     |
| Frontend        | Streamlit                  |
| Environment     | Python Virtual Environment |
| Configuration   | dotenv                     |

---

# 📂 Project Structure

```text
.
├── streamlit_rag_frontend.py
│
├── backend_rag.py
│
├── requirements.txt
│
├── .env.example
│
├── README.md
│
├── chatbot.db
│
└── .gitignore
```

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/multi-agent-rag-assistant.git

cd multi-agent-rag-assistant
```

## 2. Create Virtual Environment

```bash
python -m venv myenv
```

### Windows

```bash
myenv\Scripts\activate
```

### Linux/macOS

```bash
source myenv/bin/activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key

HUGGINGFACEHUB_ACCESS_TOKEN=your_huggingface_token

LANGCHAIN_API_KEY=your_langchain_api_key
```

### Required

* GROQ_API_KEY

### Optional

* HUGGINGFACEHUB_ACCESS_TOKEN
* LANGCHAIN_API_KEY

---

# ▶️ Run the Application

```bash
streamlit run streamlit_rag_frontend.py
```

Open:

```text
http://localhost:8501
```

---

# 💬 Example Queries

# Docker Deployment

## 1. Create `.env`

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Add your `GROQ_API_KEY` inside `.env`.

## 2. Build and Start

```bash
docker compose up --build
```

Open:

```text
http://localhost:8501
```

## 3. Stop

```bash
docker compose down
```

To remove saved local chat data too:

```bash
docker compose down -v
```

---

## PDF-Based Questions

```text
Summarize this document.

What are the key findings?

Explain the methodology section.

What is discussed on page 4?
```

## Web Search Queries

```text
Latest developments in AI agents.

Recent Generative AI trends.

Current technology news.
```

## Financial Queries
```text
What is the stock price of AAPL?

Show TSLA stock information.

Compare NVDA and AMD.
```

## Calculator Queries

```text
2345 * 17

(1250 + 700) / 5

18% of 75000
```

---

# 🔄 Workflow

1. User submits a query.
2. LangGraph orchestrator analyzes intent.
3. Appropriate tool or agent is selected.
4. Retrieved information is passed to the LLM.
5. Response is generated.
6. Conversation state is saved to SQLite.
7. User receives a context-aware answer.

---

# 🚀 Skills Demonstrated

* Agentic AI
* Multi-Agent Systems
* Retrieval-Augmented Generation (RAG)
* LangGraph
* LangChain
* LLM Orchestration
* Prompt Engineering
* Vector Databases
* Semantic Search
* Conversational AI
* Memory Management
* Streamlit Development
* End-to-End AI Application Development

---

# 🔮 Future Improvements

* Multi-PDF Retrieval
* Hybrid Search (Vector + Keyword Search)
* Multi-Modal Support
* Voice Interaction
* User Authentication
* Cloud Deployment (AWS/GCP/Azure)
* Knowledge Graph Integration
* Advanced Agent Collaboration

---

# 📜 License

MIT License

---

## 👩‍💻 Author

**Anamika**

M.Sc. , IIT (ISM) Dhanbad

Interested in Artificial Intelligence, Machine Learning, Generative AI, Agentic AI Systems, and Large Language Models.
