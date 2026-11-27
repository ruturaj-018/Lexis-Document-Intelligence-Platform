# <!--

# &#x20; OWNER ACTION NEEDED (this block is invisible on GitHub):

# &#x20; The repository currently contains NO screenshots and NO intro / walkthrough GIFs.

# &#x20; Places that need your files are marked "OWNER TO ADD". Uncomment the <img> tags once the files exist at the stated paths.

# \-->

# 

# <div align="center">

# 

# \# ◈ LEXIS

# \### DOCUMENT INTELLIGENCE PLATFORM

# 

# \*"Turn Your Documents Into Intelligent Insights."\*

# 

# <!-- OWNER TO ADD: assets/lexis-intro.gif (cinematic introduction)

# <p align="center">

# &#x20; <img src="assets/lexis-intro.gif" width="100%" alt="Lexis Cinematic Introduction">

# </p>

# \-->

# 

# \*\*Upload PDFs. Ask questions in plain English. Get answers grounded in your own documents.\*\*

# 

# !\[Python](https://img.shields.io/badge/Python-3.11.9-D4AF37?style=flat-square\&labelColor=0c0c0e)

# !\[LLM](https://img.shields.io/badge/LLM-Gemini%202.5%20Flash-D4AF37?style=flat-square\&labelColor=0c0c0e)

# !\[Vector Store](https://img.shields.io/badge/Vector%20Store-FAISS-D4AF37?style=flat-square\&labelColor=0c0c0e)

# !\[UI](https://img.shields.io/badge/UI-Streamlit-D4AF37?style=flat-square\&labelColor=0c0c0e)

# 

# </div>

# 

# Lexis is an independently developed document intelligence platform. It reads your PDF files, indexes their content, and answers natural-language questions using Retrieval-Augmented Generation (RAG) with Google Gemini 2.5 Flash.

# 

# \---

# 

# \## About Lexis

# 

# Finding one specific detail inside long PDFs usually means scrolling, searching for exact keywords, and hoping the wording matches. Lexis removes that friction: you upload one or more PDFs, click \*\*Analyse\*\*, and ask a question the way you would ask a colleague.

# 

# \*\*How it works, in plain language\*\*

# 

# 1\. Lexis extracts the text from your PDFs and splits it into overlapping pieces ("chunks").

# 2\. Each chunk is converted into a numerical representation of its meaning (an "embedding") and stored in a FAISS index.

# 3\. When you ask a question, Lexis finds the five chunks whose meaning is closest to your question.

# 4\. Only those chunks are handed to Gemini 2.5 Flash, which is instructed to answer \*using only that context\*. If the answer is not there, it is told to say so.

# 

# This approach is called \*\*Retrieval-Augmented Generation (RAG)\*\*. The model is not asked to "remember" your documents; it is shown the relevant passages at question time.

# 

# \---

# 

# \## Key Features

# 

# | Feature | Description |

# |---|---|

# | \*\*Multiple PDF uploads\*\* | Index several PDFs together in a single session. |

# | \*\*PDF text extraction\*\* | Text is read page by page with PyPDF2. |

# | \*\*Recursive text chunking\*\* | LangChain's `RecursiveCharacterTextSplitter`, chunk size 1200, overlap 200. |

# | \*\*Semantic embeddings\*\* | Hugging Face `sentence-transformers/all-MiniLM-L6-v2`. |

# | \*\*FAISS vector indexing\*\* | Chunk embeddings are stored in a FAISS index, saved to `faiss\_index/`. |

# | \*\*Similarity-based retrieval\*\* | The top 5 most similar chunks are retrieved per question. |

# | \*\*Contextual question answering\*\* | A LangChain QA chain (`stuff` type) passes the chunks to Gemini 2.5 Flash. |

# | \*\*Grounded-answer prompt\*\* | Gemini is told to answer only from context, or reply: \*"This detail is not available within the uploaded documents."\* |

# | \*\*Six follow-up suggestions\*\* | A second Gemini request proposes six short follow-up questions or keywords. |

# | \*\*Conversation history\*\* | Questions and answers are kept in the Streamlit session. |

# | \*\*CSV export\*\* | Download the session log (question, answer, timestamp, documents) as `lexis\_session.csv`. |

# | \*\*Dark Streamlit interface\*\* | Custom black-and-gold styling. |

# 

# \---

# 

# \## Technology Stack

# 

# > \*\*Note on the icons:\*\* the Python, Streamlit, Google Gemini, LangChain, Hugging Face and Pandas marks are drawn from the official \[Simple Icons](https://simpleicons.org/) paths, restyled as gold-on-dark tiles with a drop shadow. They are \*3D-inspired flat tiles, not genuine 3D renders\*. FAISS, Sentence Transformers and PyPDF2 have no logo in that set, so they use clearly labelled monogram tiles instead of invented logos. Swap in official artwork or real 3D renders if you have them.

# 

# <table align="center">

# &#x20; <tr>

# &#x20;   <td align="center" width="180"><img src="assets/tech/python.svg" width="96" alt="Python"><br><b>Python 3.11.9</b><br><sub>Language and runtime</sub></td>

# &#x20;   <td align="center" width="180"><img src="assets/tech/streamlit.svg" width="96" alt="Streamlit"><br><b>Streamlit</b><br><sub>Web interface</sub></td>

# &#x20;   <td align="center" width="180"><img src="assets/tech/gemini.svg" width="96" alt="Google Gemini"><br><b>Gemini 2.5 Flash</b><br><sub>Answer and suggestion generation</sub></td>

# &#x20; </tr>

# &#x20; <tr>

# &#x20;   <td align="center" width="180"><img src="assets/tech/langchain.svg" width="96" alt="LangChain"><br><b>LangChain</b><br><sub>Chunking, vector-store wrapper, QA chain</sub></td>

# &#x20;   <td align="center" width="180"><img src="assets/tech/huggingface.svg" width="96" alt="Hugging Face"><br><b>Hugging Face</b><br><sub>Hosts the <code>all-MiniLM-L6-v2</code> embedding model</sub></td>

# &#x20;   <td align="center" width="180"><img src="assets/tech/faiss.svg" width="96" alt="FAISS"><br><b>FAISS</b><br><sub>Vector index and similarity search</sub></td>

# &#x20; </tr>

# &#x20; <tr>

# &#x20;   <td align="center" width="180"><img src="assets/tech/sentence-transformers.svg" width="96" alt="Sentence Transformers"><br><b>Sentence Transformers</b><br><sub>Runs the embedding model</sub></td>

# &#x20;   <td align="center" width="180"><img src="assets/tech/pypdf2.svg" width="96" alt="PyPDF2"><br><b>PyPDF2</b><br><sub>PDF text extraction</sub></td>

# &#x20;   <td align="center" width="180"><img src="assets/tech/pandas.svg" width="96" alt="Pandas"><br><b>Pandas</b><br><sub>Builds the CSV session export</sub></td>

# &#x20; </tr>

# </table>

# 

# \---

# 

# \## System Architecture

# 

# ```mermaid

# %%{init: {'theme':'base','themeVariables':{'primaryColor':'#1a1a1e','primaryTextColor':'#f3e2b3','primaryBorderColor':'#d4af37','lineColor':'#d4af37','secondaryColor':'#0c0c0e','tertiaryColor':'#0c0c0e','fontFamily':'Georgia, serif'}}}%%

# flowchart TD

# &#x20;   subgraph IDX\["Indexing: runs when you click Analyse"]

# &#x20;       A\["PDF Upload"] --> B\["PyPDF2 Text Extraction"]

# &#x20;       B --> C\["LangChain Text Chunking<br/>size 1200 · overlap 200"]

# &#x20;       C --> D\["Hugging Face Embeddings<br/>all-MiniLM-L6-v2"]

# &#x20;       D --> E\[("FAISS Vector Index<br/>saved to faiss\_index/")]

# &#x20;   end

# &#x20;   subgraph QRY\["Querying: runs on every question"]

# &#x20;       F\["User Question"] --> G\["FAISS Similarity Search"]

# &#x20;       E --> G

# &#x20;       G --> H\["Top 5 Relevant Chunks"]

# &#x20;       H --> I\["LangChain QA Chain"]

# &#x20;       I --> J\["Google Gemini 2.5 Flash"]

# &#x20;       J --> K\["Contextual Answer"]

# &#x20;   end

# &#x20;   K -.->|"separate Gemini request"| L\["6 Follow-up Suggestions"]

# ```

# 

# \### Step-by-step RAG workflow

# 

# | # | Stage | What happens |

# |---|---|---|

# | 1 | \*\*PDF Upload\*\* | You upload one or more PDFs in the sidebar. |

# | 2 | \*\*PyPDF2 text extraction\*\* | Text is extracted from every page that contains selectable text. |

# | 3 | \*\*LangChain text chunking\*\* | The text is split into chunks of up to 1200 characters, each overlapping the previous one by 200 so sentences at boundaries are not lost. |

# | 4 | \*\*Hugging Face embeddings\*\* | Each chunk becomes a vector with `all-MiniLM-L6-v2`. Similar meanings produce nearby vectors. |

# | 5 | \*\*FAISS vector indexing\*\* | The vectors are stored in a FAISS index and saved locally to `faiss\_index/`. |

# | 6 | \*\*User question\*\* | You type a question in the main panel. |

# | 7 | \*\*FAISS similarity search\*\* | The question is embedded with the same model and compared against the index. |

# | 8 | \*\*Top 5 chunks\*\* | The five closest chunks are retrieved (`k=5`). |

# | 9 | \*\*LangChain QA chain\*\* | The chunks and your question are inserted into a prompt (chain type `stuff`). |

# | 10 | \*\*Gemini 2.5 Flash\*\* | The model answers at temperature 0.3, restricted to the supplied context. |

# | 11 | \*\*Contextual answer\*\* | The answer is shown and appended to the session history. |

# | + | \*\*Follow-ups\*\* | A \*second\* Gemini request (temperature 0.5) receives the question and the first 600 characters of the answer and returns six suggestions. |

# 

# \### Cinematic workflow

# 

# <p align="center">

# &#x20; <img src="assets/lexis-workflow-cinematic.gif" width="100%" alt="Animated Lexis RAG workflow: PDFs, extraction, embeddings, FAISS, question, retrieval, Gemini answer, Lexis brand">

# </p>

# 

# \*The GIF is a stylised illustration of the pipeline above, not a recording of the running application.\*

# 

# \---

# 

# \## Application Walkthrough

# 

# <!-- OWNER TO ADD: assets/lexis-application-walkthrough.gif (landing-page walkthrough)

# <p align="center">

# &#x20; <img src="assets/lexis-application-walkthrough.gif" width="100%" alt="Lexis application walkthrough">

# </p>

# \-->

# 

# > 🔧 \*\*Placeholder:\*\* the application walkthrough GIF has not been added to the repository yet. Place it at `assets/lexis-application-walkthrough.gif` and uncomment the block above.

# 

# \### Screenshots

# 

# > 🔧 \*\*Placeholders:\*\* no screenshots exist in the repository. Add real captures at the paths below and uncomment each `<img>` line. Screenshots are intentionally not fabricated.

# 

# | Step | Screen | File to add | Caption (once added) |

# |---|---|---|---|

# | 1 | Main dashboard | `assets/screenshots/01-dashboard.png` | The Lexis interface before any documents are loaded. |

# | 2 | PDF upload | `assets/screenshots/02-upload.png` | PDFs selected in the sidebar, alongside the Google AI API key field. |

# | 3 | Document processing | `assets/screenshots/03-processing.png` | The "Indexing corpus…" spinner while chunks are embedded. |

# | 4 | Indexing completed | `assets/screenshots/04-indexed.png` | Success message showing document and segment counts. |

# | 5 | Question and answer | `assets/screenshots/05-answer.png` | A question with its contextual answer. |

# | 6 | Follow-up suggestions | `assets/screenshots/06-followups.png` | Six AI-generated follow-up chips below the answer. |

# 

# <!-- OWNER TO ADD, one per row above:

# <p align="center"><img src="assets/screenshots/01-dashboard.png" width="90%" alt="Main dashboard"></p>

# \-->

# 

# \---

# 

# \## Installation and Setup

# 

# \*\*Required Python version: 3.11.9 only.\*\*

# 

# > ⚠️ \*\*Known issue in `requirement.txt` (unfixed; owner to correct).\*\* As committed, the file contains lines that `pip` cannot parse, so `pip install -r requirement.txt` is expected to fail until they are fixed:

# > - `python --version 3.11.9` (a note, not a package)

# > - `langchain-google genai` (should be `langchain-google-genai`; the space splits it)

# > - `pip install -r requirements.txt` (a command, not a package; it also names a different file)

# >

# > This README does not change your dependencies. Fix those lines, then follow the steps below.

# 

# \*\*1. Clone and enter the project\*\*

# 

# ```bash

# git clone https://github.com/ruturaj-018/Lexis-Document-Intelligence-Platform.git

# cd Lexis-Document-Intelligence-Platform

# ```

# 

# \*\*2. Create a virtual environment\*\* (with Python 3.11.9)

# 

# ```bash

# python -m venv venv

# ```

# 

# \*\*3. Activate it\*\*

# 

# Windows:

# ```bash

# venv\\Scripts\\activate

# ```

# macOS / Linux:

# ```bash

# source venv/bin/activate

# ```

# 

# \*\*4. Install requirements\*\* (the file is named `requirement.txt`, singular)

# 

# ```bash

# python -m pip install --upgrade pip

# pip install -r requirement.txt

# ```

# 

# \*\*5. Get a Gemini API key\*\*

# 

# Create a key in \[Google AI Studio](https://aistudio.google.com/apikey). Lexis does not read a `.env` file or environment variable in `app.py`; you paste the key into the \*\*Google AI API Key\*\* field in the sidebar at runtime. Never commit your key.

# 

# \*\*6. Run the app\*\*

# 

# ```bash

# streamlit run app.py

# ```

# 

# \*\*Using it:\*\* enter your API key, upload PDFs, click \*\*Analyse\*\*, then ask questions.

# 

# \*\*Alternative launcher:\*\* `python main.py` shows a terminal banner, creates `venv/` if missing, installs only Streamlit into it if absent, then runs `streamlit run app.py`. It does \*not\* install the rest of `requirement.txt`, so use the manual steps above for a first-time setup.

# 

# \---

# 

# \## Requirements Explained

# 

# Taken from the actual `requirement.txt`. "Needs verification" means the package is listed but is not imported in `app.py`.

# 

# | Package | Role |

# |---|---|

# | `streamlit` | Web interface. |

# | `langchain` | Text splitter, QA chain and prompt template used in `app.py`. |

# | `langchain-core` | Core LangChain abstractions (dependency of the other LangChain packages). |

# | `langchain-community` | Provides the FAISS vector-store wrapper. |

# | `langchain-google-genai` | Connects LangChain to Gemini (`ChatGoogleGenerativeAI`). Written `langchain-google genai` in the file (see known issue). |

# | `langchain-huggingface` | `HuggingFaceEmbeddings` wrapper. |

# | `faiss-cpu` | CPU build of FAISS for vector search. |

# | `PyPDF2` | PDF text extraction. |

# | `pandas` | Builds the CSV session export. |

# | `sentence-transformers` | Loads and runs `all-MiniLM-L6-v2`. |

# | `transformers` | Model-loading library required by Sentence Transformers. Not imported directly in `app.py`. |

# | `torch` | Deep-learning backend for the embedding model. |

# | `torchvision`, `torchaudio` | Not used by `app.py`. \*\*Needs verification\*\*; likely removable. |

# | `accelerate` | Not used by `app.py`. \*\*Needs verification.\*\* |

# | `huggingface-hub` | Downloads the embedding model from Hugging Face. |

# | `protobuf` | Serialisation dependency of Google client libraries. \*\*Needs verification.\*\* |

# | `google-ai-generativelanguage` | Google's low-level Generative Language client. \*\*Needs verification.\*\* |

# | `wikipedia` | Not used by `app.py`. \*\*Needs verification.\*\* |

# 

# Versions are not pinned (see Challenge 3).

# 

# \---

# 

# \## Five Major Development Challenges

# 

# \### Challenge 1: RAG Pipeline and Document Retrieval

# 

# \- \*\*Problem encountered:\*\* Turning raw PDFs into reliably retrievable knowledge. Extraction can return little or no text, chunk boundaries can split an idea, and retrieval can return passages that are close in wording but not the best answer.

# \- \*\*Why it happened:\*\* PDFs store layout, not meaning; `extract\_text()` returns nothing for scanned pages. Fixed-size chunking cannot know where an idea ends, and a small embedding model plus plain top-k search has no re-ranking.

# \- \*\*What was implemented:\*\* PyPDF2 extraction (empty pages skipped) → `RecursiveCharacterTextSplitter` (1200 / 200) → `all-MiniLM-L6-v2` embeddings → FAISS index saved to `faiss\_index/` → top-5 similarity search.

# \- \*\*Remaining improvements (proposed, not implemented):\*\* OCR for scanned PDFs; page text is currently concatenated without page or document markers, so adding per-page metadata would enable citations; retrieval-quality evaluation; re-ranking.

# 

# \### Challenge 2: Gemini API Token Consumption and Cost

# 

# \- \*\*Problem encountered:\*\* Every question consumes API tokens and quota.

# \- \*\*Why it happened:\*\* A typical question makes \*\*two\*\* Gemini calls: one for the answer (five chunks of up to 1200 characters plus the question), and a second for the six follow-up suggestions, which receives the first 600 characters of the answer.

# \- \*\*What was implemented:\*\* The suggestion prompt is limited to a 600-character answer excerpt, and the suggestion call is wrapped so a failure returns no chips instead of breaking the answer.

# \- \*\*Remaining improvements (proposed, not implemented):\*\* make suggestions optional; cache repeated questions; reduce retrieved context where possible; add token and usage tracking. No cost figures are claimed here because none have been measured.

# 

# \### Challenge 3: LangChain and FAISS Compatibility

# 

# \- \*\*Problem encountered:\*\* LangChain has been reorganised repeatedly; import paths and class locations differ between versions (for example, embeddings and vector stores now live in separate `langchain-community` / `langchain-huggingface` packages).

# \- \*\*Why it happened:\*\* The ecosystem moves fast, and `requirement.txt` pins no versions, so a fresh install may resolve to different releases than the ones the code was written against. `app.py` imports `langchain.text\_splitter`, `langchain.chains.question\_answering.load\_qa\_chain` and `langchain.prompts`, which are legacy paths and are likely to break on newer major versions (unverified).

# \- \*\*What was implemented:\*\* Embeddings now come from `langchain\_huggingface.HuggingFaceEmbeddings`, constructed directly in `get\_vector\_store()` and again at query time, and the index is loaded with `FAISS.load\_local(...)`. An earlier version reportedly referenced an undefined `load\_embeddings()`; that function does not appear in the current source or in the public commit history, so this detail is \*\*unverified\*\* and should be confirmed by the owner.

# \- \*\*Remaining improvements (proposed, not implemented):\*\* pin exact versions, fix the malformed lines in `requirement.txt`, and add a compatibility test that builds an index and answers one query on a clean environment.

# 

# \### Challenge 4: Answer Accuracy and Hallucination Control

# 

# \- \*\*Problem encountered:\*\* Language models can produce fluent answers that the documents do not support, and the retrieved chunks may simply not contain the answer.

# \- \*\*Why it happened:\*\* A generative model fills gaps by default; retrieval returns the \*nearest\* chunks even when none are relevant.

# \- \*\*What was implemented:\*\* The QA prompt instructs Gemini to use only the provided context, never fabricate, and otherwise reply \*"This detail is not available within the uploaded documents."\* Temperature is set to 0.3.

# \- \*\*Remaining improvements (proposed, not implemented):\*\* source citations with page references, a relevance-score threshold before calling the model, and a retrieval evaluation set. A prompt instruction reduces, but does not eliminate, unsupported answers.

# 

# \### Challenge 5: Streamlit Session Management and Repeated Processing

# 

# \- \*\*Problem encountered:\*\* Streamlit re-runs the whole script on each interaction, which can cause repeated work and lost state.

# \- \*\*Why it happened:\*\* Streamlit has no persistent process state by default; ordinary variables reset on every rerun.

# \- \*\*What was implemented:\*\* `st.session\_state` stores `conversation\_history`, `last\_keywords`, `prefill\_question` and a `processed` flag; \*\*Clear Session\*\* resets them. Indexing runs only when \*\*Analyse\*\* is clicked.

# \- \*\*Remaining improvements (proposed, not implemented):\*\* the embedding model is re-initialised and the FAISS index is re-loaded from disk on every question. Caching them with `st.cache\_resource` would avoid this. The index in `faiss\_index/` is also a single shared folder overwritten on each Analyse; per-session index storage would be cleaner.

# 

# \---

# 

# \## Known Limitations

# 

# \- Scanned or image-only PDFs yield no text (no OCR).

# \- No page-level source citations.

# \- One global index folder (`faiss\_index/`) is overwritten on each Analyse.

# \- Embedding model and index are reloaded for every question.

# \- Two Gemini calls per question, with no usage monitoring.

# \- Conversation history lives only in the browser session (lost on refresh), apart from manual CSV export.

# \- The index is loaded with `allow\_dangerous\_deserialization=True`. That is acceptable for an index you built yourself, but never load an index file from an untrusted source.

# \- The committed `faiss\_index/` files are generated data; confirm they do not contain document text you do not want public.

# \- `requirement.txt` has malformed lines and unpinned versions.

# \- No automated tests are present.

# 

# \## Future Improvements

# 

# \*All items below are \*\*proposed\*\*, not implemented.\*

# 

# OCR for scanned PDFs · improved retrieval and re-ranking · page-level citations · token monitoring · API cost optimisation · embedding caching · FAISS index reuse · better error handling · persistent conversation storage · automated tests · safer handling of stored vector indexes.

# 

# \---

# 

# \## Project Structure

# 

# ```text

# Lexis-Document-Intelligence-Platform/

# ├── app.py               # Streamlit application: UI, RAG pipeline, Gemini calls

# ├── main.py              # Terminal launcher: banner, venv check, starts Streamlit

# ├── requirement.txt      # Dependency list (see known issue above)

# ├── README.md            # This file

# ├── faiss\_index/         # Generated FAISS index

# │   ├── index.faiss

# │   └── index.pkl

# └── assets/              # README media

# &#x20;   ├── lexis-workflow-cinematic.gif

# &#x20;   └── tech/            # Technology tile SVGs

# ```

# 

# Still to be added by the owner: `assets/lexis-intro.gif`, `assets/lexis-application-walkthrough.gif`, `assets/screenshots/`.

# 

# \---

# 

# \## Author and Repository

# 

# \*\*Author:\*\* Ruturaj Shital

# \*\*GitHub:\*\* \[github.com/ruturaj-018](https://github.com/ruturaj-018) (repository owner)

# \*\*Repository:\*\* \[Lexis-Document-Intelligence-Platform](https://github.com/ruturaj-018/Lexis-Document-Intelligence-Platform)

# 

# \## Acknowledgements

# 

# Lexis is built on \[Streamlit](https://streamlit.io), \[LangChain](https://www.langchain.com), \[FAISS](https://github.com/facebookresearch/faiss), \[Hugging Face](https://huggingface.co) and \[Sentence Transformers](https://www.sbert.net), \[PyPDF2](https://pypdf2.readthedocs.io), \[Pandas](https://pandas.pydata.org) and \[Google Gemini](https://ai.google.dev). Technology marks are from \[Simple Icons](https://simpleicons.org) and remain the property of their respective owners.

