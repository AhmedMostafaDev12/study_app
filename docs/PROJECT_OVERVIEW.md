# PDF Study Assistant: Project Overview

A web app for studying from your own PDFs. You upload a PDF, then chat with an AI about it. The AI can:

- **answer questions** using only the PDF's content, with page citations,
- **summarize** the whole document or chosen pages (brief / medium / detailed),
- **generate a multiple-choice quiz**, which the app turns into an interactive quiz page with scoring.

It is a classic **RAG (Retrieval-Augmented Generation)** app driven by a small **LangGraph tool-calling agent**.

| Part | Folder | Stack |
|---|---|---|
| Frontend | `client/` | React 19, Vite 7, React Router 7, Tailwind CSS 4, axios, react-markdown, lucide icons |
| Backend | `server/server_apps/` | FastAPI, LangChain, LangGraph, Google Gemini (`langchain-google-genai`), ChromaDB, HuggingFace `all-mpnet-base-v2` embeddings, PyMuPDF |
| Deploy (as configured) | `client/vercel.json`, `server/Dockerfile`, `server/procfile` | Frontend on Vercel, backend on Railway |

Detailed docs:
- [CLIENT.md](CLIENT.md): every file in the React app
- [SERVER.md](SERVER.md): the three backend files (`FastAPI_app.py`, `Document.py`, `LangGraph_tool.py`)

---

## 1. System architecture

```mermaid
flowchart LR
    subgraph Browser["Browser — React app (client/)"]
        UI["Pages<br/>Home · Library · Study · Quiz"]
        CTX["AppContext<br/>(global state)"]
        LS[("localStorage<br/>chat history per doc")]
        API["services/api.js<br/>(axios)"]
        SSE["services/streamService.js<br/>(fetch + SSE reader)"]
        QZ["services/quizService.js<br/>(parse quiz text)"]
        UI <--> CTX
        CTX <--> LS
        UI --> API
        UI --> SSE
        UI --> QZ
    end

    subgraph Server["FastAPI backend (server/server_apps/)"]
        FA["FastAPI_app.py<br/>routes + SSE streaming"]
        DP["Document.py<br/>DocumentProcessor"]
        LG["LangGraph_tool.py<br/>agent + 3 tools"]
        MEM[("MemorySaver<br/>(RAM, per checkpoint_id)")]
        FA --> DP
        FA --> LG
        LG --> DP
        LG --> MEM
    end

    subgraph Disk["Local disk (server_apps/)"]
        UP[("uploads/<br/>{doc_id}.pdf + {doc_id}.txt")]
        DB[("db/chroma_{doc_id}/<br/>one Chroma store per PDF")]
    end

    HF["HuggingFace model<br/>all-mpnet-base-v2<br/>(runs locally, CPU)"]
    GEM["Google Gemini API<br/>(needs GOOGLE_API_KEY)"]

    API -- "POST /upload_pdf<br/>GET /documents<br/>DELETE /documents/{id}" --> FA
    SSE -- "POST /chat (text/event-stream)" --> FA
    DP --> UP
    DP --> DB
    DP --> HF
    LG --> GEM
```

**Key design points**

- **One vector store per PDF.** Each upload gets a UUID `doc_id`, and its chunks live in their own Chroma folder `db/chroma_{doc_id}`. No database server is needed; everything is files on disk.
- **The embeddings run locally** (sentence-transformers on CPU, downloaded from HuggingFace the first time, ~420 MB). **Only the chat LLM is a paid/remote API** (Gemini).
- **No user accounts.** Every visitor sees and can delete every document.
- **Chat memory lives in two places:** the server keeps the LangGraph conversation in RAM (keyed by `checkpoint_id`), and the browser keeps the visible messages + `checkpoint_id` in `localStorage`. A server restart wipes the server side but not the browser side (see §6).

---

## 2. Flow: uploading a PDF

```mermaid
sequenceDiagram
    actor U as User
    participant FU as FileUpload.jsx
    participant FA as FastAPI /upload_pdf
    participant DP as DocumentProcessor
    participant HF as Embeddings (local)
    participant C as Chroma (disk)

    U->>FU: drop / pick a .pdf (≤ 50 MB, checked in browser)
    FU->>FA: multipart POST file
    FA->>FA: new doc_id = uuid4()
    FA->>FA: save uploads/{doc_id}.pdf and {doc_id}.txt (original name)
    FA->>DP: process_pdf(path, doc_id)
    DP->>DP: PyMuPDFLoader → 1 Document per page
    DP->>DP: RecursiveCharacterTextSplitter (1500 chars, 200 overlap)
    DP->>HF: embed every chunk (768-dim vectors)
    DP->>C: Chroma.from_documents → db/chroma_{doc_id}
    DP-->>FA: {doc_id, status:"created", total_pages, chunks}
    FA-->>FU: same + filename
    FU-->>U: navigate to /study with this document
```

## 3. Flow: chatting (questions, summaries, quizzes)

```mermaid
sequenceDiagram
    actor U as User
    participant CI as ChatInterface.jsx
    participant FA as FastAPI /chat
    participant G as LangGraph graph
    participant LLM as Gemini
    participant T as Tool (search / summary / quiz)
    participant C as Chroma

    U->>CI: types a message
    CI->>FA: POST {message, doc_id, checkpoint_id|null}
    alt first message of conversation
        FA-->>CI: data: {"type":"checkpoint","checkpoint_id":...}
    end
    FA->>G: astream_events(messages=[HumanMessage], doc_id), thread_id=checkpoint_id
    G->>LLM: system prompt + history + message (tools bound)
    LLM-->>G: tool_call e.g. search_document_tool(query=...)
    FA-->>CI: data: {"type":"tool_start","action":"Searching document..."}
    G->>T: run tool (doc_id injected)
    T->>C: MMR similarity search (k = 8 / 10 / 12)
    C-->>T: chunks + page numbers
    T-->>G: ToolMessage (chunks, or chunks + instructions)
    G->>LLM: history + tool result
    loop token by token
        LLM-->>FA: chunk
        FA-->>CI: data: {"type":"content","content":"..."}
    end
    FA-->>CI: data: {"type":"end"}
    opt message looked like a quiz request
        CI->>CI: parseQuizFromAI(fullResponse) → validateQuiz
        CI->>CI: setQuizData, navigate to /quiz after 1.5 s
    end
```

## 4. The agent (LangGraph)

The agent is a two-node loop: a **ReAct-style tool-calling agent**.

```mermaid
stateDiagram-v2
    [*] --> agent
    agent --> tools: last message has tool_calls
    agent --> [*]: no tool_calls (final answer)
    tools --> agent: ToolMessage(s) appended

    state agent {
        direction LR
        a1: SystemMessage (doc_id + rules)
        a2: + full chat history
        a3: Gemini with 3 tools bound
        a1 --> a2
        a2 --> a3
    }
    state tools {
        direction LR
        t1: search_document_tool<br/>k=8, returns raw chunks
        t2: generate_summary_tool<br/>k=10, chunks + "summarize like this"
        t3: generate_quiz_tool<br/>k=12, chunks + strict quiz format
    }
```

| Node / piece | What it does |
|---|---|
| `AgentState` | `messages` (appended with `add_messages`), `doc_id`, `task_type` (unused) |
| `agent` node | Prepends a system prompt naming the current `doc_id` and when to use each tool, calls `gemini-2.0-flash-exp` (temperature 0.7) with the tools bound |
| `should_continue` | If the model asked for tools → `tools`, else → `END` |
| `tools` node | Runs each requested tool, **forces `doc_id` from state** if the model forgot it, wraps results as `ToolMessage` |
| Checkpointer | `MemorySaver()`: in-RAM history per `thread_id` (= the `checkpoint_id` the client sends) |

Important idea: **the summary and quiz tools don't call the LLM themselves.** They retrieve chunks and return them *together with instructions* ("Create a brief 2-3 sentence summary…", "FORMAT EACH QUESTION EXACTLY AS FOLLOWS…"). The agent's next LLM turn reads that and writes the summary or quiz. So every request costs 2 Gemini calls (decide tool → answer).

---

## 5. Running it locally (Windows, tested 18 Dec 2026)

### What I did

| Step | Result |
|---|---|
| Cloned to `C:\Users\USER\Desktop\study_app` | ✅ |
| Backend Python env | ✅ used the existing conda env **`langgraph-env`** (Python 3.11), which already has every package (`fastapi`, `langchain*`, `langgraph 0.3.21`, `chromadb 1.1.0`, `sentence-transformers`, `torch`, `PyMuPDF`…) |
| `npm install` + `npm run build` in `client/` | ✅ builds; `npm run lint` shows 3 small errors (not blocking) |
| Created `client/.env.local` with `VITE_API_URL=http://localhost:8000` | ✅ otherwise the app talks to the author's Railway server |
| `GET /health`, `POST /upload_pdf`, `GET /documents` | ✅ PDF parsed, embedded, stored in Chroma |
| `POST /chat` | ❌ **hangs**: no Gemini API key (see §6, item 1) |
| `DELETE /documents/{id}` | ❌ **fails on Windows** (see §6, item 3) |

### Commands

Terminal 1, backend:
```powershell
conda activate langgraph-env
cd C:\Users\USER\Desktop\study_app\server
# one-time: create server\.env containing  GOOGLE_API_KEY=your_key_here
uvicorn server_apps.FastAPI_app:app --reload --port 8000
```
API docs: http://localhost:8000/docs. The first start downloads the embedding model (~420 MB) and takes 20–60 s.

Terminal 2, frontend:
```powershell
cd C:\Users\USER\Desktop\study_app\client
npm run dev
```
Open http://localhost:5173

> Note: `uvicorn` must be started **from the `server/` folder**, because the app is imported as the package `server_apps` (it uses relative imports like `from .Document import ...`). Running `python FastAPI_app.py` directly fails.

---

## 6. What's missing / broken

### Blocking: must fix before chat works

1. **No Gemini API key.** `server/.env` is git-ignored and only `.env.example` is in the repo. Without `GOOGLE_API_KEY`, the Google client falls back to cached gcloud credentials, fails with `invalid_grant`, retries, and **the chat request hangs with no error shown in the UI**.
   **Fix:** get a key at https://aistudio.google.com/apikey and create `server/.env`:
   ```
   GOOGLE_API_KEY=AIza...
   ```
2. **The model name is probably dead.** `LangGraph_tool.py` uses `model="gemini-2.0-flash-exp"`. Google retires `-exp` model names, so expect a 404 "model not found" once the key is set. **Fix:** change it to a current model listed in AI Studio (for example `gemini-2.5-flash`). I couldn't confirm which names work without a key.
3. **Delete doesn't work on Windows.** Chroma keeps `data_level0.bin` open, so `shutil.rmtree` fails with `WinError 32`. The PDF stays, the document stays in the list, and the API returns a misleading `500 … 404: not found`. (On Linux/Railway this works, because Linux allows deleting open files.)
4. **Frontend points at production by default.** `api.js` and `streamService.js` fall back to `https://pdf-study-assistant-production.up.railway.app`. For local use you need `client/.env.local` → `VITE_API_URL=http://localhost:8000` (already created).

### Setup / packaging problems

5. **Root `requirements.txt` is unusable**: it is UTF-16 encoded and is a full `pip freeze` of the author's machine (includes `pywin32`, `kubernetes`, `neo4j`, `ollama`, jupyter…). Use **`server/requirements.txt`** instead. `server/requirements.full.txt` has the same problem.
6. **Docker Compose can't start the container**: the Dockerfile runs `--port $PORT`, but `docker-compose.yml` never sets `PORT` (Railway sets it automatically, Compose doesn't). Fix: add `PORT=8000` under `environment:`.
7. `.env.example` lists `TAVILY_API_KEY`, which no code uses, and doesn't mention the model name.
8. No tests, no CI.

### Bugs (app runs, but behaves wrong)

| # | Where | Problem | Effect |
|---|---|---|---|
| 9 | `FastAPI_app.py` `stream_agent_response` | SSE JSON is built with f-strings, escaping only `"` and `\n` | Any `\`, tab or `\r` in the answer (LaTeX, code, Windows paths) makes invalid JSON, and the client silently drops that piece of text. Use `json.dumps(...)` |
| 10 | `streamService.js` | Splits each network read on `\n` with no buffer for partial lines | When an event is split across two reads, both halves fail `JSON.parse`, so words go missing from answers |
| 11 | `Document.py` + `LangGraph_tool.py` | `DocumentProcessor()` is created **twice** (once in each file) | Embedding model loaded twice (~2× RAM, slower start), two separate caches. Deleting via the API doesn't clear the agent's cached store |
| 12 | Page numbers | PyMuPDF pages are **0-based**; the prompt tells the model to pass the user's page numbers as-is | "Summarize page 5" actually filters to the 6th page, and citations are off by one |
| 13 | `MemorySaver` | Conversation memory is in RAM only | After a server restart the browser still shows old messages and sends the old `checkpoint_id`, but the AI has forgotten everything |
| 14 | `ChatInterface.jsx` | Quiz detection is `/create\|generate\|make\|quiz\|test\|questions/i` | Almost any message ("make a summary", "test…") is treated as a quiz request and shows the "Generating interactive quiz…" banner |
| 15 | `quizService.js` | Option regex `^[A-D][):.]?\s*(.+)` is case-insensitive with optional punctuation | Any line starting with a/b/c/d counts as an option: "**C**orrect Answer: B", or a question starting with "**D**efine…"/"**B**ased on…". Options shift, so the wrong answer gets marked correct |
| 16 | `quizService.js` | Explanation is taken from the lines *after* the `Explanation:` line | The explanation on the same line is lost (usually "No explanation provided"). The Quiz page doesn't display explanations anyway |
| 17 | `Study.jsx`, `Quiz.jsx` | `navigate()` is called during render; `currentDocument` isn't persisted | React warning; refreshing `/study` or `/quiz` always kicks you back to the Library |
| 18 | `Document.search_document` | `score_threshold` is passed to an `mmr` retriever | Ignored (has no effect) |
| 19 | `generate_summary_tool` | "Summarize the document" retrieves only 10 chunks for a generic query | For a long PDF the "summary" covers ~15,000 characters picked by similarity, not the whole document |

### Missing for a real deployment

- **No authentication / no per-user data**: anyone with the URL can list and delete everyone's PDFs.
- CORS is `allow_origins=["*"]` together with `allow_credentials=True`.
- No server-side upload size limit (only the browser checks 50 MB); the whole file is read into memory.
- Uploads + vector stores on the container's local disk: on Railway they vanish on every redeploy unless a volume is attached.
- Upload is synchronous: a large PDF blocks the request while embedding on CPU.

---

## 7. Repository layout

```
study_app/
├── ARCHITECTURE.md          # author's own ASCII architecture notes
├── FEATURES_SUMMARY.md      # author's feature list
├── requirements.txt         # ⚠ UTF-16 pip freeze; don't use
├── client/                  # React frontend → see CLIENT.md
│   ├── public/*.svg         # illustrations (storyset-style)
│   ├── src/
│   │   ├── App.jsx, main.jsx, index.css
│   │   ├── context/AppContext.jsx
│   │   ├── pages/  Home · Library · Study · Quiz
│   │   ├── components/  FileUpload · DocumentList · ChatInterface · ui/{button,card,input}
│   │   ├── services/  api · streamService · quizService
│   │   └── lib/utils.js
│   └── vercel.json, vite.config.js, tailwind/postcss configs
├── server/                  # FastAPI backend → see SERVER.md
│   ├── server_apps/
│   │   ├── FastAPI_app.py   # HTTP API + SSE
│   │   ├── Document.py      # PDF → chunks → embeddings → Chroma
│   │   ├── LangGraph_tool.py# agent + tools
│   │   ├── uploads/         # created at runtime (git-ignored)
│   │   └── db/              # created at runtime (git-ignored)
│   ├── requirements.txt     # ✅ the one to use
│   ├── Dockerfile, docker-compose.yml, procfile
│   └── .env.example
└── docs/                    # these docs
```
