# Client (React app): file-by-file guide

`client/` is a single-page app built with **Vite + React 19**. It has 4 routes, one global context, and 3 service modules that talk to the FastAPI backend.

Back to [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) · Backend: [SERVER.md](SERVER.md)

---

## 1. Structure at a glance

```mermaid
flowchart TD
    main["main.jsx<br/>createRoot + StrictMode"] --> App["App.jsx<br/>AppProvider + Router"]
    App --> Home["/  Home.jsx"]
    App --> Library["/library  Library.jsx"]
    App --> Study["/study  Study.jsx"]
    App --> Quiz["/quiz  Quiz.jsx"]

    Home --> FileUpload["FileUpload.jsx"]
    Library --> DocumentList["DocumentList.jsx"]
    Study --> ChatInterface["ChatInterface.jsx"]

    FileUpload --> api["services/api.js"]
    DocumentList --> api
    ChatInterface --> stream["services/streamService.js"]
    ChatInterface --> quizSvc["services/quizService.js"]

    Ctx[("context/AppContext.jsx<br/>documents · currentDocument<br/>messages · checkpointId · quizData")]
    Home -. useApp .-> Ctx
    Library -. useApp .-> Ctx
    Study -. useApp .-> Ctx
    Quiz -. useApp .-> Ctx
    DocumentList -. useApp .-> Ctx
    ChatInterface -. useApp .-> Ctx
    Ctx --> api
```

### User journey

```mermaid
flowchart LR
    H["Home<br/>upload a PDF"] -- upload OK --> S["Study<br/>chat with the PDF"]
    H -- "Go to Library" --> L["Library<br/>list / delete PDFs"]
    L -- click a PDF --> S
    S -- "quiz parsed from answer<br/>(auto, after 1.5 s)" --> Q["Quiz<br/>answer one by one, score"]
    Q -- Back to Study --> S
    S -- Back to Library --> L
```

---

## 2. Entry and routing

### `main.jsx`
Mounts `<App />` into `#root` inside `StrictMode` and imports the global `index.css`.

### `App.jsx`
Wraps everything in `AppProvider` (global state) and `BrowserRouter`, and declares the 4 routes:

| Path | Page |
|---|---|
| `/` | `Home` |
| `/library` | `Library` |
| `/study` | `Study` |
| `/quiz` | `Quiz` |

Because it uses `BrowserRouter` (clean URLs), `vercel.json` has a rewrite `/(.*) → /index.html` so deep links work after deployment.

---

## 3. Global state: `context/AppContext.jsx`

One React Context holds all shared state; components read it with the `useApp()` hook (which throws if used outside the provider).

| State | Meaning |
|---|---|
| `documents` | List from `GET /documents` (`[{doc_id, filename}]`), fetched once on mount |
| `currentDocument` | The PDF being studied |
| `loadingDocuments` | Spinner flag for the list |
| `messages` | Chat messages `[{role: 'user'\|'assistant', content}]` |
| `checkpointId` | The server's conversation id (LangGraph `thread_id`) |
| `isStreaming` | True while an answer is arriving |
| `quizData` | `{questions: [...]}` parsed from the last quiz answer |
| `quizGenerating` | Declared but not used (ChatInterface keeps its own flag) |

| Action | What it does |
|---|---|
| `fetchDocuments()` | Calls `getDocuments()`, stores the list |
| `selectDocument(doc)` | Sets `currentDocument` and **restores that PDF's chat from `localStorage`** (`conversation_{doc_id}` → messages + checkpointId), or starts empty |
| `addMessage(msg)` | Appends a message |
| `updateLastMessage(text)` | Appends streamed text to the last message (the assistant bubble being filled) |
| `startNewConversation()` | Clears messages and `checkpointId` (the next message gets a fresh server thread) |

**Persistence:** an effect saves `{messages, checkpointId, lastUpdated}` to `localStorage` whenever they change. `currentDocument` itself is *not* saved, so a page refresh on `/study` loses it.

---

## 4. Pages

### `pages/Home.jsx`: landing + upload
- Hero section with title, the three feature cards (Chat, Summaries, Quizzes) and an illustration from `public/`.
- Embeds `<FileUpload onUploadSuccess=…>`. On success it refreshes the document list, builds `{doc_id, filename}` from the upload response, calls `selectDocument`, and **goes straight to `/study`**.
- A "Library" button goes to `/library`.

### `pages/Library.jsx`: all documents
- Header with a back button to Home.
- Renders `<DocumentList onDocumentSelect=…>`; clicking a document selects it and navigates to `/study`.

### `pages/Study.jsx`: chat screen
- If no `currentDocument`, redirects to `/library`. (It calls `navigate()` directly during render, which React warns about; a `useEffect` or `<Navigate/>` is the correct way.)
- Top bar: back to Library, document name, **New Conversation** button (`startNewConversation`).
- Body: `<ChatInterface />`.

### `pages/Quiz.jsx`: interactive quiz
- Redirects to `/library` without a document; shows a "No Quiz Available" card if `quizData` is empty.
- Local state: `currentQuestion`, `selectedAnswer`, `answers[]`, `showResult`, `quizComplete`.
- Flow per question: pick an option → **Submit Answer** → the option turns green/red, then it **auto-advances after 2 s**.
- At the end: score in percent with a message (≥70 % "Excellent!", ≥50 % "Good Job!", else "Keep Practicing!"), plus **Try Again** (resets local state) and **Back to Study**.
- A progress bar shows `(current+1)/total`.
- The parsed `explanation` for each question is never displayed.

---

## 5. Components

### `components/FileUpload.jsx`
Drag-and-drop zone + hidden `<input type="file" accept=".pdf">`.
1. Validates in the browser: name ends with `.pdf`, size ≤ 50 MB.
2. Calls `uploadPDF(file)` (multipart POST `/upload_pdf`).
3. Shows a spinner while the server parses and embeds; shows `err.response.data.detail` on failure.
4. Calls `onUploadSuccess(result)` with `{doc_id, status, total_pages, chunks, filename}`.

### `components/DocumentList.jsx`
- Loading spinner while `loadingDocuments`; an empty state with an illustration if there are no documents.
- A grid of cards (filename + icon). Clicking a card → `onDocumentSelect(doc)`.
- Trash button: `confirm()` → `deleteDocument(doc_id)` → `fetchDocuments()`. `e.stopPropagation()` keeps the click from also opening the document. Shows `alert('Failed to delete document')` on error (which currently **always** happens on Windows; see the overview §6).

### `components/ChatInterface.jsx`: the core of the app
**Layout:** quick-action buttons on top, message list in the middle, textarea + send button at the bottom, a decorative floating SVG behind.

**Quick actions** only *fill the input* (you still press send):
- "Summarize this document"
- "Create 5 quiz questions"
- "What are the main topics in this document?"

**Sending a message (`handleSendMessage`):**
```mermaid
flowchart TD
    A[Enter / Send] --> B{input empty or streaming?}
    B -- yes --> Z[ignore]
    B -- no --> C["isQuizRequest = /create|generate|make|quiz|test|questions/i"]
    C --> D[add user message + empty assistant message]
    D --> E["streamChat(message, doc_id, checkpointId, callbacks)"]
    E --> F[onCheckpoint → setCheckpointId]
    E --> G[onToolStart → show 'Searching document...' badge]
    E --> H[onContent → updateLastMessage, accumulate fullResponse]
    E --> I[onError → append **Error:** to bubble]
    E --> J[onEnd]
    J --> K{isQuizRequest?}
    K -- yes --> L[parseQuizFromAI → validateQuiz]
    L -- valid --> M[setQuizData, navigate /quiz after 1.5 s]
    L -- invalid --> N[stay on chat]
```

- Assistant messages are rendered with `react-markdown` (bold, lists, headings from Gemini display properly).
- Auto-scrolls to the newest message.
- Enter sends, Shift+Enter makes a new line (uses the deprecated `onKeyPress`).
- The quiz regex is very broad: "make", "test", "questions" all match, so the "Generating interactive quiz…" banner appears for many normal questions.
- The cleanup function returned by `streamChat` is stored but never called, so a stream can't be cancelled when you leave the page.

### `components/ui/button.jsx`, `card.jsx`, `input.jsx`
shadcn/ui-style primitives. `button.jsx` uses `class-variance-authority` for variants (`default`, `destructive`, `outline`, `secondary`, `ghost`, `link`) and sizes (`default`, `sm`, `lg`, `icon`). `card.jsx` exports `Card`, `CardHeader`, `CardTitle`, `CardDescription`, etc. `input.jsx` is not used anywhere.

### `lib/utils.js`
`cn(...classes)` = `twMerge(clsx(...))`: joins class names and resolves conflicting Tailwind classes.

---

## 6. Services (talking to the backend)

All three read the backend URL from `import.meta.env.VITE_API_URL`, falling back to the author's **Railway production URL**. For local development, `client/.env.local` must contain:
```
VITE_API_URL=http://localhost:8000
```

### `services/api.js` (axios)
| Function | Request | Returns |
|---|---|---|
| `uploadPDF(file)` | `POST /upload_pdf` (multipart, field `file`) | `{doc_id, status, total_pages, chunks, filename}` |
| `getDocuments()` | `GET /documents` | `{documents: [{doc_id, filename}]}` |
| `deleteDocument(id)` | `DELETE /documents/{id}` | `{status, message}` |
| `healthCheck()` | `GET /health` | `{status, service, version}` (never called by the UI) |

### `services/streamService.js` (Server-Sent Events over `fetch`)
`EventSource` only supports GET, so this uses `fetch` POST and reads `response.body` manually:
1. POST `/chat` with `{message, doc_id, checkpoint_id}`.
2. Read chunks with `getReader()` + `TextDecoder`.
3. Split on `\n`, take lines starting with `data: `, `JSON.parse` them, and dispatch by `type`:

| `type` | Callback |
|---|---|
| `checkpoint` | `onCheckpoint(checkpoint_id)` (first message of a conversation only) |
| `tool_start` | `onToolStart(action)` |
| `content` | `onContent(text)` |
| `error` | `onError(message)` |
| `end` | `onEnd()` |

There's no buffer for a line that's split across two network reads, so those events fail to parse and their text is dropped. Keep the leftover partial line and prepend it to the next chunk.

### `services/quizService.js`
- `parseQuizFromAI(text)` splits on `Question N:`, takes the first line as the question, lines matching `^[A-D][):.]?\s*(.+)` (case-insensitive) as options, the letter in the `Correct Answer` line as the index (A=0…D=3), and the text after the `Explanation` line. It keeps questions with ≥ 4 options.
- `validateQuiz(questions)`: every question has text, exactly 4 options, and `0 ≤ correctAnswer < 4`.
- `generateQuizPrompt(...)` builds a quiz prompt but is **never used** (the server-side tool already enforces the format).

Known parsing bugs: the option regex also matches lines like "**C**orrect Answer: B" or a question starting with "**D**escribe…", which shifts the options so the wrong answer is marked correct. The explanation on the same line as `Explanation:` is lost. A sturdier fix is to ask the backend for JSON instead of parsing free text.

---

## 7. Styling

- **Tailwind CSS v4** via `@tailwindcss/postcss` (`postcss.config.js`). `index.css` starts with `@import "tailwindcss"` and defines theme colors as space-separated RGB CSS variables in `@theme` (primary coral `255 114 94`, secondary peach `255 181 115`, foreground slate `38 50 56`). Components use them as `bg-[rgb(var(--color-primary))]`.
- `tailwind.config.js` is a v3-style leftover; v4 mostly ignores it.
- Custom effect classes in `index.css`: `card-shine`, `energetic-card`, `pulse-glow`, `animate-float`, `neon-glow`, `text-vibrant-primary`, `shimmer`/`bounce` keyframes.
- Illustrations in `public/*.svg` (Book lover, Exams, Learning, Online learning).

---

## 8. Scripts and dependencies

| Command | Purpose |
|---|---|
| `npm run dev` | Dev server on http://localhost:5173 with hot reload |
| `npm run build` | Production build to `dist/` (✅ builds) |
| `npm run preview` | Serve the built `dist/` |
| `npm run lint` | ESLint (3 errors: 2 × react-refresh "only export components" in `button.jsx` / `AppContext.jsx`, 1 × useless escape in `quizService.js`) |

Main dependencies: `react`, `react-dom`, `react-router-dom`, `axios`, `react-markdown`, `lucide-react`, `clsx`, `tailwind-merge`, `class-variance-authority`. `@tanstack/react-query` is installed but **never imported**.
