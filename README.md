# Multi-Agent RAG Chatbot

A Streamlit-based LangGraph chatbot that combines document question answering with useful tools: PDF RAG, DuckDuckGo web search, stock price lookup, and a calculator. The app keeps conversations in SQLite checkpoints so each chat thread can continue with its own context.

## Features

- **PDF RAG Chat**: Upload a PDF and ask questions from its content.
- **LangGraph Workflow**: Tool-using chatbot graph with checkpointed conversation state.
- **DuckDuckGo Search**: Ask current/general web questions through a search tool.
- **Stock Price Tool**: Fetch stock quote data for symbols like `AAPL` or `TSLA`.
- **Calculator Tool**: Handle basic arithmetic reliably through a dedicated tool.
- **Threaded Conversations**: Continue or switch between saved chat threads.
- **Streamlit UI**: Simple browser interface for uploading PDFs and chatting.

## Tech Stack

- Python
- Streamlit
- LangGraph
- LangChain
- Groq / ChatGroq
- FAISS
- HuggingFace embeddings
- SQLite checkpointing
- DuckDuckGo Search

## Project Structure

```text
.
├── streamlit_rag_frontend.py   # Streamlit app UI
├── backend_rag.py              # LangGraph backend, RAG, and tools
├── requirements.txt            # Python dependencies
├── .env.example                # Environment variable template
├── .gitignore                  # Files/folders ignored by Git
└── README.md                   # Project documentation
```

## Tools Included

| Tool | Purpose |
| --- | --- |
| `rag_tool` | Retrieves answers from uploaded PDF content |
| `DuckDuckGoSearchRun` | Searches the web for general/current information |
| `get_stock_price` | Gets stock quote data for a ticker symbol |
| `calculator` | Performs add, subtract, multiply, and divide operations |

## Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd <your-repo-name>
```

### 2. Create and activate a virtual environment

```bash
python -m venv myenv
```

Windows:

```bash
myenv\Scripts\activate
```

macOS/Linux:

```bash
source myenv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file from `.env.example`:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Add your API keys:

```env
GROQ_API_KEY=your_groq_api_key_here
HUGGINGFACEHUB_ACCESS_TOKEN=your_huggingface_token_here
LANGCHAIN_API_KEY=your_langchain_api_key_here
```

`GROQ_API_KEY` is required. The other keys are optional depending on your setup.

## Run The App

```bash
streamlit run streamlit_rag_frontend.py
```

Then open:

```text
http://localhost:8501
```

If you are using the existing `myenv` environment:

```powershell
.\myenv\Scripts\python.exe -m streamlit run streamlit_rag_frontend.py
```

## Usage

1. Start the Streamlit app.
2. Upload a PDF from the sidebar.
3. Ask questions about the uploaded document.
4. Ask tool-based questions, for example:

```text
Summarize this PDF.
What are the key points from page 2?
Search the web for recent AI agent trends.
What is the stock price of AAPL?
Calculate 2345 * 17.
```

## Notes

- Do not commit `.env` to GitHub.
- `chatbot.db` stores local conversation checkpoints and can be regenerated.
- Groq free/on-demand accounts may hit rate limits; wait for reset or use an upgraded/fresh key.
- This repo is focused on RAG and tools only. ML/car-price files are not required.

## Suggested `.gitignore`

```gitignore
.env
myenv/
.venv/
__pycache__/
*.pyc
chatbot.db-shm
chatbot.db-wal
streamlit_run.log
streamlit_run.err.log
```

## License

MIT License
