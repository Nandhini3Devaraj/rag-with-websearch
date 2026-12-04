# 🤖 Malaria RAG Agent with Web Search

An intelligent AI-powered question-answering agent built using **LangGraph, LangChain, and Groq**. The application combines Retrieval-Augmented Generation (RAG) with real-time web search to provide context-aware answers to malaria-related questions.

## 🚀 Features

- **Intelligent Query Routing:** Uses an LLM to decide whether a question should be answered using the local knowledge base or web search.
- **PDF-Based Knowledge Retrieval:** Loads and processes PDF documents using PyPDFLoader.
- **Vector Database:** Uses ChromaDB to store document embeddings and retrieve relevant information.
- **Real-Time Web Search:** Integrates Tavily Search to retrieve recent information from trusted WHO sources.
- **Web Content Extraction:** Uses WebBaseLoader to extract content from search result URLs.
- **AI-Powered Answer Generation:** Uses Groq LLM to generate concise, context-aware responses.
- **Interactive Chat Interface:** Built with Streamlit, including chat history and source references.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| AI Frameworks | LangChain, LangGraph |
| LLM | Groq – GPT OSS 20B |
| Embeddings | Hugging Face – all-MiniLM-L6-v2 |
| Vector Database | ChromaDB |
| Web Search | Tavily |
| Document Processing | PyPDFLoader, WebBaseLoader |
| Frontend | Streamlit |
| Environment Management | python-dotenv, uv |

## ⚙️ Workflow

1. User submits a question through the Streamlit chat interface.
2. LangGraph's router node analyzes the question.
3. The query is directed to one of two paths:
   - **Vector Search:** Retrieves relevant information from the locally stored PDF knowledge base.
   - **Web Search:** Uses Tavily to search WHO resources and WebBaseLoader to extract webpage content.
4. The retrieved documents are passed to the generation node.
5. Groq LLM generates an answer based on the retrieved context.
6. The application displays the answer and available source references.

## 📂 Project Structure

```text
malaria-rag-agent/
│
├── knowledge-base/       # PDF knowledge documents
├── chroma_db/            # Persistent Chroma vector database
├── .env                  # API keys (not committed)
├── .gitignore
├── main.py               # Streamlit application
├── pyproject.toml
├── uv.lock
└── README.md
```

## 🔑 Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Never commit API keys or other sensitive credentials to GitHub.

## 💻 Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/malaria-rag-agent.git
cd malaria-rag-agent
```

**2. Create a virtual environment**

```bash
uv venv
```

**3. Activate the environment (Windows)**

```powershell
.venv\Scripts\activate
```

**4. Install dependencies**

```bash
uv sync
```

**5. Configure API keys**

Create a `.env` file and add your Groq and Tavily API keys.

**6. Add PDF documents**

Place your malaria-related PDF documents inside the `knowledge-base/` directory.

**7. Run the application**

```bash
uv run streamlit run main.py
```

## 📚 Knowledge Base

The application uses locally provided PDF documents covering malaria-related information, including symptoms, treatment, and prevention.

For recent information, the agent can search WHO webpages using Tavily.

## 🔮 Future Enhancements

- Persistent conversation history using database-backed LangGraph checkpointing.
- Improved document retrieval and ranking.
- Support for multiple health-related knowledge bases.
- Enhanced source citations and document filtering.
- Deployment with a cloud hosting platform.

## ⚠️ Disclaimer

This project is intended for educational and informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment.

## 👩‍💻 Author

**Nandhini Devaraj**  
[GitHub](https://github.com/Nandhini3devaraj) | [LinkedIn](https://linkedin.com/in/nandhini-devaraj-368b9b322)
