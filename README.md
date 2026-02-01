# StudyMind AI
### Multi-Modal + Real-Time Sentiment-Aware AI Study Companion
**Built for Low-Resource Nigerian Higher Education — Hybrid & Online Contexts**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6.svg)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.11+-306998.svg)](https://www.python.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000.svg)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-009688.svg)](https://fastapi.tiangolo.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini%20API-1A73E8.svg)](https://ai.google.dev/)
[![Vercel](https://img.shields.io/badge/Hosted-Vercel-000000.svg)](https://vercel.com/)
[![HF Spaces](https://img.shields.io/badge/Backend-HuggingFace%20Spaces-FFD21E.svg)](https://huggingface.co/spaces)

> **GitHub:** [github.com/thetruesammyjay/studymind-ai](https://github.com/thetruesammyjay)

---

## Table of Contents

1. [Project Vision](#1-project-vision)
2. [What It Does](#2-what-it-does)
3. [Architecture Overview](#3-architecture-overview)
   - 3.1 [High-Level System Architecture](#31-high-level-system-architecture)
   - 3.2 [Frontend UI Architecture](#32-frontend-ui-architecture)
   - 3.3 [Voice Note Data Flow](#33-data-flow--voice-note-input)
   - 3.4 [Text Input Data Flow](#34-data-flow--text-input)
   - 3.5 [Real-Time Sentiment Pipeline](#35-real-time-sentiment-pipeline)
   - 3.6 [Offline-First Strategy](#36-offline-first-strategy)
   - 3.7 [WebSocket + SSE Communication](#37-websocket--sse-communication)
   - 3.8 [Database Entity Relationship](#38-database-entity-relationship)
4. [Tech Stack](#4-tech-stack)
5. [Getting Started](#5-getting-started)
6. [Environment Variables](#6-environment-variables)
7. [API Endpoints](#7-api-endpoints-summary)
8. [Deployment](#8-deployment)
9. [Roadmap](#9-roadmap)
10. [Contributing](#10-contributing)
11. [License](#11-license)

---

## 1. Project Vision

Nigerian higher education — particularly in hybrid and fully online contexts — faces compounding challenges: **unreliable internet**, **expensive mobile data**, and **no personalised academic feedback loop**. Students study alone, with no signal whether they are engaging well or quietly struggling.

**StudyMind AI** is a dark-theme, chat-first web application that feels native on both desktop and mobile. It lets students ask questions by **voice or text**, receives **streamed, markdown-rich responses** from Google's Gemini, and continuously tracks the student's **emotional state** in real time — surfacing it as a live badge without interrupting the study flow.

The app is architected **offline-first**: interactions queue locally and flush transparently when connectivity returns. The entire stack runs on **free or low-cost tiers** — Vercel for the frontend, Hugging Face Spaces for the backend, and Google's Gemini free-tier API for the AI engine.

---

## 2. What It Does

| User Action | System Response |
|---|---|
| Presses mic → speaks a question | Audio captured → sent to Gemini multimodal → transcribed → routed through the study pipeline |
| Types a question | Text sent via WebSocket → sentiment scored in parallel → Gemini streams a markdown response |
| Studies actively | Sentiment model scores mood continuously; a color-coded badge updates live via SSE |
| Network drops | Messages queue in IndexedDB; an offline banner appears; queue flushes on reconnect |
| Finishes a session | A summary card shows: topics covered, mood arc (sparkline), duration, progress delta |
| Switches topics | Session tabs let them keep multiple conversations open simultaneously |

---

## 3. Architecture Overview

---

### 3.1 High-Level System Architecture

```mermaid
graph TB
    subgraph Vercel["🌐 Vercel — Frontend"]
        direction TB
        NextApp["Next.js 15 App"]
        subgraph UI["UI Layer"]
            Sidebar["Sidebar<br/>(folders · history · mobile drawer)"]
            TopBar["TopBar<br/>(model selector · actions)"]
            Tabs["TabBar<br/>(multi-session tabs)"]
            Chat["ChatArea<br/>(MessageBubble · MarkdownRenderer)"]
            Input["InputBar<br/>(TextInput · VoiceRecorder · Attachments)"]
            Stats["TokenStatsBar<br/>(tok/sec · tokens · time · stop reason)"]
            Badge["SentimentBadge<br/>(live mood pill)"]
        end
        subgraph State["State and Services"]
            Zustand["Zustand Stores<br/>(auth · session · tab · sidebar · offline)"]
            Hooks["Custom Hooks<br/>(useVoiceInput · useTabs · useSidebar · useOfflineQueue)"]
            Services["Services<br/>(api · websocket · sse · storage)"]
        end
        NextApp --> UI
        NextApp --> State
    end

    subgraph HFSpaces["⚙️ Hugging Face Spaces — Backend Docker"]
        direction TB
        FastAPI["FastAPI App"]
        subgraph Routers["Routers"]
            AuthR["auth"]
            ChatR["chat"]
            VoiceR["voice"]
            SentR["sentiment SSE"]
            SessR["sessions"]
        end
        subgraph Svcs["Services"]
            GeminiSvc["gemini_service<br/>(streaming · multimodal)"]
            VoiceSvc["voice_service<br/>(audio to Gemini STT)"]
            SentimentSvc["sentiment_service<br/>(HF model)"]
            SessionSvc["session_service<br/>(context window mgmt)"]
        end
        WSHandler["WebSocket Handler<br/>(ConnectionManager)"]
        HFModel["HuggingFace Sentiment Model<br/>(co-hosted · BERT-based)"]
        FastAPI --> Routers
        FastAPI --> WSHandler
        Routers --> Svcs
        Svcs --> HFModel
    end

    subgraph External["☁️ External Services"]
        Gemini["Google Gemini API<br/>(Free Tier · gemini-2.0-flash)"]
        PG[("PostgreSQL<br/>(Neon / Supabase)")]
        Redis[("Redis<br/>(Upstash)")]
    end

    Vercel -->|"REST · WebSocket · SSE"| HFSpaces
    GeminiSvc -->|"streaming prompts"| Gemini
    Gemini -->|"streamed tokens"| GeminiSvc
    VoiceSvc -->|"multimodal audio"| Gemini
    Svcs -->|"read / write"| PG
    Svcs <-->|"cache · Pub/Sub"| Redis
    Redis -->|"sentiment event"| SentR
```

---

### 3.2 Frontend UI Architecture

```mermaid
graph LR
    subgraph Shell["Shell Layout"]
        direction TB
        SD["Sidebar<br/>───────────<br/>New Folder<br/>Folder Group<br/>  Chat Entry 1<br/>  Chat Entry 2<br/>  Chat Entry 3<br/>───────────<br/>Settings"]
        Main["Main Area"]
    end

    subgraph MainArea["Main Area"]
        direction TB
        TB["TopBar: Model Selector + Actions"]
        TabStrip["TabBar: Tab A + Tab B + New"]
        ChatColumn["ChatArea scrollable"]
        InputRow["InputBar"]
    end

    subgraph ChatColumn2["ChatArea Detail"]
        direction TB
        Msg1["User message"]
        Msg2["AI message with MarkdownRenderer<br/>Stats: tok/sec · tokens · time · stop reason"]
        Msg3["Next user message"]
    end

    subgraph InputRow2["InputBar Detail"]
        direction LR
        Plus["Plus button"]
        Mic["Mic button"]
        TextBox["Send a message to the model"]
        Pills["Chat with Files toggle"]
        Send["Send arrow"]
    end

    Shell --> SD
    Shell --> Main
    Main --> TB
    Main --> TabStrip
    Main --> ChatColumn
    Main --> InputRow
    ChatColumn --> ChatColumn2
    InputRow --> InputRow2

    style SD fill:#1a1a1a,color:#ccc
    style TB fill:#111111,color:#eee
    style TabStrip fill:#1e1e1e,color:#ddd
    style ChatColumn2 fill:#0d0d0d,color:#eee
    style InputRow2 fill:#1a1a1a,color:#ccc
```

---

### 3.3 Data Flow — Voice Note Input

```mermaid
sequenceDiagram
    participant S as Student Browser
    participant V as VoiceRecorder Hook
    participant WS as WebSocket
    participant B as FastAPI on HF Spaces
    participant G as Gemini API
    participant SM as Sentiment Model HF
    participant R as Redis

    S->>V: User presses mic button
    V->>V: MediaRecorder captures audio blob
    V->>V: Blob converted to base64
    V->>WS: Emit voice_message frame
    WS->>B: Deliver to WebSocket handler
    B->>B: Route to voice_service
    B->>G: POST multimodal request with audio
    G-->>B: Return transcript text
    B->>SM: Score sentiment on transcript
    SM-->>B: Return label and confidence
    B->>R: PUBLISH sentiment event to session channel
    B->>G: Build study prompt with history and transcript
    G-->>B: Stream response tokens
    B-->>WS: Forward tokens chunk by chunk
    WS-->>S: Render streamed tokens in ChatBubble
    R-->>S: SSE pushes SentimentBadge update
    S->>S: TokenStatsBar updates live
```

---

### 3.4 Data Flow — Text Input

```mermaid
sequenceDiagram
    participant S as Student Browser
    participant WS as WebSocket
    participant B as FastAPI on HF Spaces
    participant G as Gemini API
    participant SM as Sentiment Model
    participant R as Redis
    participant DB as PostgreSQL

    S->>WS: Send text frame with content and session_id
    WS->>B: Deliver to WebSocket handler
    B->>DB: Persist message to StudySession
    B->>SM: Score sentiment in parallel
    SM-->>B: Return label and confidence
    B->>R: PUBLISH sentiment event
    B->>G: Build prompt with system template and context
    G-->>B: Stream response tokens
    B-->>WS: Forward each token chunk to client
    WS-->>S: MarkdownRenderer renders streamed chunks live
    S->>S: TokenStatsBar tracks tok/sec and elapsed time
    R-->>S: SSE delivers sentiment badge update
    S->>S: SentimentBadge color transitions
```

---

### 3.5 Real-Time Sentiment Pipeline

```mermaid
flowchart LR
    A["New message text<br/>(voice transcript or typed)"]
    -->|"raw text"| B["HuggingFace Sentiment Model<br/>(BERT · runs on HF Spaces)"]
    B -->|"label + confidence"| C{"Confidence<br/>above threshold?"}

    C -->|"Yes"| D["Accept result<br/>persist to DB"]
    C -->|"No"| E["Re-score with<br/>fallback or retry"]
    E --> B

    D --> F["PUBLISH to Redis<br/>Pub/Sub channel"]
    F --> G["SSE Endpoint<br/>/events/sentiment/session_id"]
    G --> H["SentimentBadge<br/>updates in real time"]
    H --> I["Color transitions:<br/>green=focused · blue=confident<br/>yellow=confused · red=frustrated"]

    style A fill:#1a1a2e,color:#eee
    style B fill:#16213e,color:#eee
    style C fill:#0f3460,color:#eee
    style D fill:#2d6a4f,color:#eee
    style E fill:#e76f51,color:#eee
    style F fill:#457b9d,color:#eee
    style G fill:#457b9d,color:#eee
    style H fill:#1d3557,color:#eee
    style I fill:#1a1a2e,color:#eee
```

---

### 3.6 Offline-First Strategy

```mermaid
flowchart TD
    A["User sends message"]
    --> B{"Network<br/>available?"}

    B -->|"Yes"| C["Send immediately<br/>via WebSocket"]
    C --> D["Gemini processes<br/>and streams reply"]
    D --> E["Cache response<br/>in IndexedDB"]

    B -->|"No"| F["Enqueue in IndexedDB<br/>(ordered and deduplicated)"]
    F --> G["OfflineBanner shown<br/>with pending count badge"]
    G --> H{"Network<br/>restored?"}
    H -->|"Yes"| I["Flush queue<br/>(sequential and ordered)"]
    I --> C
    H -->|"No"| G

    E --> J["Serve cached<br/>responses while offline"]

    style A fill:#1a1a2e,color:#eee
    style B fill:#0f3460,color:#eee
    style C fill:#2d6a4f,color:#eee
    style D fill:#2d6a4f,color:#eee
    style E fill:#457b9d,color:#eee
    style F fill:#e76f51,color:#eee
    style G fill:#e76f51,color:#fff
    style H fill:#0f3460,color:#eee
    style I fill:#e9c46a,color:#1a1a2e
    style J fill:#457b9d,color:#eee
```

---

### 3.7 WebSocket + SSE Communication

```mermaid
graph LR
    subgraph Browser["Browser on Vercel"]
        ChatUI["ChatArea<br/>(useStudySession hook)"]
        BadgeUI["SentimentBadge<br/>(useSentimentStream hook)"]
    end

    subgraph HFSpaces["HF Spaces Backend"]
        WSEndpoint["WebSocket<br/>/ws/study/session_id<br/>bi-directional"]
        SSEEndpoint["SSE<br/>/events/sentiment/session_id<br/>one-way push"]
        ConnMgr["ConnectionManager<br/>(pool and broadcast)"]
        PubSub["Redis Pub/Sub<br/>(sentiment channel)"]
    end

    ChatUI <-->|"send question and receive streamed tokens"| WSEndpoint
    WSEndpoint <--> ConnMgr
    ConnMgr <--> PubSub

    PubSub -->|"sentiment event published after scoring"| SSEEndpoint
    SSEEndpoint -->|"Server-Sent Event push to client"| BadgeUI

    style ChatUI fill:#1a1a2e,color:#eee
    style BadgeUI fill:#1a1a2e,color:#eee
    style WSEndpoint fill:#16213e,color:#eee
    style SSEEndpoint fill:#16213e,color:#eee
    style ConnMgr fill:#0f3460,color:#eee
    style PubSub fill:#e76f51,color:#eee
```

---

### 3.8 Database Entity Relationship

```mermaid
erDiagram
    USER {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        timestamp created_at
        timestamp updated_at
    }

    PROFILE {
        uuid id PK
        uuid user_id FK
        string institution
        string level
        string major
        string preferred_language
        boolean data_saver_mode
    }

    STUDY_SESSION {
        uuid id PK
        uuid user_id FK
        uuid subject_id FK
        string status
        string tab_label
        timestamp started_at
        timestamp ended_at
        text summary
    }

    MESSAGE {
        uuid id PK
        uuid session_id FK
        string role
        text content
        string input_mode
        integer token_count
        float tokens_per_sec
        float duration_secs
        string stop_reason
        timestamp created_at
    }

    SENTIMENT_RECORD {
        uuid id PK
        uuid session_id FK
        uuid message_id FK
        string label
        float confidence
        timestamp recorded_at
    }

    SUBJECT {
        uuid id PK
        string name
        string department
        string institution_code
    }

    TOPIC {
        uuid id PK
        uuid subject_id FK
        string title
        string description
        integer order_index
    }

    PROGRESS_SNAPSHOT {
        uuid id PK
        uuid user_id FK
        uuid subject_id FK
        integer topics_completed
        integer sessions_count
        integer streak_days
        timestamp snapshot_at
    }

    USER ||--o| PROFILE : "has"
    USER ||--o{ STUDY_SESSION : "owns"
    STUDY_SESSION ||--o{ MESSAGE : "contains"
    STUDY_SESSION ||--o{ SENTIMENT_RECORD : "tracks"
    MESSAGE ||--o| SENTIMENT_RECORD : "scored by"
    SUBJECT ||--o{ STUDY_SESSION : "used in"
    SUBJECT ||--o{ TOPIC : "contains"
    USER ||--o{ PROGRESS_SNAPSHOT : "has"
    SUBJECT ||--o{ PROGRESS_SNAPSHOT : "tracked in"
```

---

## 4. Tech Stack

| Category | Technology | Why |
|---|---|---|
| **Frontend** | Next.js 15 (App Router) | File-based routing, SSR/SSG, seamless Vercel deployment |
| **Language** | TypeScript 5.x | Type safety across a complex real-time frontend |
| **Styling** | Tailwind CSS | Utility-first; dark theme via CSS variables; responsive mobile-first |
| **State** | Zustand | Minimal boilerplate; async-friendly; works well with WebSocket state |
| **Backend** | FastAPI (Python 3.11+) | Async-native; WebSocket + SSE built-in; auto OpenAPI docs |
| **ORM** | SQLAlchemy 2.0 (async) | Mature, async session support |
| **Migrations** | Alembic | Industry-standard for SQLAlchemy |
| **Database** | PostgreSQL (Neon / Supabase) | Managed, serverless-friendly, ACID |
| **Cache / Pub-Sub** | Redis (Upstash) | Serverless Redis; sub-ms pub/sub for sentiment events |
| **LLM + STT** | Google Gemini API — gemini-2.0-flash (Free Tier) | Multimodal handles audio + text; streaming; generous free quota |
| **Sentiment** | HuggingFace Transformers (BERT) | Runs co-hosted on HF Spaces; no extra infra cost |
| **Real-Time** | WebSocket (chat), SSE (sentiment) | WS = bi-directional streaming; SSE = lightweight one-way mood push |
| **Offline** | IndexedDB + queue sync | Persistent local queue; works on 2G / zero connectivity |
| **Hosting** | Vercel (frontend), HF Spaces (backend) | Both have generous free tiers; zero-config deploy |

---

## 5. Getting Started

### Prerequisites

- **Node.js** 18+ and **npm** 8+
- **Python** 3.11+
- A **Google Gemini API key** (free tier — see [ai.google.dev](https://ai.google.dev))
- A **PostgreSQL** connection string (Neon or Supabase free tier)
- A **Redis** URL (Upstash free tier)

### Environment Setup

```bash
# 1. Clone
git clone https://github.com/thetruesammyjay/studymind-ai.git
cd studymind-ai

# 2. Copy env template
cp .env.example .env

# 3. Fill in your keys (see Section 6)
```

### Running Locally

```bash
# ── Frontend (Terminal 1) ──
cd frontend
npm install
npm run dev
# → http://localhost:3000

# ── Backend (Terminal 2) ──
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
# → http://localhost:8000
# → Docs at http://localhost:8000/docs
```

> **Note:** For local development, set `NEXT_PUBLIC_API_BASE_URL=http://localhost:8000` in `frontend/.env.local`.

---

## 6. Environment Variables

### Frontend (`frontend/.env.local`)

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Backend URL — `http://localhost:8000` (dev) or your HF Spaces URL (prod) |
| `NEXT_PUBLIC_WS_BASE_URL` | WebSocket URL — `ws://localhost:8000` (dev) or `wss://your-hf-space.hf.space` |

### Backend (`backend/.env` or HF Spaces Secrets)

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+asyncpg://user:pass@host:5432/studymind` |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379/0` or Upstash URL |
| `JWT_SECRET` | 64-char secret for JWT signing | `your-64-char-secret-here` |
| `GEMINI_API_KEY` | Google Gemini API key (free tier) | `AIza...` |
| `GEMINI_MODEL` | Model identifier | `gemini-2.0-flash` |
| `CORS_ORIGIN` | Vercel frontend URL for CORS | `https://studymind-ai.vercel.app` |

---

## 7. API Endpoints Summary

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Create account |
| POST | `/api/v1/auth/login` | Login → JWT tokens |
| POST | `/api/v1/auth/refresh` | Refresh access token |
| POST | `/api/v1/voice/transcribe` | Upload audio → Gemini transcription |
| POST | `/api/v1/chat/send` | Send text → queue Gemini reply |
| WS | `/ws/study/{session_id}` | Bi-directional: send messages, receive streamed tokens |
| GET | `/events/sentiment/{session_id}` | SSE: real-time sentiment badge updates |
| GET | `/api/v1/sessions` | List user's study sessions |
| POST | `/api/v1/sessions` | Create new session |
| GET | `/api/v1/sessions/{id}` | Session detail + messages + token stats |
| GET | `/api/v1/subjects` | Subject catalogue |
| GET | `/api/v1/subjects/{id}/topics` | Topics within a subject |
| GET | `/api/v1/progress` | Progress dashboard data |
| GET | `/api/v1/health` | Health check for HF Spaces probe |

---

## 8. Deployment

### Frontend → Vercel

1. Push the repo to GitHub
2. Import the repo at [vercel.com](https://vercel.com)
3. Set **Root Directory** to `frontend`
4. Add env vars (`NEXT_PUBLIC_API_BASE_URL` and `NEXT_PUBLIC_WS_BASE_URL`) pointing to your HF Spaces backend
5. Deploy — Vercel auto-deploys on every push to `main`

### Backend → Hugging Face Spaces

1. Create a new Space at [huggingface.co/spaces](https://huggingface.co/spaces)
2. Choose **Docker** as the SDK
3. Link your GitHub repo (or push directly)
4. Set **Docker root** to `backend/`
5. Add all backend env vars as **Secrets** in Space settings
6. The `Dockerfile` in `backend/` handles everything — HF Spaces builds and runs automatically

> **Note:** HF Spaces free tier runs on CPU. The BERT sentiment model runs fine on CPU. Gemini API calls are outbound HTTP — no GPU needed on the backend.

---

## 9. Roadmap

| Phase | Milestone | Status |
|---|---|---|
| **Phase 1** | Core text chat + Gemini streaming | 🔲 Planned |
| **Phase 2** | Dark-theme UI: sidebar, tabs, markdown renderer, token stats bar | 🔲 Planned |
| **Phase 3** | Voice input pipeline (Gemini multimodal STT) | 🔲 Planned |
| **Phase 4** | Real-time sentiment scoring + SSE badge | 🔲 Planned |
| **Phase 5** | Offline-first queue + IndexedDB sync | 🔲 Planned |
| **Phase 6** | Nigerian curriculum seeding (FUTA, UNIBADAN, UNILAG) | 🔲 Planned |
| **Phase 7** | Progress tracking + session summary cards | 🔲 Planned |
| **Phase 8** | Mobile UX polish: drawer sidebar, touch gestures, haptic feedback | 🔲 Planned |
| **Phase 9** | Yoruba / Igbo / Hausa language support | 🔲 Planned |

---

## 10. Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit with clear, atomic messages
4. Open a Pull Request against `main`
5. All tests must pass before merge

---

## 11. License

MIT License. See [LICENSE](LICENSE).

---

*Built with the belief that every Nigerian student deserves intelligent, accessible, and responsive academic support — regardless of their internet connection.*
