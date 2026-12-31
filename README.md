# Retrieva

Retrieva is a Streamlit app for asking questions about PDF documents. Upload one or more PDFs, ask a question in the chat, and get a concise answer with the relevant source passages to inspect.

![Retrieva interface](.github/ui.png)

## How it works

When you upload PDFs, Retrieva extracts their text, splits it into smaller passages, creates local embeddings, and stores them in a Qdrant database on disk. For each question, it finds the most relevant passages, reranks them, and gives that context to the language model. Answers are intended to stay grounded in the uploaded documents; when the context does not contain an answer, the model is asked to say so.

The current pipeline uses:

1. **PDFium** to extract text from PDFs.
2. **FastEmbed** with `BAAI/bge-base-en-v1.5` to create embeddings.
3. **Qdrant** to store and search document passages locally.
4. **FlashRank** with `ms-marco-MiniLM-L-12-v2` to rerank search results.
5. **Groq** by default to generate the answer.

The retriever searches for five candidates before reranking. Matching passages are available below the answer as expandable sources.

## Run locally

Retrieva requires **Python 3.12**. Choose either setup below. The virtual environment is local to your checkout and is not committed to Git, so you can install dependencies and edit the project without affecting your system Python.

### Windows with Python

Install Python 3.12, open PowerShell in the project folder, and run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Windows with Conda

If you use Conda, create the project environment in `.venv` and install the same requirements:

```powershell
conda create --prefix .venv python=3.12 pip -y
.\.venv\python.exe -m pip install -r requirements.txt
```

The environment only needs to be created once. If `.venv` already exists and uses Python 3.12, skip the create command.

## Configure Groq

Groq is the default answer provider. Create a local `.env` file from the example, then add your API key:

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Set the value in `.env`:

```dotenv
GROQ_API_KEY=your_actual_api_key
```

Keep the real key in `.env`, not `.env.example`; `.env` is excluded from Git. After saving the file, start or refresh the app so it loads the key.

Groq requests use `openai/gpt-oss-120b` first and try `openai/gpt-oss-20b` if the first model returns an API error. If neither model can answer, Retrieva displays a readable error instead of a traceback. Model availability can change; check [Groq's model list](https://console.groq.com/docs/models) and [deprecation notices](https://console.groq.com/docs/deprecations) if a model stops working.

## Start the app

If you used the Python venv instructions, activate `.venv` if it is not already active, then run:

```powershell
streamlit run app.py
```

With the Conda environment created at `.venv`, run:

```powershell
.\.venv\python.exe -m streamlit run app.py
```

Streamlit prints a local URL when the server starts, usually <http://localhost:8501>. Upload PDF files and ask a question in the chat.

## Use a local language model instead

If you prefer not to send question context to Groq, Retrieva can use Ollama for answer generation. Install [Ollama](https://ollama.com/), download the configured model, and start its service:

```powershell
ollama pull gemma2:9b
ollama serve
```

Then open `retrieva/config.py` and set `Config.Model.USE_LOCAL = True`. Restart Streamlit. The Groq API key is not needed in local mode. The embedding and reranking models are also run locally; their files may be downloaded the first time they are needed.

## Privacy and local files

By default, uploaded PDFs, their embeddings, and the Qdrant index are stored locally. However, **answer generation uses Groq by default**: the question, recent chat history, and retrieved passages from the PDFs are sent to Groq as model context. Use the Ollama option above if that does not fit your privacy requirements.

The app keeps the current PDFs under `tmp/` and the vector database under `docs-db/`. A new upload replaces the previous indexed document set. Both folders are ignored by Git. Chat history is held in memory and does not survive an app restart.

## Configuration and limits

Settings live in `retrieva/config.py`, including the embedding model, reranker, local model, Groq models, and retrieval options. The Streamlit upload limit is **2 MB per file**; the uploader accepts PDFs.

The first ingestion can take longer while the embedding and reranking models are downloaded and initialized. Later runs can reuse the local model files.

## Project layout

```text
app.py                 Streamlit interface
retrieva/              Ingestion, retrieval, model, and chat-chain code
images/                Chat avatars
notebooks/             Retrieval and reranking experiments
.streamlit/            Streamlit theme and upload settings
.github/               README screenshots
```

![Retrieva architecture](.github/architecture.png)

## Troubleshooting

- **Missing Groq key:** confirm `.env` is beside `app.py`, contains `GROQ_API_KEY=...`, and refresh the app.
- **Groq model or quota error:** the app tries its configured fallback. If both models fail, check the key, account limits, and Groq's current model availability.
- **Ollama connection error:** make sure Ollama is running and that `gemma2:9b` has been downloaded.
- **PDF rejected:** use a PDF no larger than 2 MB.

## Main technologies

[Streamlit](https://streamlit.io/) · [LangChain](https://www.langchain.com/) · [Qdrant](https://qdrant.tech/) · [FastEmbed](https://qdrant.github.io/fastembed/) · [FlashRank](https://github.com/PrithivirajDamodaran/FlashRank) · [PDFium](https://pdfium.googlesource.com/pdfium/) · [Groq](https://groq.com/) · [Ollama](https://ollama.com/)
