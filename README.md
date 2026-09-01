# FinVerse AI

### AI-Powered Personal Financial Operating System

FinVerse AI is a full-stack intelligent personal finance platform that combines financial tracking, budgeting, transaction analytics, document intelligence, and AI-powered financial assistance.

Users can manage their finances through a web dashboard and interact with their financial data using natural language.

---

## 🚀 Features

* 📊 Financial dashboard with income, expenses, balance and financial health
* 💳 Transaction management and analysis
* 💰 Budget creation and utilization tracking
* 📈 Spending insights and financial recommendations
* 🤖 AI-powered financial assistant
* 📄 Upload and analyze financial documents
* 🔎 Semantic document retrieval using RAG
* 📝 AI-generated financial reports
* 🔐 JWT-based authentication
* 👤 User-specific financial data isolation
* 💬 Conversation history and contextual AI responses
* 📋 Markdown and financial table rendering in AI responses

---

## 🏗️ Architecture

```text
                         User
                           │
                           ▼
                  React + TypeScript
                           │
                           ▼
                    FastAPI Backend
                           │
                ┌──────────┴──────────┐
                │                     │
                ▼                     ▼
          JWT Authentication     Financial APIs
                                      │
                         ┌────────────┼────────────┐
                         ▼            ▼            ▼
                    Transactions   Budgets     Documents
                         │            │            │
                         └────────────┼────────────┘
                                      │
                                      ▼
                                 PostgreSQL
                                     
                                      +
                                     
                             Document Processing
                                      │
                                      ▼
                                  ChromaDB
                                      │
                                      ▼
                             LangGraph Workflow
                                      │
                                      ▼
                               Intent Router
                                      │
                  ┌───────────┬───────┼────────┬──────────┐
                  ▼           ▼       ▼        ▼          ▼
               Expense     Budget  Document  Report    Planner
                Agent       Agent   Agent     Agent     Agent
                  │           │       │        │          │
                  └───────────┴───────┼────────┴──────────┘
                                      │
                                      ▼
                                Financial Context
                                      │
                                      ▼
                                 LLM Factory
                                      │
                                      ▼
                              Groq / GPT-OSS 120B
                                      │
                                      ▼
                               AI Response
                                      │
                                      ▼
                             React Markdown UI
```

### 🧠 AI Workflow

When a user asks a financial question:

```text
User Question
      ↓
FastAPI
      ↓
Authenticated User
      ↓
Financial Context Builder
      ↓
Intent Router
      ↓
Specialized AI Agent
      ↓
Conversation History + Financial Data
      ↓
LLM Factory
      ↓
Groq / GPT-OSS 120B
      ↓
AI Response
      ↓
React UI
```

The AI is explicitly provided with the user's current financial context, allowing it to reason over actual transactions, budgets, financial summaries and available documents instead of generating generic responses.

---

## 🤖 AI Agents

FinVerse AI follows a modular agent architecture.

| Agent | Responsibility |
| :--- | :--- |
| **Chat Agent** | General financial conversations |
| **Expense Agent** | Spending and expense analysis |
| **Budget Agent** | Budget analysis and utilization |
| **Document Agent** | Financial document understanding |
| **Report Agent** | Personalized financial reports |
| **Planner Agent** | Financial planning workflows |

Agents inherit common functionality from a shared `BaseAgent`.

---

## 🔀 Intent Routing

The `IntentRouter` identifies the type of user request and routes it to the appropriate workflow.

```text
User Query
    │
    ▼
Intent Router
    │
    ├── expense
    ├── budget
    ├── document
    ├── report
    ├── planner
    └── chat
```

This prevents every request from being handled by a single monolithic AI prompt.

---

## 💾 Data Architecture

### PostgreSQL
Used for structured application and financial data:
* Users
* Transactions
* Categories
* Budgets
* Financial records

### ChromaDB
Used for semantic retrieval of information from uploaded documents.

```text
Financial Documents
        ↓
Document Processing
        ↓
Embeddings
        ↓
ChromaDB
        ↓
Relevant Context
        ↓
AI Agent
```

This allows FinVerse AI to combine structured financial data with unstructured document information.

---

## 🔎 Transaction Architecture

Transaction operations follow a repository-based design:

```text
API
 ↓
Service Layer
 ↓
Transaction Repository
 ↓
Transaction Query Builder
 ↓
SQLAlchemy
 ↓
PostgreSQL
```

The transaction query layer supports operations such as:
* Search
* Category filtering
* Income/expense filtering
* Date-range filtering
* Amount filtering
* Sorting
* Income/expense aggregation

Queries are scoped to the authenticated user to maintain data isolation.

---

## 📄 Document Intelligence

Users can upload financial documents such as:
* Bank statements
* Salary slips
* Receipts
* Invoices
* Other financial documents

The document pipeline processes the uploaded information and stores semantic representations in ChromaDB for retrieval during AI conversations.

---

## 📊 AI Financial Reports

FinVerse AI can generate personalized reports containing:
* Overall financial summary
* Income and expense analysis
* Budget performance
* Major spending categories
* Financial risks
* Positive observations
* Actionable recommendations

**Pipeline Example:**

```text
Financial Data
      ↓
Financial Analysis
      ↓
AI Report Generation
      ↓
Structured Markdown
      ↓
React UI
```

---

## 🔐 Security

* FinVerse AI uses JWT-based authentication and user-scoped database queries.
* Financial records are accessed using the authenticated user's identity, preventing users from accessing another user's financial information.
* Sensitive configuration such as API keys, database credentials, and authentication secrets are stored securely using environment variables.

---

## 🖥️ Frontend

Built with:
* React
* TypeScript
* Vite
* Tailwind CSS
* Framer Motion
* Lucide React
* React Markdown
* remark-gfm

The AI interface supports rich Markdown rendering including:
* Tables
* Headings
* Lists
* Bold text
* Financial formatting

---

## ⚙️ Backend

Built with:
* Python
* FastAPI
* SQLAlchemy
* Pydantic
* JWT Authentication

The backend follows a layered architecture separating:

```text
Routes
  ↓
Services
  ↓
Repositories
  ↓
Database
```

---

## 🤯 AI / ML Stack

* **LangGraph** — AI workflow orchestration
* **LangChain** — LLM integration and AI components
* **Groq** — LLM inference
* **GPT-OSS 120B** — Current AI model
* **ChromaDB** — Vector database
* **Sentence Transformers** — Embeddings

The LLM layer is abstracted through an `LLMFactory`, allowing different providers to be integrated without changing the core agent architecture.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS |
| **Backend** | Python, FastAPI |
| **Database** | PostgreSQL |
| **Vector DB** | ChromaDB |
| **ORM** | SQLAlchemy |
| **AI Orchestration** | LangGraph |
| **AI Framework** | LangChain |
| **LLM** | Groq / GPT-OSS 120B |
| **Embeddings** | Sentence Transformers |
| **Authentication** | JWT |
| **UI Animation** | Framer Motion |

---

## 📁 Project Structure

```text
FinVerseAI/
│
├── backend/
│   ├── ai/
│   │   ├── agents/
│   │   ├── prompts/
│   │   ├── intent_router.py
│   │   └── llm_factory.py
│   │
│   ├── models/
│   ├── repositories/
│   ├── services/
│   ├── routes/
│   └── main.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── layouts/
│   │   └── types/
│   │
│   └── package.json
│
└── README.md
```

---

## 🔑 Environment Configuration

Create the required environment configuration for the backend.

Example `.env`:

```env
DATABASE_URL=your_postgresql_connection
SECRET_KEY=your_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
CHROMA_DB_PATH=./chroma_db
```

> **Note:** Never commit API keys, passwords, or other secrets to the repository.

---

## ▶️ Running the Project

### Backend

```bash
cd backend

python -m venv venv
```

**Windows Activation:**
```bash
venv\Scripts\activate
```

**Install dependencies & run:**
```bash
pip install -r requirements.txt

uvicorn main:app --reload
```

### Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## 🔄 Example Interaction

```text
User:
    "Where can I reduce my expenses?"

        ↓

Intent Router:
    expense

        ↓

Expense Agent:
    Analyze current financial context

        ↓

Financial Context:
    Transactions
    Budgets
    Categories
    Financial Summary
    Conversation History

        ↓

Groq / GPT-OSS 120B

        ↓

FinVerse AI:
    Identifies major spending areas
    Explains why they matter
    Provides actionable recommendations
```

---

## 🎯 Project Goals

FinVerse AI aims to evolve from a traditional personal finance application into an intelligent financial operating system capable of:
* Understanding personal financial behavior
* Answering financial questions conversationally
* Analyzing transactions and budgets
* Understanding financial documents
* Generating personalized insights
* Helping users make better financial decisions

---

## 👨‍💻 Project

**FinVerse AI** — *AI-Powered Personal Financial Operating System*  
Built using modern full-stack engineering, AI orchestration, RAG, financial analytics, and modular agent architecture.
