# NotebookLM Clone 📚🎙️

An open-source clone of Google's **NotebookLM** — a document-grounded AI
assistant that answers your questions with **clickable, page-level citations**
and can turn your documents into a **two-speaker AI podcast**.

Upload PDFs, audio files, YouTube links, or web pages → it ingests them,
chunks + embeds them into Milvus, and uses a RAG pipeline over Zep temporal
memory to give cited, source-aware answers.

> Built as a learning project for my B.Tech IT portfolio to get hands-on with
> retrieval, vector databases, conversational memory, and TTS in one full-stack
> app. Originally based on the
> [ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) tutorial —
> I refactored the source under `src/`, added a citation map for interactive
> references, and wired up the multi-speaker podcast generator end-to-end.

---

## ✨ What it does
- 📄 **Multi-format ingestion** — PDF, TXT, audio (AssemblyAI), YouTube (yt-dlp), web pages (Firecrawl)
- 🔍 **Cited answers** — every response links back to the exact page/chunk
- 🧠 **Long conversation memory** via Zep temporal knowledge graphs
- 🎙️ **AI podcast generation** — script → two-speaker TTS → `.wav` (Kokoro)
- 🎨 **NotebookLM-style three-panel UI** in Streamlit

![architecture-diagram](assets/flow-diagram.jpg)
![app UI](assets/app-UI.png)

## 🧱 Tech stack
| Layer | Tool |
|-------|------|
| Doc parsing | PyMuPDF |
| Audio / YouTube | AssemblyAI + yt-dlp |
| Web scraping | Firecrawl |
| Vector DB | Milvus |
| Memory | Zep (temporal KG) |
| LLM | OpenAI |
| TTS | Kokoro |
| UI | Streamlit |

## 🚀 Run it locally
```bash
# install uv
curl -LsSf https://astral.sh/uv/install.sh | sh    # macOS/Linux
# or on Windows: powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

uv sync
uv run app.py          # or: streamlit run app.py
```
Then open http://localhost:8501

Add your API keys to `.env` (template in `.env.example`):
- `OPENAI_API_KEY`, `ASSEMBLYAI_API_KEY`, `FIRECRAWL_API_KEY`, `ZEP_API_KEY`

## 📁 Project structure
```
notebook-lm-clone/
├── app.py                      # Streamlit entry point
├── src/
│   ├── audio_processing/       # AssemblyAI + yt-dlp
│   ├── document_processing/    # PyMuPDF parsing + chunking
│   ├── embeddings/             # vector embeddings
│   ├── generation/             # RAG pipeline
│   ├── memory/                 # Zep integration
│   ├── podcast/                # script + TTS
│   ├── vector_database/        # Milvus wrapper
│   └── web_scraping/           # Firecrawl
├── tests/                      # integration tests
├── notebooks/                  # walkthrough notebook
├── data/                       # sample docs (gitignored)
├── outputs/                    # generated podcasts (gitignored)
└── assets/                     # diagrams + UI screenshots
```

## 📚 Background
Originally forked from
[patchy631/ai-engineering-hub/notebook-lm-clone](https://github.com/patchy631/ai-engineering-hub).
See the original tutorial for the full walkthrough.
