# Jashwanth Badugu

## Software and AI engineer building practical, testable workflow systems

I build local-AI tools, full-stack platforms, automation workflows, and applied data products with explicit security and integration boundaries. My strongest work combines Python or TypeScript services with usable interfaces, meaningful tests, architecture documentation, and honest demonstrations.

**Start here:** [NIRA](https://github.com/badugujashwanth-create/NIRA) · [NiyamGuard](https://github.com/badugujashwanth-create/NiyamGuard) · [Zettalogix Migration Suite](https://github.com/badugujashwanth-create/zettalogix-migration-suite)

**Portfolio:** [Systems in Motion — live site](https://jashwanth-portfolio-ten.vercel.app) · [Source and verification](https://github.com/badugujashwanth-create/jashwanth-portfolio)

**Contact:** [GitHub profile](https://github.com/badugujashwanth-create)

## Current technical focus

- Explainable AI-assisted workflows with auditable decision boundaries
- Local-first assistants and permissioned automation
- Full-stack operational tools with reproducible setup and CI
- Security-conscious demos using synthetic data instead of unsafe external actions

## Featured projects

### 1. NiyamGuard

**Problem:** Policy changes can leave citizen portals, forms, and guidance out of sync.

**Solution:** A synthetic government-service sandbox that extracts policy changes, requires review, checks connected systems for drift, and explains verified rules to citizens.

**Stack:** React, FastAPI, SQLAlchemy, Python, scikit-learn

**Status:** v1.1.0 released synthetic pilot prototype

**Strongest evidence:** 243 backend tests and 60 frontend tests, a verified full-stack build, and an accepted 5:37 walkthrough with explicit sandbox boundaries.

[Repository](https://github.com/badugujashwanth-create/NiyamGuard) · [v1.1.0 release](https://github.com/badugujashwanth-create/NiyamGuard/releases/tag/v1.1.0) · [Demo video](https://github.com/badugujashwanth-create/NiyamGuard/blob/main/docs/demo/demo.webm) · [Architecture](https://github.com/badugujashwanth-create/NiyamGuard/blob/main/docs/architecture.md) · [Case study](https://github.com/badugujashwanth-create/NiyamGuard/blob/main/docs/CASE_STUDY.md)

### 2. NIRA Local AI Assistant

**Problem:** General assistants often hide tool permissions and depend on remote services.

**Solution:** A local-first Python runtime with planning, specialist agents, explicit permission checks, memory, and optional llama.cpp inference.

**Stack:** Python, pytest, local LLM tooling, llama.cpp integration

**Status:** v0.5.0 released local-first prototype

**Strongest evidence:** 51 passing tests, clean dependency and complete-history secret scans, isolated package installation, and an accepted 5:40 permission-boundary walkthrough.

[Repository](https://github.com/badugujashwanth-create/NIRA) · [v0.5.0 release](https://github.com/badugujashwanth-create/NIRA/releases/tag/v0.5.0) · [Demo video](https://github.com/badugujashwanth-create/NIRA/blob/main/docs/demo/demo.webm) · [Architecture](https://github.com/badugujashwanth-create/NIRA/blob/main/docs/ARCHITECTURE.md) · [Case study](https://github.com/badugujashwanth-create/NIRA/blob/main/docs/CASE_STUDY.md)

### 3. Social Media Control Center

**Problem:** Social publishing workflows fragment content, schedules, provider connections, and analytics across tools.

**Solution:** A full-stack control center for composing, scheduling, and reviewing content through a deterministic simulated-provider workflow with explicit connector boundaries.

**Stack:** Next.js, FastAPI, PostgreSQL, Redis/RQ, TypeScript, Python

**Status:** v1.0.0 released local simulated-provider prototype

**Strongest evidence:** 19 API tests, a clean Next.js lint and production export, dependency audits, and an accepted 4:05 end-to-end walkthrough.

[Repository](https://github.com/badugujashwanth-create/social-media-control-center) · [v1.0.0 release](https://github.com/badugujashwanth-create/social-media-control-center/releases/tag/v1.0.0) · [Demo video](https://github.com/badugujashwanth-create/social-media-control-center/blob/main/docs/demo/demo.webm) · [Architecture](https://github.com/badugujashwanth-create/social-media-control-center/blob/main/docs/ARCHITECTURE.md) · [Case study](https://github.com/badugujashwanth-create/social-media-control-center/blob/main/docs/CASE_STUDY.md)

### 4. Cricket Intelligence System

**Problem:** Generative cricket assistants can produce plausible but unsupported statistics.

**Solution:** A web client and Express API that classify questions, normalize cricket entities, compute dataset-grounded responses, and fail honestly when optional retrieval data is unavailable.

**Stack:** React, Express, Node.js, local datasets, optional Chroma retrieval

**Status:** API v1.0.1 released; web client remains an unreleased development build

**Strongest evidence:** 19 deterministic routing cases plus 5 HTTP integration tests covering startup, archive isolation, typed degradation, provider failure, CORS, headers, and request-size protection.

[API repository](https://github.com/badugujashwanth-create/cricket-chatbot-api) · [v1.0.1 API release](https://github.com/badugujashwanth-create/cricket-chatbot-api/releases/tag/v1.0.1) · [Web repository](https://github.com/badugujashwanth-create/cricket-chatbot-web) · [API demo video](https://github.com/badugujashwanth-create/cricket-chatbot-api/blob/main/docs/demo/demo.webm) · [Web demo video](https://github.com/badugujashwanth-create/cricket-chatbot-web/blob/main/docs/demo/demo.webm)

### 5. Heart Analysis

**Problem:** Health-risk models can produce opaque results that are easy to overstate.

**Solution:** An educational Flutter and Flask application that presents an uncalibrated heuristic score, explanations, opt-in local history, and what-if exploration using a deterministic synthetic profile.

**Stack:** Flutter, Dart, Flask, SQLAlchemy, Python

**Status:** v1.0.0 released educational prototype

**Strongest evidence:** 19 backend tests, 2 Flutter widget tests, 2 Chromium workflows, a verified production web build, and an accepted 4:17 walkthrough.

[Repository](https://github.com/badugujashwanth-create/heart-analysis) · [v1.0.0 release](https://github.com/badugujashwanth-create/heart-analysis/releases/tag/v1.0.0) · [Demo video](https://github.com/badugujashwanth-create/heart-analysis/blob/main/docs/demo/demo.webm) · [Architecture](https://github.com/badugujashwanth-create/heart-analysis/blob/main/docs/ARCHITECTURE.md)

### 6. Zettalogix Migration Suite

**Problem:** Migration operators need a clear interface for configuring and monitoring content-migration jobs.

**Solution:** React and Electron clients with a recruiter-safe synthetic mode that exercises connections, job creation, start/pause state, history, settings, and CSV reporting without external services.

**Stack:** React, TypeScript, Vite, Electron, Supabase client

**Status:** v0.3.0 released frontend prototype; backend and workers are external

**Strongest evidence:** 7 web tests and 2 desktop boundary tests prove the synthetic path makes no live network calls; the production builds, live frontend, and accepted 5:40 walkthrough are verified.

[Repository](https://github.com/badugujashwanth-create/zettalogix-migration-suite) · [v0.3.0 release](https://github.com/badugujashwanth-create/zettalogix-migration-suite/releases/tag/v0.3.0) · [Live frontend](https://sharepoint-one.vercel.app/login?demo=1) · [Demo video](https://github.com/badugujashwanth-create/zettalogix-migration-suite/blob/main/docs/demo/demo.webm) · [Architecture](https://github.com/badugujashwanth-create/zettalogix-migration-suite/blob/main/docs/ARCHITECTURE.md)

## Technical strengths

- **Languages:** Python, TypeScript, JavaScript, Dart, SQL
- **Frontend:** React, Next.js, Vite, Flutter, Tailwind CSS
- **Backend:** FastAPI, Flask, Express, REST APIs, Socket.IO
- **Data and services:** PostgreSQL, MongoDB, SQLite, SQLAlchemy, Redis, Supabase, Firebase
- **AI and automation:** local LLM integration, retrieval workflows, agent orchestration, policy evaluation, synthetic datasets
- **Engineering practice:** pytest, Node test runner, Vitest, Flutter tests, ESLint, Ruff, type checking, CI, architecture and security documentation

## Engineering practices visible here

- Reproducible setup and environment examples without committed secrets
- Automated tests and CI focused on business logic, state transitions, and security boundaries
- Explicit status, known limitations, ownership, and external dependencies
- Real application or terminal videos with captions
- Architecture and troubleshooting material for technical review

## Complete public project portfolio

- **AI and automation:** [NiyamGuard](https://github.com/badugujashwanth-create/NiyamGuard), [NIRA](https://github.com/badugujashwanth-create/NIRA), [Neutro](https://github.com/badugujashwanth-create/Neutro)
- **Full-stack products:** [Social Media Control Center](https://github.com/badugujashwanth-create/social-media-control-center), [WorkHub OS](https://github.com/badugujashwanth-create/workhub-os), [Zettalogix Migration Suite](https://github.com/badugujashwanth-create/zettalogix-migration-suite)
- **Applied data and mobile:** [Heart Analysis](https://github.com/badugujashwanth-create/heart-analysis), [ParkAlert India](https://github.com/badugujashwanth-create/parkalert-india)
- **Conversational and consumer web:** [Cricket Chatbot Web](https://github.com/badugujashwanth-create/cricket-chatbot-web), [Cricket Intelligence API](https://github.com/badugujashwanth-create/cricket-chatbot-api), [HYD VNTG Storefront](https://github.com/badugujashwanth-create/hyd-vntg-storefront)
- **Collaborative / experimental:** [ShadowOps fork](https://github.com/badugujashwanth-create/shadowops-hackathon) — retained with explicit upstream and contribution attribution; not selected as a flagship pin.

ParkAlert remains on a Firebase security-verification hold. Project statuses describe checked repository evidence and do not imply production support commitments.
