<div align="center">

<img src="assets/lexis-intro-optimized.gif" alt="Lexis — Document Intelligence Platform" width="100%">

# Lexis

**Document Intelligence Platform**

*Turn complex documents into meaningful answers.*

Python 3.11.9 · Streamlit · Google Gemini 2.5 Flash · FAISS · Hugging Face embeddings

[About](#about) · [Features](#features) · [Tech Stack](#tech-stack) · [Architecture](#architecture) · [How It Works](#how-it-works) · [Walkthrough](#application-walkthrough) · [Installation](#installation) · [Challenges](#major-development-challenges) · [Limitations](#known-limitations) · [Roadmap](#future-improvements)

</div>

---

## About

Lexis is a Streamlit application for asking questions about your own PDF documents. It uses retrieval-augmented generation (RAG): instead of sending a whole document to a language model, Lexis finds the passages most relevant to your question and gives only those to Google Gemini.

**How it works in practice.** You upload one or more PDFs and click **Analyse**. Lexis extracts the text, splits it into overlapping chunks, converts each chunk into an embedding with a Hugging Face model, and stores the vectors in a local FAISS index. When you ask a question, the five most similar chunks are retrieved and passed to Gemini 2.5 Flash together with a prompt that tells it to answer from that context only.

**Why grounding matters.** Restricting the model to retrieved passages makes answers easier to relate back to your documents and gives the model an explicit instruction to say when information is missing. It reduces unsupported answers; it does not eliminate them. See [Answer Accuracy](#4-answer-accuracy-and-hallucination-control).

---

## Features

| Capability | Implementation |
|---|---|
| Multiple PDF upload | Streamlit file uploader, PDF only, several files per session |
| Text extraction | PyPDF2 `PdfReader`, page by page |
| Chunking | `RecursiveCharacterTextSplitter`, 1200 characters with 200 overlap |
| Semantic embeddings | `sentence-transformers/all-MiniLM-L6-v2` via `langchain-huggingface` |
| Vector search | FAISS index saved to `faiss_index/`, top 5 chunks per question |
| Context-restricted answers | Prompt instructs Gemini to use only the retrieved context and return a fixed "not available" sentence otherwise |
| LLM | Google Gemini 2.5 Flash through `langchain-google-genai` (temperature 0.3) |
| Follow-up suggestions | Six short suggested questions per answer; selecting one fills the question box |
| Session history | Questions and answers kept for the session, with a **Clear Session** action |
| CSV export | Download the session as `lexis_session.csv` (question, answer, timestamp, documents) |
| Session overview | Live counters for documents loaded, queries this session and index status |

The API key is entered in the sidebar as a password field; the application does not write it to disk.

---

## Tech Stack

<p align="center">
<img src="assets/tech/python.svg" width="44" height="44" alt="Python">&nbsp;
<img src="assets/tech/streamlit.svg" width="44" height="44" alt="Streamlit">&nbsp;
<img src="assets/tech/langchain.svg" width="44" height="44" alt="LangChain">&nbsp;
<img src="assets/tech/gemini.svg" width="44" height="44" alt="Google Gemini">&nbsp;
<img src="assets/tech/huggingface.svg" width="44" height="44" alt="Hugging Face">&nbsp;
<img src="assets/tech/sentence-transformers.svg" width="44" height="44" alt="Sentence Transformers">&nbsp;
<img src="assets/tech/faiss.svg" width="44" height="44" alt="FAISS">&nbsp;
<img src="assets/tech/pypdf2.svg" width="44" height="44" alt="PyPDF2">&nbsp;
<img src="assets/tech/pandas.svg" width="44" height="44" alt="pandas">
</p>

<p align="center"><sub>Python · Streamlit · LangChain · Google Gemini · Hugging Face · Sentence Transformers · FAISS · PyPDF2 · pandas</sub></p>

<p align="center"><sub>Sentence Transformers, FAISS and PyPDF2 have no logo in the Simple Icons set, so they use a gold lettermark instead of an invented logo.</sub></p>

---

## Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#0B0B0D','primaryColor':'#1B1B21','primaryTextColor':'#F2F2F2','primaryBorderColor':'#D4AF37','lineColor':'#B8860B','secondaryColor':'#15151A','tertiaryColor':'#0B0B0D','clusterBkg':'#101014','clusterBorder':'#34343C','edgeLabelBackground':'#0B0B0D','fontSize':'14px'}}}%%
flowchart TB
    U(["User"]) --> UI["Streamlit interface · app.py"]

    subgraph IDX["1 · Indexing — when you click Analyse"]
        direction LR
        UP["PDF upload"] --> EX["Text extraction<br/>PyPDF2"] --> CH["Chunking<br/>1200 / 200"] --> EM["Embeddings<br/>all-MiniLM-L6-v2"] --> VS[("FAISS index<br/>faiss_index/")]
    end

    subgraph QRY["2 · Querying — for each question"]
        direction LR
        Q["Question"] --> SS["Similarity search<br/>top 5 chunks"] --> G["Gemini 2.5 Flash<br/>context-only prompt"] --> A["Answer<br/>shown in the UI"] --> FU["Follow-up suggestions<br/>second Gemini call"]
    end

    UI --> UP
    VS -.->|"retrieved context"| SS
    UI -.-> Q

    classDef store fill:#1B1B21,stroke:#D4AF37,stroke-width:2px,color:#F2F2F2;
    class VS store;
```

Lexis has two phases that share one local index. **Indexing** runs once per click on Analyse and rewrites `faiss_index/`. **Querying** runs for every question: it embeds the question with the same model, searches the index, and calls Gemini. There is no database, server-side service or other infrastructure; everything runs inside the Streamlit process and the Gemini API call.

---

## How It Works

<p align="center">
<img src="assets/lexis-rag-workflow.gif" alt="Animated Lexis RAG workflow: indexing and querying" width="880">
</p>

| Step | What happens | Where |
|---|---|---|
| 1. Document upload | PDFs are uploaded in the sidebar | `st.file_uploader` |
| 2. Text extraction | Text is read from every page; pages without extractable text are skipped | `get_pdf_text()` |
| 3. Text chunking | Text is split into 1200-character chunks with 200 characters of overlap | `get_text_chunks()` |
| 4. Embedding generation | Each chunk becomes a vector with `all-MiniLM-L6-v2` | `get_vector_store()` |
| 5. Vector indexing | Vectors are stored in FAISS and saved to `faiss_index/` | `get_vector_store()` |
| 6. User query | The user types a question or selects a suggestion | `st.text_input` |
| 7. Context retrieval | The index is loaded and the 5 most similar chunks are returned | `similarity_search(k=5)` |
| 8. Response generation | Gemini 2.5 Flash receives the chunks and the question via a "stuff" QA chain | `get_qa_chain()` |
| 9. Answer display | The answer is rendered, stored in session history, and six follow-ups are requested | `get_keyword_suggestions()` |

---

## Application Walkthrough

<p align="center">
<img src="assets/lexis-application-walkthrough.gif" alt="Lexis interface: API key entry, PDF upload, indexing and the indexed state" width="880">
</p>

Captured from the running application: the dashboard with the API key field, a PDF being uploaded and indexed, and the indexed state (one document, 32 segments, index status *Active*).

---

## Installation

**Requirements:** Python **3.11.9** and a Google Gemini API key.

### 1. Clone and create an environment

```bash
git clone https://github.com/ruturaj-018/Lexis-Document-Intelligence-Platform.git
cd Lexis-Document-Intelligence-Platform
```

Windows:

```bash
py -3.11 -m venv venv
venv\Scripts\activate
```

macOS / Linux:

```bash
python3.11 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirement.txt
```

`requirement.txt` keeps LangChain below 1.0 on purpose: `app.py` uses imports that were removed in LangChain 1.x. See [challenge 3](#3-langchain-and-faiss-compatibility).

The embedding model is downloaded from Hugging Face the first time it is used.

### 3. Get a Gemini API key

Create a key in [Google AI Studio](https://aistudio.google.com/apikey) (see also the [official API key guide](https://ai.google.dev/gemini-api/docs/api-key)). Lexis has no `.env` support; you paste the key into the sidebar each session.

### 4. Run

```bash
streamlit run app.py
```

Open the URL Streamlit prints (normally `http://localhost:8501`), enter your key, upload a PDF, click **Analyse**, then ask a question.

`main.py` is an optional terminal launcher: it creates or reuses a `venv/` folder, installs Streamlit only, and runs `streamlit run app.py`. It does not install the other dependencies, so complete step 2 first.

---

## Requirements Explained

Every package below is imported by `app.py` unless marked otherwise.

| Package | Purpose |
|---|---|
| `streamlit` | Web interface, file upload, session state |
| `langchain` | `RecursiveCharacterTextSplitter`, `load_qa_chain`, `PromptTemplate` |
| `langchain-community` | FAISS vector store integration |
| `langchain-huggingface` | `HuggingFaceEmbeddings` wrapper |
| `sentence-transformers` | Runs the `all-MiniLM-L6-v2` embedding model (loaded through the wrapper, not imported directly) |
| `faiss-cpu` | Vector similarity search backend |
| `langchain-google-genai` | `ChatGoogleGenerativeAI` for Gemini 2.5 Flash |
| `PyPDF2` | PDF text extraction |
| `pandas` | Builds the CSV session export |

`requirement.txt` also lists `torch`, `transformers`, `huggingface-hub`, `protobuf` and `google-ai-generativelanguage`. `app.py` does not import them directly; they support the embedding model and the Gemini client.

---

## Major Development Challenges

<p align="center">
<img src="assets/challenges/challenges-overview.png" alt="Overview of the five challenges: what was addressed and what is still open" width="880">
</p>

Each challenge below has a small diagram of the mechanism involved. Diagrams marked *schematic* illustrate behaviour found in the code and are not to scale; the compatibility diagram shows measured results.

### 1. RAG Pipeline and Document Retrieval

<p align="center">
<img src="assets/challenges/c1-rag-retrieval.gif" alt="Pages are joined without a separator, text is split into overlapping 1200-character chunks, and the top 5 chunks are retrieved" width="880">
</p>

- **Problem.** Getting the right passages back for a question across PDFs with very different layouts.
- **Why it occurs.** `get_pdf_text()` appends each page's text with no separator, so the last word of one page can fuse with the first word of the next. The combined text is then split into chunks that carry no page or file metadata, and retrieval always returns a fixed five chunks regardless of the question.
- **Impact.** Retrieval quality depends on how cleanly PyPDF2 extracts a given PDF. Broad questions may need more than five 1200-character chunks. Answers cannot point back to a page.
- **What was done.** Overlapping chunks (1200 / 200) so sentences straddling a boundary are less likely to be lost, a compact local embedding model, FAISS persistence, and a fixed `k=5`.
- **Earlier experiments.** The repository history contains only the 1200 / 200 configuration; earlier experimental chunk settings were never committed, so they are not documented here.
- **Still open.** Page-aware extraction and metadata, a small set of test questions to evaluate retrieval, and tuning chunk size and `k` against it.

### 2. Gemini API Token Consumption and Cost

<p align="center">
<img src="assets/challenges/c2-gemini-requests.gif" alt="One question triggers two Gemini requests: one for the answer and one for follow-up suggestions" width="880">
</p>

- **Problem.** One question can trigger two Gemini requests.
- **Why it occurs.** The answer call sends the prompt, the question and up to 5 × 1200 characters of retrieved context. A second call, `get_keyword_suggestions()`, then asks Gemini for six follow-up suggestions from the question and the first 600 characters of the answer.
- **Impact.** Request count and latency per question roughly double, and both requests count against the API key's rate limits and billing. No token totals or costs have been measured for this project, so none are stated here.
- **What was done.** The suggestion prompt is kept small (answer truncated to 600 characters, JSON-only output), and a failed suggestion call is swallowed so it cannot break the answer.
- **Still open.** Make suggestions optional or on demand, cache results per question, or derive suggestions without a second model call; record `usage_metadata` to measure real consumption.

### 3. LangChain and FAISS Compatibility

<p align="center">
<img src="assets/challenges/c3-version-compatibility.gif" alt="Measured import results: three legacy imports resolve on langchain 0.3.30 and fail on langchain 1.5.2" width="880">
</p>

- **Problem.** The LangChain ecosystem was split into several packages and moved APIs between major versions.
- **Why it occurs.** `app.py` imports from three legacy modules: `langchain.text_splitter`, `langchain.chains` (for `load_qa_chain`) and `langchain.prompts`. With the committed, unpinned `requirement.txt` and a fresh Python 3.11 environment, pip resolves LangChain 1.5.2, and all three imports fail with `ModuleNotFoundError`. The requirements file also contains lines pip cannot parse.
- **Impact.** A new user following the original setup could not start the app.
- **What was done.** `requirement.txt` was corrected: the invalid lines were removed and the LangChain packages were bounded below 1.0. Verified on Python 3.11 that `langchain<1.0` (0.3.30), `langchain-community` 0.3.31, `langchain-google-genai` 2.1.12 and `langchain-huggingface` 0.3.1 import cleanly, pass `pip check`, round-trip a FAISS index through `save_local` / `load_local`, and construct the QA chain. That test used a stand-in embedding and a dummy key; it did not download the Hugging Face model or call Gemini. FAISS loading uses `allow_dangerous_deserialization=True`, and the same embedding model is used to save and load so vector dimensions match.
- **Still open.** Exact version pins or a lock file (the current bounds are ranges), and migrating off `load_qa_chain`, which LangChain reports as deprecated.

### 4. Answer Accuracy and Hallucination Control

<p align="center">
<img src="assets/challenges/c4-grounding.gif" alt="The prompt restricts Gemini to retrieved context with a fixed fallback reply, but this is not enforced by code" width="880">
</p>

- **Problem.** A language model can produce fluent statements that the uploaded documents do not support.
- **Why it occurs.** The model has broad prior knowledge, and if retrieval misses the relevant chunk it may answer from that knowledge instead.
- **Impact.** Users cannot always tell whether an answer came from their document.
- **What was done.** The prompt tells Gemini to use only the provided context, to reply "This detail is not available within the uploaded documents." when the context lacks the answer, and never to fabricate. Temperature is 0.3.
- **Limitations.** A prompt is an instruction, not an enforcement mechanism, and Lexis performs no check that an answer is actually supported by the retrieved text.
- **Still open.** Page-level source citations, showing the retrieved chunks next to the answer, and a retrieval evaluation set. None of these exist today.

### 5. Streamlit Session Management and Repeated Processing

<p align="center">
<img src="assets/challenges/c5-streamlit-reruns.gif" alt="Each Streamlit rerun reloads the embedding model and FAISS index and may repeat both Gemini calls, while session state persists" width="880">
</p>

- **Problem.** Streamlit re-runs the whole script on every interaction, which repeats expensive work.
- **Why it occurs.** From reading the code: `HuggingFaceEmbeddings(...)` is constructed and `FAISS.load_local(...)` is called inside the query block on every run, with no caching. The query block also runs whenever the question box is non-empty, so a rerun triggered by another control can repeat retrieval and both Gemini calls and append another history entry. This is inferred from the code and has not been profiled.
- **Impact.** Extra latency and extra API requests.
- **What was done.** `st.session_state` holds the conversation history, the latest suggestions, the prefilled question and the `processed` flag, so history and the indexed state survive reruns, and **Clear Session** resets them.
- **Still open.** Cache the embedding model and loaded index (for example with `st.cache_resource`), trigger queries only on explicit submit, and keep one index per session instead of a single shared `faiss_index/` folder.

---

## Known Limitations

- **Text-based PDFs only.** There is no OCR in the code. Pages with no extractable text are skipped, and handling for a PDF with no extractable text at all has not been tested.
- **No source citations.** Chunks carry no page or file metadata.
- **Fixed retrieval.** Always five chunks, with no relevance threshold.
- **Two Gemini requests per question** (answer and follow-up suggestions).
- **Single provider.** Only Google Gemini is implemented. The banner printed by `main.py` mentions other capabilities that `app.py` does not implement.
- **Local pickle-based index.** FAISS loading enables `allow_dangerous_deserialization`. This is reasonable for an index Lexis wrote itself, but you should not load an index from an untrusted source. This is a caution, not a confirmed vulnerability.
- **One shared index folder.** Each Analyse overwrites `faiss_index/`, so concurrent sessions would share it (inferred from the code; untested). The `faiss_index/` committed to the repository is generated data and is replaced the first time you click Analyse.
- **In-memory history.** Conversation history lives in the Streamlit session; use the CSV export to keep it.
- **Large documents.** Indexing time and memory use on large PDFs have not been measured.
- **No automated tests** in the repository.

---

## Future Improvements

None of the following is implemented yet.

- [ ] Page-level source citations and display of retrieved passages
- [ ] Retrieval evaluation with a fixed question set
- [ ] Cached embedding model and index loading
- [ ] Optional or on-demand follow-up suggestions to cut Gemini requests
- [ ] Exact version pins or a lock file for `requirement.txt`
- [ ] Migration from `load_qa_chain` to current LangChain APIs
- [ ] Better PDF extraction (page separators) and OCR for scanned documents
- [ ] Stronger error handling for empty or unreadable PDFs
- [ ] Per-session indexes and query-on-submit behaviour
- [ ] Automated tests and basic usage / latency logging
- [ ] Configuration through environment variables

---

## Project Structure

```text
Lexis-Document-Intelligence-Platform/
├── app.py                              # Streamlit application: UI and the full RAG pipeline
├── main.py                             # Optional terminal launcher (venv + Streamlit, then runs app.py)
├── requirement.txt                     # Dependencies (LangChain kept below 1.0)
├── LICENSE                             # Apache License 2.0
├── faiss_index/                        # Generated FAISS index, rewritten on every Analyse
├── assets/
│   ├── lexis-intro-optimized.gif       # README hero animation
│   ├── lexis-rag-workflow.gif          # Indexing and querying workflow animation
│   ├── lexis-application-walkthrough.gif  # Captures of the running interface
│   ├── lexis-footer.gif                # Closing banner
│   ├── challenges/                     # Overview card and one diagram per challenge
│   └── tech/                           # Technology tiles used in the Tech Stack section
└── README.md
```

---

## License

Released under the [Apache License 2.0](LICENSE).

---

## Author

**Ruturaj Shital Mankapure** — [github.com/ruturaj-018](https://github.com/ruturaj-018)

Repository: [Lexis-Document-Intelligence-Platform](https://github.com/ruturaj-018/Lexis-Document-Intelligence-Platform)

<p align="center">
<img src="assets/lexis-footer.gif" alt="Lexis — Turn complex documents into meaningful answers" width="880">
</p>

<p align="center"><sub><a href="#lexis">Back to top</a></sub></p>
