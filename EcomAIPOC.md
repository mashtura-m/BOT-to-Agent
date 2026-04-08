# 🛍️ EcomAI — Intelligent Commerce Agent (POC)

> AI-powered shopping agent with RAG-based inventory grounding for e-commerce platforms.  
> Built with Node.js · React · LangChain.js · Anthropic Claude · Pinecone

---

## 📋 Overview

EcomAI is a conversational AI agent that acts as an intelligent sales associate for your e-commerce platform. It handles product discovery (text & image), cart management, checkout orchestration, and contextual recommendations — all grounded exclusively in live inventory data via a RAG pipeline.

| Capability | Description |
|---|---|
| 🔍 Product Discovery | Natural language + image-based product search |
| 🛒 Cart & Checkout | Auto-checkout for auth users; link for guests |
| 💡 Recommendations | Intent-aware, inventory-bound suggestions |
| 🚫 Boundary Enforcement | Never references out-of-inventory products |

---

## 🏗️ Repository Structure

```
ecomai-poc/
├── README.md
├── .env.example
├── package.json
│
├── backend/
│   ├── server.js
│   ├── routes/
│   │   ├── chat.routes.js
│   │   ├── cart.routes.js
│   │   └── checkout.routes.js
│   ├── services/
│   │   ├── ragService.js          ← Core RAG pipeline
│   │   ├── agentService.js        ← Claude orchestration
│   │   ├── intentService.js       ← Intent classification
│   │   ├── imageService.js        ← Vision → caption → RAG
│   │   ├── cartService.js         ← Cart & checkout logic
│   │   └── recommendService.js    ← Recommendation engine
│   ├── ingest/
│   │   └── inventoryIngest.js     ← DB → Pinecone ingestion
│   └── middleware/
│       ├── authMiddleware.js
│       └── rateLimiter.js
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── ChatWidget.jsx
│   │   │   ├── MessageBubble.jsx
│   │   │   ├── ProductCard.jsx
│   │   │   └── ImageUpload.jsx
│   │   └── hooks/
│   │       └── useChat.js
│   └── index.html
│
└── docs/
    ├── POC_DOCUMENT.md
    ├── API_SPEC.md
    ├── RAG_FLOW.md
    └── ENV_SETUP.md
```

---

## ⚙️ Prerequisites

- Node.js v18+
- PostgreSQL (existing platform DB)
- Redis (local or managed)
- Accounts: [Anthropic](https://console.anthropic.com), [OpenAI](https://platform.openai.com), [Pinecone](https://pinecone.io)

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/your-org/ecomai-poc.git
cd ecomai-poc

# 2. Install all dependencies
npm install

# 3. Configure environment
cp .env.example .env
# Edit .env with your API keys (see ENV_SETUP.md)

# 4. Ingest inventory into Pinecone (run once)
node backend/ingest/inventoryIngest.js

# 5. Start backend (port 3001)
npm run dev:backend

# 6. Start frontend (port 3000) — new terminal
npm run dev:frontend

# 7. Open http://localhost:3000
```

---

## 🔑 Environment Variables

```env
# Anthropic
ANTHROPIC_API_KEY=

# OpenAI (Embeddings)
OPENAI_API_KEY=

# Pinecone
PINECONE_API_KEY=
PINECONE_INDEX_NAME=ecomai-products
PINECONE_ENVIRONMENT=us-east-1-aws

# Redis
REDIS_URL=redis://localhost:6379

# Platform Database
DATABASE_URL=postgresql://user:pass@localhost:5432/ecomdb

# Platform APIs
CART_API_BASE_URL=https://your-platform.com/api/cart
CHECKOUT_API_BASE_URL=https://your-platform.com/api/checkout
AUTH_API_BASE_URL=https://your-platform.com/api/auth

# App
PORT=3001
NODE_ENV=development
```

---

## 🔄 RAG Pipeline Flow

```
User Query / Image
       ↓
  [Embed Query]  ←─ text-embedding-3-small
       ↓
  [Pinecone Search]  ←─ Top-5 products (in-stock filter)
       ↓
  [Augment Prompt]  ←─ Inject product chunks into system prompt
       ↓
  [Claude Sonnet 4]  ←─ Response grounded ONLY in retrieved context
       ↓
  [Post-filter]  ←─ Validate SKUs in response exist in inventory
       ↓
  Customer Response
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/chat` | Send message / image to EcomAI |
| POST | `/api/cart/add` | Add product to cart |
| POST | `/api/checkout` | Initiate checkout (auth required) |
| GET | `/api/checkout/link` | Get checkout URL (guest) |

See `docs/API_SPEC.md` for full request/response schemas.

---

## 🧪 Running Tests

```bash
# Unit tests
npm run test

# Integration tests (requires .env)
npm run test:integration

# LLM response quality audit (LangSmith)
npm run audit:llm
```

---

## 💰 Cost Optimisation Features

| Feature | Implementation |
|---|---|
| RAG (Top-5 retrieval) | 97% token reduction vs. full catalogue |
| Session pruning | Last 6 turns only sent to LLM |
| Embedding cache | Redis-cached frequent query embeddings |
| Model tiering | Lightweight model for intent; Sonnet for generation |
| Rate limiting | Per-user throttle via `rateLimiter.js` |

---

## 📊 POC Success Metrics

- [ ] ≥ 90% query-to-product match accuracy
- [ ] ≥ 80% image query accuracy  
- [ ] 100% guest checkout link generation
- [ ] 0% out-of-inventory responses
- [ ] < $0.003 average cost per session
- [ ] < 3s response latency (p95)

---

## 🤝 Contributing (Engineering Team)

1. Branch from `develop`: `git checkout -b feature/your-feature`
2. Follow the service pattern in `/backend/services/`
3. Add unit tests for any new service
4. Open a PR against `develop` with a description of changes
5. Tag `@ai-ml-team` for review on RAG/agent changes

---

## 📄 Documentation

| Document | Location |
|---|---|
| POC Overview | `docs/POC_DOCUMENT.md` |
| RAG Deep-Dive | `docs/RAG_FLOW.md` |
| API Reference | `docs/API_SPEC.md` |
| Developer Setup | `docs/ENV_SETUP.md` |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js + Express |
| LLM | Anthropic Claude Sonnet 4 |
| Embeddings | OpenAI text-embedding-3-small |
| Vector Store | Pinecone |
| Session Store | Redis |
| RAG Orchestration | LangChain.js |
| Observability | LangSmith |
| Deployment | Vercel / AWS Lambda |

