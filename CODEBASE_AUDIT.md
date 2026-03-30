# WhatsApp AI Bots SaaS — Codebase Audit

**Date:** March 30, 2026
**Org:** WhatsappAIBots (GitHub Enterprise → Generovo)
**ClickUp List:** WhatsappAI (id: 901216076853)
**Audited by:** Claude Code (project-bootstrap pipeline)

---

## Executive Summary

| Dimension | Score | Notes |
|-----------|-------|-------|
| **Core Bot Engine** | 70% | `whatsappOpenai`: FastAPI + Azure OpenAI + Gemini, deployed on Railway |
| **SaaS Platform** | 5% | `whatsapp-saas-platform`: marketing landing page only, no backend |
| **Multi-Tenancy** | 0% | No tenant isolation, no per-customer bot management |
| **Frontend/Dashboard** | 5% | Static HTML mockup, no real UI for bot creation |
| **Data/RAG Layer** | 0% | No knowledge base upload, no document chunking |
| **Intent Routing** | 15% | Manual keyword matching only, no LLM-based routing |
| **Testing** | 0% | Zero tests across both repos |
| **CI/CD** | 30% | Railway auto-deploy configured, no GitHub Actions |
| **Documentation** | 80% | Excellent READMEs and setup guides |

**Overall Readiness:** ~25% toward the product vision (sketch)

---

## Product Vision (from Architecture Sketch)

The sketch defines a **multi-tenant WhatsApp Bot SaaS** where businesses can:

```
Domain + WS Number → [Dashboard UI]
                          |
                     "Begin Bot"
                          |
              ┌───────────┴───────────┐
           Bot Config              Data/Files
        BN + MA + SW               (RAG/KB)
              |
         Intent Router
              ↓
    ┌─────────┼──────────┐
   LLM-1    LLM-2     LLM-3
    (OpenAI) (Gemini)  (Custom)
              |
         Dev → Live
              |
     Privacy Policy link (Meta requirement)
```

**Bot Templates ("toy crews"):**
- Support Bot (customer service)
- Mentor Bot (coaching/guidance)
- CV/Career Bot (already built)

**Phone registration:** +212 (Morocco), +33 (France), etc. format

---

## Repository Inventory

| Repo | Language | Size | Status | Purpose |
|------|----------|------|--------|---------|
| `whatsappOpenai` | Python 3.12 | ~2,500 lines | ✅ Production-ish | Core WhatsApp bot engine |
| `whatsapp-saas-platform` | Python/HTML | ~1,900 lines | 🔴 Landing page only | Marketing site + future SaaS shell |

---

## Repo 1: whatsappOpenai (Core Bot Engine)

### Architecture

```
src/
├── core/        Flask/FastAPI handlers (webhooks)
├── services/    Business logic (CV assistant, PDF gen, audio transcription)
├── utils/       Helpers (WhatsApp API calls, DB, security, HMAC)
└── config/      Settings, env management
```

**Tech Stack:**
- FastAPI 0.115.6 (prod) / Flask 3.1.0 (dev)
- Azure OpenAI gpt-4o-mini (conversation)
- Google Gemini 2.5-flash (audio STT)
- SQLAlchemy 2.0 + PostgreSQL (Railway) / SQLite (local)
- ReportLab 4.0.7 (PDF CV generation)
- WhatsApp Cloud API (Meta Graph API v18-v25)

**What's Built:**
- ✅ WhatsApp Cloud API webhook (receive + send messages)
- ✅ HMAC-SHA256 signature validation
- ✅ Conversation history in PostgreSQL
- ✅ CV-building bot (collects 9 data points, generates PDF)
- ✅ Audio message support (Gemini STT → text → GPT)
- ✅ Railway deployment (NIXPACKS, health checks, auto-restart)
- ✅ Dual Flask/FastAPI mode

**What's Missing:**
- ❌ Multi-tenancy (single hard-coded bot)
- ❌ Intent routing (keyword matching only)
- ❌ Knowledge base / RAG
- ❌ Bot configuration via dashboard
- ❌ Multiple bot templates
- ❌ Tests (0% coverage)
- ❌ Rate limiting
- ❌ In-memory state persisted to DB (CV flow state lost on restart)

### Critical Code Issues

| Issue | File | Impact |
|-------|------|--------|
| God file (500+ lines, too many responsibilities) | `src/utils/whatsapp_utils.py` | High — hard to extend |
| In-memory CV state lost on restart | `whatsapp_utils.py` (PROCESSED_MESSAGES, CV_SUMMARY_SHOWN) | High — duplicate messages |
| File-based error tracking | `conversations/{wa_id}_error_sent.txt` | Medium — not scalable |
| Fragile keyword matching | `cv_assistant.py` (confirmation/rejection keywords) | Medium — breaks with typos |
| Hardcoded `cvs/` and `conversations/` paths | `whatsapp_utils.py` | Low |
| No rate limiting | All routes | High — spam vulnerability |
| Zero tests | Entire codebase | Critical |

---

## Repo 2: whatsapp-saas-platform (SaaS Shell)

### Architecture

```
server.py       Flask app, 7 routes, serves static files
static/
├── index.html  Landing page (phone mockup, glassmorphism UI)
├── login.html  Login form (UI only — /api/login NOT implemented)
├── signup.html Signup form (UI only — /api/signup NOT implemented)
├── privacy.html GDPR privacy policy ✅
└── terms.html  Terms of service ✅
```

**What's Built:**
- ✅ Landing page (WhatsApp mockup, glassmorphism, responsive)
- ✅ Login/Signup UI (forms render but are non-functional)
- ✅ Privacy Policy + Terms (required by Meta → `done` in ClickUp)
- ✅ Railway deployment configured

**What's Missing:**
- ❌ `/api/login`, `/api/signup` endpoints (not implemented)
- ❌ Database (no users table)
- ❌ Authentication (no JWT, no sessions)
- ❌ Bot dashboard (entire "Begin Bot" flow from sketch)
- ❌ Everything in the product vision sketch

---

## Missing Fundamentals (Cross-Repo)

| Gap | Repos Affected | Priority |
|----|----------------|----------|
| No tests | Both | P0 |
| No CI/CD pipeline (GitHub Actions) | Both | P0 |
| No multi-tenant architecture | Both | P0 |
| No authentication backend | whatsapp-saas-platform | P0 |
| No intent routing (LLM-based) | whatsappOpenai | P1 |
| No knowledge base / RAG | whatsappOpenai | P1 |
| No bot configuration dashboard | whatsapp-saas-platform | P1 |
| In-memory state persisted | whatsappOpenai | P1 |
| No rate limiting | whatsappOpenai | P1 |
| No error monitoring (Sentry) | Both | P2 |
| No bot templates ("toy crews") | Both | P2 |
| No analytics/reporting | Both | P2 |

---

## Architecture Anti-Patterns

| Pattern | Location | Fix |
|---------|----------|-----|
| God file | `whatsapp_utils.py` | Split into `whatsapp_service.py`, `cv_flow.py`, `audio_handler.py` |
| Keyword matching for intent | `cv_assistant.py` | LLM-based intent classifier |
| No repository pattern | `database.py` | Add `ConversationRepository` abstraction |
| File system for state | `conversations/*.txt` | Move to DB column |
| Single hard-coded bot | All routes | Multi-tenant bot registry |

---

## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Server restart wipes CV state | High (restart anytime) | High (duplicate messages) | Persist to DB |
| Spam/abuse (no rate limits) | Medium | High (OpenAI costs) | Add rate limiting middleware |
| Meta rejects app (no privacy policy for real domain) | Low (already done for test) | High (bot killed) | Add privacy policy to actual domain |
| Zero test coverage causes regression | High | Medium | Add tests before any refactor |
| Single-tenant limits growth | Certain | High | Plan multi-tenant architecture early |

---

## Quick Wins (< 1 hour each)

1. **Persist PROCESSED_MESSAGES to DB** — prevent duplicate messages on restart
2. **Add `/api/login` stub** — returns 501 with "coming soon" (unbreaks form)
3. **Add pytest + one smoke test** — establishes testing pattern
4. **Add `requirements.txt` to `whatsapp-saas-platform`** — currently 2 deps, undocumented
5. **Set up GitHub Actions** — trigger deploy on push to main

---

## Sprint Recommendations

### Phase 0 — Foundation (Mar 30 – Apr 3, ~18h)
Stabilize existing code before building new features:
- Fix in-memory state persistence
- Refactor god file into services
- Add basic tests (webhook handler, DB operations)
- CI/CD with GitHub Actions

### Phase A — Auth + Bot Shell (Apr 4 – Apr 10, ~28h)
Build the SaaS backbone:
- Auth backend (JWT, bcrypt, users table)
- Bot model (name, Meta credentials, webhook token)
- "Begin Bot" dashboard UI

### Phase B — Intent Routing + LLMs (Apr 11 – Apr 17, ~24h)
Core intelligence layer (sketch: "Intents → LLMs"):
- LLM-based intent classifier
- Multi-LLM routing (OpenAI, Gemini, custom)
- Data/Files upload + RAG pipeline (chunking API integration)

### Phase C — Multi-Tenant + Templates (Apr 18 – Apr 24, ~20h)
Platform layer:
- Tenant isolation (per-business bot isolation)
- Bot templates: Support Bot, Mentor Bot, CV Bot
- Domain + phone number management

### Phase D — Live + Analytics (Apr 25 – Apr 30, ~16h)
Production readiness:
- Dev → Live deployment flow
- Analytics dashboard
- Rate limiting, monitoring (Sentry)
- Onboarding flow (Privacy Policy link → Meta submission)

**Total AI-assisted estimate:** ~106h → ~18 working days → deadline: ~Apr 30

---

## Codebase vs Existing ClickUp Tasks

| ClickUp Task | Status in Codebase | Action |
|---|---|---|
| link the chunking API to the app | TODO — no chunking/RAG exists | Keep, Phase B |
| Create a ui that collects Business data | TODO — UI is static mockup | Keep, Phase A |
| make the application live (Privacy Policy) | DONE — privacy.html exists | Mark done ✅ |
| fix the Repetitive msgs | PARTIAL — deduplication in memory | Update: needs DB persistence |
| Allow Audio Messages from user | DONE — Gemini STT implemented | Mark done ✅ |
| Add typing Effect | TODO — no typing indicator | Phase D (low priority) |
| research alternative non-automated features | PARTIAL — notes exist | Collapse to done |
| find automatable features with Graph API | PARTIAL — research done | Collapse to done |
| Deploy on railway | DONE — railway.json configured | Mark done ✅ |
| Replace Gemini with OpenAI | TODO — Gemini still used for STT | Phase B (configure LLM routing) |
| API documentation | PARTIAL — FastAPI /docs exists | Update: needs multi-tenant docs |
| Analyze integration of AI models with Meta | DONE | Already marked done ✅ |
| Implement chatbot that collects user info | DONE — CV assistant complete | Mark done ✅ |
