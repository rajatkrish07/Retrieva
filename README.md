# Retrieva - Private Chat with Your Documents

> Completely local RAG with chat UI

![Retrieva interface](.github/ui.png)

## Local Development (Windows)

Python 3.12 is required. From the project root, create an isolated environment and install dependencies:

```powershell
conda create --prefix .venv python=3.12 pip -y
.\.venv\python.exe -m pip install -r requirements.txt
```

Create `.env` from `.env.example` and add your Groq API key as described below. Start the app with:

```powershell
.\.venv\python.exe -m streamlit run app.py
```

The `.venv` and `.env` files are excluded from Git, so your local environment and API key stay local while you edit the project.

## Architecture

![Retrieva architecture](.github/architecture.png)

### Ingestor

Extracts text from PDF documents and creates chunks (using semantic and character splitter) that are stored in a vector databse

### Retriever

Given a query, searches for similar documents, reranks the result and applies LLM chain filter before returning the response.

### QA Chain

Combines the LLM with the retriever to answer a given user question

## Tech Stack

- [Ollama](https://ollama.com/) - run local LLM
- [Groq API](https://groq.com/) - fast inference for mutliple LLMs
- [LangChain](https://www.langchain.com/) - build LLM-powered apps
- [Qdrant](https://qdrant.tech/) - vector search/database
- [FlashRank](https://github.com/PrithivirajDamodaran/FlashRank) - fast reranking
- [FastEmbed](https://qdrant.github.io/fastembed/) - lightweight and fast embedding generation
- [Streamlit](https://streamlit.io/) - build UI for data apps
- [PDFium](https://pdfium.googlesource.com/pdfium/) - PDF processing and text extraction

## Configure Groq API Key

The app uses Groq by default. Copy `.env.example` to `.env` in the project root and replace the placeholder with your Groq API key:

```sh
GROQ_API_KEY=your_actual_api_key
```

Restart or refresh the app after adding the key. Keep `.env` private and do not commit it.

Groq answers use `openai/gpt-oss-120b`, with `openai/gpt-oss-20b` as an automatic fallback if the primary model returns an API error. If both models fail, the app displays a setup/service message instead of a traceback. See [Groq's supported models](https://console.groq.com/docs/models) and [deprecation notices](https://console.groq.com/docs/deprecations) for current availability.