# ReSense

**AI-Powered Research Paper Understanding and Integrity Assistant**

ReSense is a full-stack web application that helps students and researchers understand academic papers and evaluate the evidence behind them. It combines document parsing, retrieval-grounded question answering, five summary styles, and integrity checks for references, retractions, cited claims, links, and reproducibility resources.

Built as a capstone project by students of Unitedworld Institute of Technology, Karnavati University.

## Features

### Understand
- Upload text-based PDF or DOCX files, up to 20 MB
- Detect document structure, sections, tables, figures, reading level, and key terms
- Identify duplicate uploads with SHA-256 and reuse the existing paper session
- Generate summaries in five styles:
  - Academic
  - Technical
  - Research insight
  - Figure and table analysis
  - Critical review
- Export summaries as formatted PDF or Word documents

### Ask
- Ask questions scoped to a single paper
- Retrieve relevant passages with BM25 and bounded conversation context
- Send the complete paper to Gemini when available for long-context answers
- Fall back to Groq or OpenRouter when a provider is unavailable
- Preserve chat history and restore it on reload

### Check integrity
- Verify references against Crossref, OpenAlex, arXiv, JMLR, and NeurIPS sources
- Surface retraction and correction notices
- Compare selected citing sentences with cited-paper abstracts
- Check links for working, broken, or unconfirmed status
- Identify data and code availability statements
- Cache completed checks and keep all four reports together

### Account and library
- Sign in with Supabase Auth
- Keep papers private to the signed-in account
- List, reopen, and delete saved papers

## System Overview

```text
Next.js / React UI
        |
        | Bearer token + REST API
        v
FastAPI Backend
        |
        +--> PDF/DOCX parser
        +--> BM25 retrieval
        +--> AI provider fallback chain
        +--> Reference, retraction, link, and claim services
        |
        v
Supabase PostgreSQL + Auth + Storage
```

The frontend is responsible for authentication and presentation. The backend validates every request with the signed-in Supabase user, owns document processing, and exposes cached feature results. Gemini is preferred for long-context work, with Groq and OpenRouter as fallbacks.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, Lucide React |
| Backend | Python 3, FastAPI 0.115, Uvicorn, Pydantic 2, HTTPX |
| Database and auth | Supabase PostgreSQL, Supabase Auth, Supabase Storage |
| Parsing | PyMuPDF, pdfplumber, python-docx, BeautifulSoup |
| Retrieval | BM25 with rank-bm25 |
| AI providers | Gemini, Groq, OpenRouter |
| Scholarly metadata | Crossref, Retraction Watch, OpenAlex, arXiv, JMLR, NeurIPS |
| Testing | pytest, HTTPX MockTransport, Playwright |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js 20 or newer
- npm
- A Supabase project
- At least one AI provider key: Gemini, Groq, or OpenRouter

### 1. Configure Supabase

1. Create a Supabase project.
2. Open the SQL Editor.
3. Run [`backend/app/db/schema.sql`](backend/app/db/schema.sql).
4. Run [`backend/app/db/migrations/002_user_accounts.sql`](backend/app/db/migrations/002_user_accounts.sql).
5. Create a public or private Storage bucket named `paper-figures`, depending on the policies configured for your project.

### 2. Configure the backend

From the repository root:

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env`:

```dotenv
# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-service-role-or-anon-key

# AI providers - add one or more
Gemini=
Groq=
OPENROUTER_API_KEY=

# Optional model preferences
GEMINI_MODEL=
GROQ_MODEL=
OPENROUTER_MODEL=

# Application
MAX_UPLOAD_MB=20
ALLOWED_ORIGINS=http://localhost:3000

# Scholarly metadata
CROSSREF_MAILTO=
OPENALEX_API_KEY=
```

Start the API:

```powershell
uvicorn app.main:app --reload --port 8000
```

The interactive API documentation will be available at:

- Swagger UI: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

Check AI provider configuration:

```powershell
python -m app.check_ai
```

### 3. Configure the frontend

In a second terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
npm run dev
```

Edit `frontend/.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Open http://localhost:3000.

> Use the Supabase anon/publishable key in the frontend. Never expose a service-role key in `NEXT_PUBLIC_*` variables.

## API Overview

All paper endpoints require `Authorization: Bearer <Supabase access token>`.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | API liveness check |
| `POST` | `/upload` | Upload and parse a PDF or DOCX |
| `GET` | `/papers` | List the signed-in user's papers |
| `DELETE` | `/papers/{paper_id}` | Delete a paper and associated data |
| `GET` | `/session/{paper_id}` | Restore saved paper state and chat history |
| `POST` | `/analyze` | Generate overview statistics and classification |
| `POST` | `/summarize` | Generate or retrieve a tone-based summary |
| `GET` | `/summarize/{paper_id}/{tone}/download` | Download a saved summary as PDF or DOCX |
| `POST` | `/ask` | Ask a retrieval-grounded question |
| `POST` | `/figures` | Extract and caption figures and tables |
| `POST` | `/integrity/references` | Verify references and retraction notices |
| `POST` | `/integrity/links` | Check links and availability statements |
| `POST` | `/integrity/claims` | Check cited claims against source abstracts |

## Project Structure

```text
re-sense/
├── backend/
│   ├── app/
│   │   ├── routers/       # FastAPI route modules
│   │   ├── services/      # Parsing, retrieval, AI, integrity, and export logic
│   │   ├── models/        # Pydantic request and response schemas
│   │   ├── db/            # Supabase client, schema, and migrations
│   │   ├── auth.py        # Supabase bearer-token verification
│   │   └── main.py        # Application entry point
│   └── tests/             # Automated backend tests
└── frontend/
    ├── app/               # Next.js App Router pages
    ├── components/        # UI, authentication, and paper features
    └── lib/               # API and Supabase client helpers
```

## Testing

Run the backend suite from the `backend` directory:

```powershell
python -m pytest
```

Run frontend static checks:

```powershell
cd frontend
npm run lint
npm run build
```

The automated backend suite reports 172 passing tests across document parsing, retrieval, provider fallback, accounts, exports, and integrity checks.

## Limits and Responsible Use

- English text-based PDF and DOCX files are supported
- Scanned or image-only PDFs are not supported
- Uploaded files may be up to 20 MB by default
- Claim verification currently uses cited-paper abstracts, not full-text analysis
- Reference and link checks depend on external service availability and indexing coverage
- Provider free tiers may impose rate limits and model changes
- Integrity results are evidence and uncertainty signals, not misconduct determinations
- A reference that is not found or a claim that the abstract does not address should be treated as a prompt for manual review

## Academic Context

ReSense is a capstone project at Unitedworld Institute of Technology, Karnavati University.

- **Project title:** ReSense: AI-Powered Research Paper Understanding and Integrity Assistant
- **Supervisor:** Dr. Sohil Shah
- **Team:** Yug Upadhyay, Kenish Hirpara, Ritik Singh, and Om Solanki

## License

No license file is currently included. If you intend to distribute or reuse this project, add an appropriate license after confirming the project team's preferred terms.
