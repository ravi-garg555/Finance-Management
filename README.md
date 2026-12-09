# FinAI: Intelligent Personal Finance Assistant

An AI-103 project demonstrating Generative AI, an LLM, RAG, an AI agent with tool calling, CSV data processing, financial knowledge retrieval, and Responsible AI — wrapped in a working web application.

## Problem Statement

Many people struggle to understand where their money goes and how to plan toward savings goals. Spreadsheets are tedious, and generic chatbots either can't see your actual numbers or hallucinate financial facts. FinAI addresses this by combining **real transaction analysis** with **grounded financial education**, synthesized by an LLM into a natural conversation.

## Objectives

- Let a user upload their own transaction CSV (or use built-in sample data) and see an instant financial dashboard.
- Answer natural-language questions about that data using deterministic Python calculations (never hallucinated numbers).
- Answer general financial education questions (FD, SIP, PPF, 50/30/20 rule, etc.) using a local RAG pipeline over a hand-written knowledge base.
- Combine both for compound questions ("I want to save ₹5,000 — what should I cut?").
- Do all of this responsibly: no fabricated numbers, no guaranteed returns, no requests for banking credentials.

## Features

- CSV upload with validation (required columns, types, dates, amounts) and graceful sample-data fallback
- Dashboard: total income, total expenses, balance, savings rate
- Charts: expense-by-category doughnut, monthly income vs. expenses bar chart
- Searchable, filterable, sortable transaction table
- AI chat panel with quick-question buttons, source/tool transparency, and session-based chat memory
- Savings goal analyzer (target amount + timeline → required monthly saving, gap, progress)
- Budget planner (set per-category budgets, compare against actual spending)
- Local RAG engine (TF-IDF + cosine similarity) over an ~8,000-word finance knowledge base
- Real agent-style routing: the agent decides whether a question needs transaction tools, RAG, both, or neither, before calling Gemini to write the final answer

## Architecture

```
                          ┌─────────────────────┐
                          │   Browser (HTML/JS)  │
                          │  Dashboard + AI Chat  │
                          └──────────┬───────────┘
                                     │ REST (JSON)
                          ┌──────────▼───────────┐
                          │   Flask app (app.py)  │
                          │  routes + CSV state   │
                          └──────────┬───────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    │                │                 │
          ┌─────────▼───────┐ ┌──────▼──────┐ ┌────────▼────────┐
          │ FinanceAgent      │ │ transaction_ │ │  RAGEngine       │
          │ (agent/) - routes │ │ / budget_ /  │ │  (rag/) - TF-IDF │
          │ intent → tools,   │ │ goal_tools   │ │  over            │
          │ RAG, and Gemini   │ │ (pandas)     │ │  finance_        │
          └─────────┬────────┘ └─────────────┘ │  knowledge.md    │
                     │                           └──────────────────┘
                     ▼
          ┌─────────────────────┐
          │   Gemini API          │
          │  (final synthesis      │
          │   over given facts)     │
          └─────────────────────┘
```

The browser never talks to Gemini directly — only the Flask backend does, using a server-side API key.

## Technologies

Python · Flask · Google Gemini API (`google-genai` SDK) · Pandas · scikit-learn (TF-IDF) · HTML/CSS/JavaScript · Chart.js

## AI Concepts Demonstrated

- **Generative AI / LLM**: Gemini generates the final natural-language answer.
- **RAG**: user questions are matched against chunked knowledge-base sections via TF-IDF + cosine similarity; only the top-matching chunks are given to Gemini as context (not the whole document).
- **Agent / Tool Calling**: `agent/finance_agent.py` classifies intent and decides which deterministic Python tools (transaction/budget/goal calculations) and/or RAG retrieval to invoke before calling the LLM — the LLM never does financial arithmetic itself.
- **Prompting**: the agent builds a structured prompt containing only verified facts, retrieved knowledge, and conversation history, with explicit instructions not to invent numbers.
- **Responsible AI**: the system never asks for banking credentials, never claims to move real money, never guarantees investment returns, and clearly states when data or knowledge is unavailable rather than making something up.

## How RAG Works

1. `rag/document_processor.py` splits `data/finance_knowledge.md` into chunks by `##` section headers.
2. `rag/rag_engine.py` builds a TF-IDF vector index over all chunks at startup.
3. On each knowledge-related question, the query is vectorized and compared via cosine similarity against all chunks.
4. The top-K (default 4) chunks above a minimum relevance score are returned, with their section titles shown to the user as "Sources."

## How the Agent Works

`classify_intent()` in `agent/finance_agent.py` uses keyword/pattern matching to flag a message as transaction-related, knowledge-related, goal-related, budget-related, and/or out-of-domain. Based on that:
- Transaction/goal/budget intents trigger the relevant Python tool calls (pandas calculations) — results become verified "facts."
- Knowledge/goal/budget intents also trigger RAG retrieval.
- Both facts and retrieved knowledge (plus recent chat history, for pronoun resolution like "how long would *it* take") are assembled into one prompt and sent to Gemini, which is explicitly instructed to use only the given facts and never compute or invent numbers itself.
- Out-of-domain questions (e.g. "who is the president of France") are politely declined without calling Gemini.

## How CSV Analysis Works

Uploaded CSVs are validated for required columns (`date, description, category, type, amount`), valid dates, numeric amounts, and valid `type` values (`income`/`expense`). Valid data replaces the in-memory DataFrame that all tools operate on; invalid data returns specific, actionable error messages. No database is used — data lives in server memory for the running session, matching the scope of a local prototype.

## Responsible AI

FinAI will not: request bank passwords, OTPs, or card numbers; claim to access real bank accounts or execute transactions; guarantee investment returns; recommend one specific product as "the best"; or state specific current interest/tax rates as if permanent (the knowledge base explicitly tells the reader to verify current rates). If transaction data needed to answer a question isn't loaded, or the knowledge base doesn't cover a topic, the agent says so instead of guessing.

## Installation (Windows)

```
cd FinAI
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

(macOS/Linux: `python3 -m venv .venv && source .venv/bin/activate`)

## Gemini API Setup

1. Copy `.env.example` to `.env`.
2. Get a Gemini API key from Google AI Studio.
3. Edit `.env` and set:
   ```
   GEMINI_API_KEY=your_actual_key_here
   ```
4. Never commit `.env` — it's already in `.gitignore`.

Without a key, the app still runs fully — the chat falls back to showing the raw calculated facts and retrieved knowledge sections directly, so you can verify the tools/RAG/dashboard all work before wiring up Gemini.

## Running the Application

To run everything with a single command (starts the server and automatically opens your browser):

```bash
python run.py
```

Alternatively, you can run directly with Flask:
```bash
python app.py
```

Then visit **http://127.0.0.1:5000** in your browser.

## Example Questions to Test

- How much did I spend?
- Where am I spending the most?
- I want to save ₹5,000 this month. What should I do?
- What is an emergency fund?
- What is the 50/30/20 rule?
- What is an FD? What is SIP?
- Compare my spending between January and February.
- Based on my spending, how can I build an emergency fund? *(combined: tools + RAG)*
- Who is the president of France? *(out-of-domain — should politely decline)*

## Limitations

- Educational prototype: uses fictional sample data, no real bank integration, no transaction execution.
- No guaranteed investment returns or personalized licensed financial advice.
- Intent classification is keyword/pattern-based (transparent and debuggable for a student project) rather than a trained classifier — it can occasionally misroute an ambiguous question.
- Uploaded/edited data is kept in server memory only and resets when the app restarts.
- Financial rates, tax rules, and scheme limits mentioned conceptually in the knowledge base should be verified from current authoritative sources — they are intentionally not hardcoded as fixed numbers.
# FinAI — Intelligent Personal Finance Assistant

FinAI is a full-stack personal finance app. Import your transactions (CSV, bank-statement PDF, or a photographed receipt), see where your money goes on a dashboard, plan budgets and savings goals, and ask an AI assistant questions about your own numbers. It's built around one rule: **the LLM never does the math.** All calculations run in Python/pandas, and Gemini only explains the verified results.

> Educational project. It uses no real bank integration, moves no money, and is not licensed financial advice.

---

## Features

**Money tracking**
- Dashboard with balance, income, expenses, savings rate, and month-over-month change
- Searchable, filterable, sortable transaction table with add, edit and delete
- Analytics: category breakdown, monthly income vs. expenses, savings efficiency
- Import from **CSV**, **bank-statement PDF** (auto-categorised), or **receipt image** (Gemini Vision OCR)

**Planning tools**
- Budget planner with per-category limits and AI budget insights
- Savings-goal analyzer (required monthly saving, gap, progress)
- Loan / EMI calculator, investment calculator, currency converter

**AI assistant**
- Chat grounded in your real data, with tool/source transparency
- Local RAG over a finance knowledge base (SIP, FD, PPF, ELSS, NPS, 50/30/20, credit scores, loans…)
- Financial health score (0–100) and plain-English spending insights
- Autonomous monitor that checks budgets and health on a timer and raises alerts without being asked
- Safety gate that refuses unsafe topics, plus a scope limit to personal finance

**Accounts**
- Email + password with OTP email verification (Gmail SMTP)
- "Continue with Google" (OAuth 2.0)
- Guest mode, light/dark theme

---

## Architecture

```
┌────────────────────┐   /api (Vite proxy)   ┌──────────────────────────┐
│  React + Vite      │ ────────────────────▶ │  Node.js / Express :5000 │
│  frontend  :5173   │                       │  auth · CRUD · uploads   │
└────────────────────┘                       │  receipt OCR · PDF parse │
                                             └───────┬──────────┬───────┘
                                                     │          │ forwards AI routes
                                              MongoDB│          ▼
                                                     │  ┌───────────────────────────┐
                                                     ▼  │  Python / Flask  :5001    │
                                            ┌──────────┐│  agent · tools · RAG      │
                                            │ MongoDB  ││  autonomous monitor       │
                                            └──────────┘└───────────┬───────────────┘
                                                                    ▼
                                                              Gemini API
```

| Layer | Folder / file | Role |
|---|---|---|
| Frontend | `frontend/` | React 19 + Vite, Chart.js, Axios |
| API gateway | `server.js`, `models.js` | Express 5, Mongoose, JWT, Multer, Nodemailer, pdf-parse |
| AI service | `app.py`, `run.py` | Flask app that hosts the agent, tools and RAG |
| Agent | `agent/` | Intent routing, tool calls, response generation, background monitor |
| Tools | `tools/` | Deterministic pandas calculations |
| RAG | `rag/`, `data/finance_knowledge.md` | Section-level chunking + Gemini embeddings (TF-IDF fallback) |
| Legacy UI | `templates/`, `static/` | Original single-page UI served directly by Flask |

### How the agent answers a question

1. A hard keyword gate refuses unsafe requests before anything else runs.
2. `classify_intent()` decides what the message is about (savings rate, categories, goals, concepts…).
3. The matching **tools** compute exact numbers from your transactions, and **RAG** retrieves relevant knowledge sections.
4. Facts and retrieved text go into a prompt that tells Gemini to use only those numbers.
5. If Gemini is unavailable, a deterministic template engine produces the answer instead, so the app works without an API key.

### CSV format

Required columns: `date, description, category, type, amount`

```csv
date,description,category,type,amount
2026-01-01,Monthly Salary,Salary,income,50000
2026-01-03,House Rent,Rent,expense,12000
2026-01-05,DMart Groceries,Groceries,expense,2163
```

`type` must be `income` or `expense`. A full example is in `data/sample_transactions.csv`.

---

## Getting started

### Prerequisites

- Node.js 20+
- Python 3.10+
- A MongoDB database (local, or a free MongoDB Atlas cluster)
- Optional: Gemini API key, Gmail app password, Google OAuth credentials

### 1. Install

```bash
git clone https://github.com/Dhruv5911/Finance-Management.git
cd Finance-Management

# Node API
npm install

# Python AI service
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Frontend
cd frontend && npm install && cd ..
```

### 2. Configure

```bash
cp .env.example .env
```

Edit `.env`. The example file doesn't list every variable the code reads, so use this table:

| Variable | Used by | Purpose |
|---|---|---|
| `MONGODB_URI` | Node | MongoDB connection string (defaults to `mongodb://localhost:27017/finai`) |
| `JWT_SECRET` / `SECRET_KEY` | Node, Flask | Signing secrets. **Set long random values.** |
| `FRONTEND_URL` | both | Where OAuth redirects back to (default `http://localhost:5173`) |
| `FLASK_AI_URL` | Node | Address of the AI service (default `http://127.0.0.1:5001`) |
| `GEMINI_API_KEY` | both | Enables AI answers, embeddings and receipt OCR. Optional. |
| `GEMINI_MODEL`, `EMBEDDING_MODEL` | Flask | Model names |
| `MAIL_USERNAME`, `MAIL_APP_PASSWORD` | both | Gmail SMTP for OTP emails |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` | both | Google sign-in |
| `AUTONOMOUS_CHECK_MINUTES` | Flask | Monitor interval (default 30) |

Without email credentials, OTP codes are printed to the Node terminal. Without a Gemini key, chat falls back to template answers and the RAG index uses TF-IDF.

Email OTP and Google OAuth setup steps are in [`README_AUTH.md`](README_AUTH.md).

### 3. Run

Start three processes:

```bash
# Terminal 1 — Node API on :5000
npm start

# Terminal 2 — Python AI service on :5001
python run.py

# Terminal 3 — frontend on :5173
cd frontend && npm run dev
```

Open **http://localhost:5173**.

Shortcuts: `start.bat` (Windows) launches all three, and `npm run dev:all` does the same via `concurrently`.

---

## API overview

**Node gateway (`:5000`)**

| Area | Routes |
|---|---|
| Auth | `POST /api/register`, `/api/verify-otp`, `/api/resend-otp`, `/api/login`, `/api/logout`, `GET /api/me`, `GET /api/auth/google` |
| Data | `GET/POST /api/transactions`, `DELETE /api/transactions/:id`, `GET /api/summary`, `/api/categories`, `/api/monthly-summary`, `GET/POST /api/budget`, `POST /api/clear-data` |
| Import | `POST /api/upload` (CSV), `/api/upload-pdf-statement`, `/api/scan-receipt`, `GET /api/download-sample` |
| AI (proxied to Flask) | `POST /api/chat`, `/api/clear-chat`, `/api/goal`, `/api/budget-insights`, `GET /api/status`, `/api/alerts`, `POST /api/alerts/dismiss` |

---

## Project structure

```
├── server.js            # Express API gateway
├── models.js            # Mongoose schemas (User, Transaction, Budget, EmailOtp)
├── app.py / run.py      # Flask AI service
├── config.py            # Python configuration
├── models.py            # SQLAlchemy models used by the Flask service
├── agent/               # finance_agent, autonomous_monitor, tool_registry
├── tools/               # transaction, budget, goal, insight calculations
├── rag/                 # document chunking + retrieval engine
├── data/                # knowledge base + sample CSV
├── frontend/src/
│   ├── views/           # Dashboard, Transactions, Analytics, BudgetPlanner,
│   │                    # SavingsGoal, Investment, LoanEMI, CurrencyConverter,
│   │                    # AIInsights, ChatView
│   ├── components/      # Sidebar, Topbar, modals, Toast
│   └── screens/         # Landing, Auth
└── templates/ static/   # legacy Flask-served UI
```

---

## Known issues

These come from a code review and should be fixed before any real deployment:

- **Two databases.** The Node API stores data in MongoDB, but the Flask AI service reads SQLite, and the gateway passes it a Mongo id it can't use. Chat and savings-goal analysis therefore don't see your transactions in the default setup.
- **Field-name mismatch.** Node's `/api/summary` and `/api/monthly-summary` use different key names than the React dashboard expects, so some dashboard totals show ₹0.
- **Weak session handling.** The user id cookie and `X-User-Id` header are trusted without a signature, and `/api/alerts` is unauthenticated and shared across users.
- **Budgets compare against all-time spending**, not the current month.
- **CSV import** can wipe existing data on a bad file and drops rows with quoted commas.
- Do not commit `finai.db` or `.env`; remove `finai.db` from git history if it was pushed.

---

## Responsible AI

FinAI never asks for bank passwords, OTPs or card numbers, never claims to access real accounts or execute transactions, and never guarantees returns. When data or knowledge is missing, it says so instead of guessing. Rates and tax rules in the knowledge base should be verified against current official sources.

## License

ISC