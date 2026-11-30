# CortexAI

A multi-agent AI chat platform. A router LLM inspects every message and dispatches it to the specialist agent best suited to answer — general chat, web search, code generation, PDF/PPT authoring, image generation, or document Q&A — all behind a microservice backend with Google sign-in, a credit system, and Razorpay billing.

---

## Table of contents

- [How it works](#how-it-works)
- [Features](#features)
- [Architecture](#architecture)
- [The agent graph](#the-agent-graph)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [API reference](#api-reference)
- [Credits, plans and rate limits](#credits-plans-and-rate-limits)
- [Deployment](#deployment)
- [Project structure](#project-structure)

---

## How it works

```
User message
     │
     ▼
┌──────────┐   session cookie → Redis lookup → x-user-id header
│ Gateway  │
└────┬─────┘
     │ /api/agent
     ▼
┌──────────────────────────────────────────────┐
│ Agent service (LangGraph StateGraph)         │
│                                              │
│   __start__ → router ──┬─→ chat ─────────┐   │
│                        ├─→ search → chat │   │
│                        ├─→ coding ───────┤   │
│                        ├─→ pdf ──────────┤   │
│                        ├─→ ppt ──────────┼──→ __end__
│                        ├─→ vision ───────┤   │
│                        ├─→ pdfRag ───────┤   │
│                        └─→ imageAnalyzer ┘   │
└──────────────────────────────────────────────┘
     │
     ├─→ Chat service   (persist message to MongoDB)
     ├─→ Auth service   (deduct credits)
     └─→ Redis          (conversation memory, rate limits)
```

The [router](backend/services/agent/graph/router.js) resolves the target agent in three tiers:

1. **Explicit** — the client sent an `agent` value other than `"auto"`; honour it.
2. **File-based** — an uploaded `application/pdf` goes to `pdfRag`, an `image/*` goes to `imageAnalyzer`.
3. **LLM classification** — otherwise a fast model is asked to return exactly one agent name.

## Features

- **Automatic agent routing** — no mode switching; ask a question and the right specialist handles it.
- **Web search** — Tavily-backed retrieval; results are piped into the chat agent for synthesis.
- **Code generation** — returns structured *artifacts* (multi-file bundles) rendered in a Monaco editor.
- **Document generation** — produces real `.pdf` (pdfkit) and `.pptx` (pptxgenjs) files, uploaded to S3.
- **Image generation** — the prompt is first rewritten by an LLM into a detailed image prompt.
- **Chat with your PDF** — upload a PDF, it is chunked, embedded with Gemini, and stored in Qdrant for retrieval.
- **Image understanding** — upload an image and ask questions about it.
- **Conversation memory** — the last 20 turns are cached in Redis (24h TTL) and fall back to MongoDB.
- **Auth & billing** — Firebase Google sign-in, server-side sessions, credit metering, Razorpay checkout.
- **Per-agent rate limiting** — per-minute quotas enforced in Redis.

## Architecture

Five Node/Express services. Only the gateway is publicly exposed; it authenticates each request and forwards the caller's identity downstream as an `x-user-id` header.

| Service | Port | Responsibility |
|---|---|---|
| [gateway](backend/gateway/) | 8000 | Auth middleware, CORS, request proxying |
| [auth](backend/services/auth/) | 8001 | Firebase token verification, users, sessions, credits |
| [chat](backend/services/chat/) | 8002 | Conversations and message history |
| [agent](backend/services/agent/) | 8003 | The LangGraph agent swarm |
| [billing](backend/services/billing/) | 8004 | Razorpay orders, payment verification, plan upgrades |

**Sessions are server-side.** On login the auth service verifies the Firebase ID token, mints a UUID session, and writes it to Redis under `session-<id>` (7-day TTL) alongside a reverse pointer `user-session-<userId>`. The browser only ever holds an opaque `httpOnly` cookie. The gateway's [protect middleware](backend/gateway/middleware/auth.middleware.js) resolves that cookie on every request, and [proxyWithHeader](backend/gateway/utils/proxyWithHeader.js) injects `x-user-id` for downstream services. Because the reverse pointer exists, credit deductions and plan upgrades can rewrite the live session in place — the user's balance updates without re-login.

`backend/shared/` holds the single Redis client imported by the gateway and every service that needs it. Each Dockerfile copies both its own service directory and `shared/`, which is why images are built with `backend` as the build context.

## The agent graph

Defined in [graph/graph.js](backend/services/agent/graph/graph.js) using LangGraph's `StateGraph`. Shared state ([state.js](backend/services/agent/graph/state.js)) carries `prompt`, `agent`, `aiResponse`, `searchResults`, `images`, `artifacts`, `conversationId`, `userId` and `file`.

| Agent | Purpose | Model / service |
|---|---|---|
| `chat` | General conversation and explanation | Groq `openai/gpt-oss-120b` |
| `search` | Live web lookup, then hands off to `chat` | Tavily + Groq |
| `coding` | Code generation and debugging, emits artifacts | OpenRouter `deepseek/deepseek-chat` |
| `pdf` | Generates a downloadable PDF | Groq + pdfkit → S3 |
| `ppt` | Generates a downloadable PPTX | Groq + pptxgenjs → S3 |
| `vision` | Text-to-image generation | Groq (prompt rewrite) + Pollinations |
| `pdfRag` | Retrieval-augmented Q&A over an uploaded PDF | Gemini embeddings + Qdrant |
| `imageAnalyzer` | Visual question answering | Gemini 2.5 Flash |

`search` is the only agent with an outgoing edge to another agent; every other agent terminates the graph. Model selection is centralised in [llmModels.js](backend/services/agent/config/llmModels.js) — swap a provider there and every agent using it follows.

## Tech stack

**Backend** — Node.js, Express 5, LangGraph, LangChain, MongoDB (Mongoose), Redis (ioredis), Qdrant, AWS S3, Firebase Admin, Razorpay, Multer.

**Models** — Groq (`gpt-oss-120b`), Google Gemini (`gemini-2.5-flash`, `gemini-embedding-001`), OpenRouter (`deepseek-chat`), Tavily search, Pollinations image generation.

**Frontend** — React 19, Vite 8, Tailwind CSS 4, Redux Toolkit, Firebase Auth, Monaco Editor, react-markdown, Motion.

**Infrastructure** — Docker, AWS ECR + ECS, S3 + CloudFront, GitHub Actions.

## Getting started

### Prerequisites

- Node.js 20+
- Docker (for the local Redis container)
- A MongoDB database (Atlas or local)
- A Qdrant instance (cloud or local) — required for PDF chat
- API keys: Groq, Google AI, OpenRouter, Tavily
- A Firebase project with Google sign-in enabled
- AWS credentials with an S3 bucket — required for PDF/PPT generation
- Razorpay test keys — required for billing

### 1. Clone and install

```bash
git clone <repository-url>
cd 1.cortexAI

# shared backend dependency (the Redis client)
cd backend && npm install

# each service
cd gateway            && npm install && cd ..
cd services/auth      && npm install && cd ../..
cd services/chat      && npm install && cd ../..
cd services/agent     && npm install && cd ../..
cd services/billing   && npm install && cd ../..

# frontend
cd ../frontend && npm install
```

### 2. Configure environment

Create a `.env` in `backend/gateway/`, in each directory under `backend/services/`, and in `frontend/`. See [Environment variables](#environment-variables) for the required keys.

Also place your Firebase service account JSON at `backend/services/auth/serviceAccountKey.json`.

> These files contain live credentials and are git-ignored. Never commit them.

### 3. Start Redis

```bash
cd backend
docker compose up -d
```

### 4. Run the services

Each service needs its own terminal, run from the repository root:

```bash
cd backend/gateway          && npm run dev   # :8000
cd backend/services/auth    && npm run dev   # :8001
cd backend/services/chat    && npm run dev   # :8002
cd backend/services/agent   && npm run dev   # :8003
cd backend/services/billing && npm run dev   # :8004
cd frontend                 && npm run dev   # :5173
```

Open the Vite dev server URL and sign in with Google.

## Environment variables

Every service reads `PORT`. The ports below match the values baked into the Dockerfiles and the local defaults.

**`backend/gateway/.env`**

| Key | Description |
|---|---|
| `PORT` | `8000` |
| `AUTH_SERVICE` / `CHAT_SERVICE` / `AGENT_SERVICE` / `BILLING_SERVICE` | Base URLs of each downstream service |
| `FRONTEND_URL` | Allowed CORS origin (credentials are sent, so this cannot be `*`) |
| `REDIS_URL` | Redis connection string |

**`backend/services/auth/.env`** — `PORT`, `MONGODB_URI`, `REDIS_URL`

**`backend/services/chat/.env`** — `PORT`, `MONGODB_URI`

**`backend/services/agent/.env`**

| Key | Description |
|---|---|
| `PORT`, `MONGODB_URI`, `REDIS_URL` | Core infrastructure |
| `CHAT_SERVICE`, `AUTH_SERVICE` | For persisting messages and deducting credits |
| `GROQ_API_KEY`, `GOOGLE_API_KEY`, `OPENROUTER_API_KEY` | LLM providers |
| `TAVILY_API_KEY` | Web search |
| `QDRANT_URL`, `QDRANT_API_KEY` | Vector store for PDF RAG |
| `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_KEY`, `AWS_BUCKET_NAME` | S3 storage for generated files |

**`backend/services/billing/.env`** — `PORT`, `MONGODB_URI`, `AUTH_SERVICE`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`

**`frontend/.env`** — `VITE_FIREBASE_API_KEY`, `VITE_RAZORPAY_KEY_ID`, `VITE_SERVER_URL`

## API reference

All routes are reached through the gateway. Everything except `/api/auth/*` requires a valid session cookie.

### Auth — `/api/auth`

| Method | Path | Body | Description |
|---|---|---|---|
| `POST` | `/login` | `{ token }` | Verifies a Firebase ID token, creates the user on first sight, sets the session cookie |
| `GET` | `/logout` | — | Destroys the session and clears the cookie |
| `POST` | `/update-plan` | `{ plan, credits, userId }` | Applies a purchased plan (called by the billing service) |
| `POST` | `/deduct-credits` | `{ userId, agent }` | Charges the per-agent cost |

`GET /api/me` on the gateway returns the current session payload.

### Chat — `/api/chat`

| Method | Path | Description |
|---|---|---|
| `GET` | `/create-conversation` | Starts a new conversation |
| `GET` | `/get-conversations` | Lists the caller's conversations |
| `POST` | `/update-conversation` | Renames a conversation |
| `POST` | `/save-message` | Persists a message |
| `GET` | `/get-messages/:conversationId` | Returns a conversation's history |

### Agent — `/api/agent`

| Method | Path | Description |
|---|---|---|
| `POST` | `/chat` | The single entry point into the agent graph |

Sent as `multipart/form-data`:

| Field | Description |
|---|---|
| `prompt` | The user message |
| `conversationId` | Conversation to append to |
| `agent` | An agent name, or `auto` to let the router decide |
| `file` | Optional. PDF or image, max 20 MB |

Responds with `{ answer, images, artifacts }`.

### Billing — `/api/billing`

| Method | Path | Description |
|---|---|---|
| `POST` | `/create` | Creates a Razorpay order for a plan |
| `POST` | `/verify` | Verifies the payment signature and credits the account |

## Credits, plans and rate limits

New users start on the **free** plan with 100 credits.

| Plan | Price | Credits | Validity |
|---|---|---|---|
| Free | ₹0 | 100 | 30 days |
| Starter | ₹199 | 500 | 30 days |
| Pro | ₹499 | 1000 | 30 days |

Each request is charged by agent ([auth.controller.js](backend/services/auth/controllers/auth.controller.js)):

| Agent | Credits |
|---|---|
| `chat` | 1 |
| `search` | 5 |
| `coding`, `pdf`, `ppt`, `vision` | 10 |

Independently of credits, [agentLimit.js](backend/services/agent/config/agentLimit.js) enforces per-minute request caps in Redis — 20/min for `chat`, 5/min for every other agent. Exceeding one returns `429` with a `retryAfter` hint.

## Deployment

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) runs on every push to `main`:

**`deploy-backend`** — builds all five images (with `backend` as the build context so `shared/` is included), pushes them to ECR, then forces a new deployment on each ECS service.

**`deploy-frontend`** — runs after the backend job; builds the Vite bundle, syncs it to S3 with `--delete`, and invalidates the CloudFront distribution.

Required repository secrets:

`AWS_REGION`, `AWS_ACCOUNT_ID`, `AWS_ACCESS_KEY`, `AWS_SECRET_ACCESS_KEY`, `ECS_CLUSTER`, `GATEWAY_SERVICE`, `AUTH_SERVICE`, `CHAT_SERVICE`, `AGENT_SERVICE`, `BILLING_SERVICE`, `S3_BUCKET`, `CLOUDFRONT_DISTRIBUTION_ID`

## Project structure

```
.
├── .github/workflows/deploy.yml   CI/CD to ECR, ECS, S3 and CloudFront
├── backend
│   ├── docker-compose.yml         local Redis
│   ├── shared/redis/              Redis client shared by all services
│   ├── gateway/                   auth middleware + reverse proxy
│   └── services
│       ├── auth/                  Firebase auth, users, sessions, credits
│       ├── chat/                  conversations and messages
│       ├── billing/               Razorpay orders and verification
│       └── agent
│           ├── graph/             StateGraph, router, shared state
│           ├── agents/            the eight specialist agents
│           ├── config/            models, embeddings, vector db, limits, memory
│           └── utils/             PDF/PPT generation, S3 helpers, credits
└── frontend
    ├── src/components/            ChatArea, MessageList, Artifact, BillingDrawer…
    ├── src/features/              API call wrappers
    ├── src/redux/                 user, conversation and message slices
    └── utils/                     axios instance, Firebase client
```
