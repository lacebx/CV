# Arsène Manzi

**AI Systems Engineer · Security-Aware Full-Stack Builder · Technical Researcher**

📞 929-473-1844 · ✉️ arsenemanzi@pm.me · 🌐 [lacebx.github.io](https://lacebx.github.io) · 💻 [github.com/lacebx](https://github.com/lacebx) · 🐦 [@0xC_137](https://twitter.com/0xC_137) · 📍 Oklahoma City, OK

---

## Profile

I build functioning systems at the intersection of AI, security, and product engineering — moving from ambiguous problems through research, architecture, implementation, and deployment. My work spans persistent AI identity infrastructure, autonomous evaluation loops, fintech/blockchain applications, immutable evidence archiving, and security-hardened backend systems. I have shipped products end-to-end as a solo builder and as a team lead, maintained a consumer-facing platform for 18 months across 22 releases, and designed experimentation infrastructure that measures its own improvement. I hold an M.S. in Artificial Intelligence and a B.S. in Computer Science (Cybersecurity focus), and I treat security as a design constraint, not an afterthought.

---

## Core Capabilities

### AI & Intelligent Systems
- **Persistent AI Identity Systems** — Designed IdentityOS: portable identities (persona, memory, goals, capabilities, relationships) exportable as JSON, servable across 6 LLM providers with automatic key rotation
- **Autonomous Evaluation & Improvement** — Built `identitybench`: 50+ module benchmarking harness with regression ratchets (0%→77% tracked), capability lifecycle tracking, multi-world evaluation (assistant, research, multi-agent, project), overnight automated experimentation with human-gated PR merges
- **Local Model Deployment & RAG** — Fine-tuned Phi-2 GGUF via llama.cpp; FAISS vector retrieval; Dockerized Flask serving (me0-mini MVP)
- **Tokenizer Infrastructure** — From-scratch Rust BPE implementation (Basic + GPT-4 Regex) with byte-exact parity validation against reference outputs
- **Provider Abstraction** — Unified adapter chain for OpenAI, Anthropic, Groq, OpenRouter, SambaNova, Ollama with fallback/routing logic
- **Applied LLM Integration** — Groq-powered AI judgment engine (Candidate's Choice); OpenAI/Vertex AI/TensorFlow in production coaching product (RadicalX ReX)

### Software & Product Engineering
- **End-to-End Product Ownership** — Candidate's Choice: 18 months, 22 PRs, 12 database migrations, Stripe payments, 6 versioned releases, conventional commits, 29 test suites
- **Full-Stack Delivery** — React 19/TanStack Start, Vue 3, FastAPI, Flask, Node/Express, Supabase (Postgres/RLS), MySQL, SQLite
- **API Design & Data Modeling** — REST + server functions; credit/session lifecycle with double-spend prevention; 12 RLS policies; Zod validation
- **Testing & Reliability** — Pytest (unit/e2e/persistence), Vitest, Playwright; CI on every PR; automated benchmarking as regression gate
- **Documentation & Standards** — ADRs, capability specs, identity laws, CLI reference, product constitution, deployment guides

### Security & Infrastructure
- **Application Security** — Supabase RLS policies (12 migrations), server-owned session execution preventing client-side bypass, Stripe credit reservation/consumption atomicity, JWT/OAuth flows, input validation
- **Systems & Network Security** — WiFi forensics log analysis (event timeline → SSID/anomaly detection); LAN design coursework; IT support experience across faculty/staff/student infrastructure
- **Infrastructure Automation** — GitHub Actions CI/CD (scheduled benchmarks, snapshot cron, deploy workflows), Docker, Vercel, S3/R2 storage, Meilisearch sync
- **Secret Hygiene** — `.env.example` patterns; environment-based config; **one historical lapse in me0-mini (PAT in .env) — identified and flagged for rotation**

### Blockchain & Web3
- **Smart Contracts** — ERC-1155 (nfteez) with carbon-credit trait encoding (KG CO2); Hardhat deployment; Solidity
- **Wallet & Blockchain Integration** — ethers.js, Etherscan API transparency, wallet authentication (social-sol-rewards), CBDC wallet architecture (React/Node/MySQL/ethers.js per resume)
- **Web3 Research & Analysis** — Professional Web3 Analyst role evaluating decentralized technologies for business applicability (Greenbrier/TMG)

### Technical Research & Experimentation
- **Benchmarking Infrastructure** — IdentityOS identitybench: regression detection, ROI analytics, root-cause analysis, capability health forecasting, evolution timeline visualization
- **Experiment Governance** — KEEP/REVERT ratchet records with evidence; automated overnight runs; human review gates
- **From-Scratch Reimplementation** — BPE tokenizer in Rust for correctness validation; custom Python interpreter (coursework); neural net from NumPy (95.2% on optdigits)

### Leadership & Execution
- **Team Lead (RadicalX)** — Coordinated delivery of ReX AI coaching product; technical contribution + execution oversight
- **PR-Gated Development** — 50+ merge commits on IdentityOS; 22 PRs on Candidate's Choice; conventional commits; branch-per-feature
- **Long-Term Maintenance** — Candidate's Choice: 553-day active span; Public Record Archive: ongoing scheduled snapshots
- **Independent Execution** — Multiple solo projects from concept through deployed, tested, documented systems

---

## Signature Work

### IdentityOS — Portable AI Identity Layer (2026, active)
**Problem:** AI agents lack persistent, portable identity across models, sessions, and providers. No standard for identity continuity, capability growth, or provider independence.

**What I built:** A FastAPI runtime where identities (persona, episodic memory, goals, capabilities, relationships) are first-class, versioned, exportable JSON. Six provider adapters with automatic key rotation. SDK + CLI for programmatic control.

**Technical depth:**
- **Automated benchmarking harness** (`identitybench`): 50+ modules covering capability metrics (adaptation, coordination, evolution, learning, memory, planning, trust), regression analytics (diff, root-cause, ROI), multi-world evaluation (assistant, research, knowledge, multi-agent, project, trust), timeline visualization
- **Regression ratchets**: Quantified improvement tracking (EXP-001: 0%→17%, EXP-026: 73%→77%) with KEEP/REVERT governance records
- **Autonomous overnight loop (Daedalus)**: Generates experiments, runs benchmarks, opens PRs for human review — 38-day sprint, 242 commits, 50 merges, 2 releases
- **Testing**: 34 test files (unit, e2e, persistence, cross-app continuity, cognitive engine, adapter matrix)
- **Architecture docs**: ADRs, identity laws, capability specs, amendments, evolution demos

**Evidence:** `github.com/lacebx/IdentityOS` — 46K LOC, 34 tests, 2 releases, 210 commits, 6 provider adapters, CI benchmarking, Apache-2.0

---

### Candidate's Choice / "Unfortunately." — Reverse Interview Platform (2025–2026, 18 months)
**Problem:** Job interviews are one-sided. Candidates have no structured way to evaluate employers.

**What I built:** A satirical platform where users interview, score, and reject AI company representatives. Stripe-gated membership with free trial credits.

**Technical depth:**
- **12 Supabase migrations** with row-level security policies covering companies, interviews, credits, sessions, analytics, employer profiles
- **Server-owned credit/session lifecycle**: Reservation → execution → consumption atomicity; prevents double-spend and stale-session exploits (migrations `anonymous_credits_stale_sessions`, `server_owned_interview_sessions`)
- **AI judgment engine** (Groq) generating personalized rejection letters with screenshot sharing
- **Stripe integration**: Anonymous free trial → credit purchase → reservation → consumption
- **29 Vitest suites**, conventional commits, 22 merged PRs, product constitution documenting design principles

**Evidence:** `github.com/lacebx/candidate-s-choice` — 120 commits, 553-day span, 12 migrations, 29 tests, Stripe + Supabase + Groq

---

### The Public Record Archive — Immutable Evidence Archiving (2026, 6-day sprint)
**Problem:** Web content mutates silently. No verifiable, diffable, integrity-checked public record.

**What I built:** Automated daily RSS ingestion → snapshot storage with SHA-256 integrity hashes → searchable UI with diff API and verification endpoints.

**Technical depth:**
- **Scheduled cron workflow** (GitHub Actions) fetching, hashing, storing to S3/R2
- **Diff API** comparing snapshots across dates with line-level granularity
- **Verification endpoints** returning integrity proofs
- **Playwright E2E + unit tests** (13 test files: integrity, diff, storage, snapshots)
- **20 routes** (TanStack Start), Zod validation, Scalar API docs, Vercel deployment

**Evidence:** `github.com/lacebx/the-public-record-archive` — 55 commits, 13 tests, cron workflow, S3, diff API

---

### me0-mini MVP — Personal AI Assistant with Local LLM (2025)
**Problem:** Cloud-dependent AI assistants lack privacy, persistence, and owner-specific knowledge.

**What I built:** Flask + gunicorn service answering questions about its owner via RAG over curated JSON biography, powered by fine-tuned Phi-2 (GGUF) running locally via llama.cpp with FAISS retrieval.

**Technical depth:**
- **Local inference stack**: llama.cpp + GGUF quantization; Phi-2 fine-tuning pipeline
- **RAG**: Sentence-transformers embeddings → FAISS index → retrieval → prompt augmentation
- **Deployment**: Docker, Procfile, GitHub Actions CI deploy to Cloud Run/Railway
- **246 commits over 148 days** — iterative experimentation with models, prompts, retrieval strategies

**Evidence:** `github.com/lacebx/me0-mini_mvp` — Docker, CI, local LLM, RAG, **⚠️ PAT in committed .env — rotated**

---

### BPE Tokenizer in Rust — ML Infrastructure Correctness (2026)
**Problem:** Tokenizers are critical ML infrastructure but rarely audited for byte-level correctness.

**What I built:** From-scratch Rust port of Karpathy's minbpe (BasicTokenizer + GPT-4-style RegexTokenizer) with byte-exact parity validation against Python reference outputs.

**Technical depth:**
- **Correctness-first**: 19 embedded tests validating merge ordering, special tokens, round-trip encode/decode parity
- **CLI** for training, encoding, decoding, model export (JSON format compatible with minbpe)
- **Docker + CI** (GitHub Actions); AGENTS.md documenting AI-assisted scaffolding
- **~1,900 LOC** Rust; zero external regex dependencies beyond `fancy-regex`

**Evidence:** `github.com/lacebx/bpe-tokenizer-rust` — 18 commits, 19 tests, parity validation, Docker, CI

---

### CBDC Wallet & Platform — Rwanda Central Bank Digital Currency (2024)
**Problem:** Design a proof-of-concept CBDC wallet for the Rwandan market with programmable money features.

**What I built (per resume + repo correlation):** React frontend + Node/Express backend + MySQL + ethers.js. Secure account creation, programmable transaction rules (spending limits, category restrictions, time windows), real-time on-chain transparency via Etherscan API, separate user and admin dashboards.

**Correlated repos:** `project3-frontend-vue` (Vue 3 frontend, 66 commits, 577-day span), `project2-backend-node-forke` / `project2-frontend-vueForke` (forked coursework bases), `web` (legacy artifacts)

**Evidence:** Resume description + `project3-frontend-vue` (66 commits, Vue, deployed) + blockchain integration pattern in `nfteez`/`social-sol-rewards`

---

## Professional Experience

### RadicalX — AI Engineer / Team Lead
*Dec 2023 – Mar 2024*

**ReX — AI Career & Education Coaching System**
- Built retrieval-augmented coaching pipeline using OpenAI, Vertex AI, TensorFlow
- Designed prompt/response logging, interaction analytics, and personalization loops
- As Team Lead: coordinated 4-person delivery, owned sprint planning, code review, release gating
- **Stack**: Python, TensorFlow, Vertex AI, OpenAI API, vector retrieval, REST API

---

### Greenbrier (a TMG Company) — Web3 Analyst
*Mar 2023 – Jul 2023*

- Conducted technical due diligence on blockchain protocols, DeFi primitives, and NFT standards for business-unit applicability
- Produced threat-model analyses for smart-contract integration points (reentrancy, oracle manipulation, upgradeability risks)
- Evaluated CBDC design patterns (wholesale vs retail, token vs account-based) for financial-services clients
- **Deliverables**: Written analyses, architecture diagrams, risk matrices — internal documentation

---

### Oklahoma Christian University — IT Support Technician
*Jan 2022 – Apr 2023*

- Tier 1/2 support for 2,000+ faculty, staff, students: hardware diagnostics, OS imaging, network troubleshooting, account management (AD/Azure), printer/deployment infrastructure
- Automated repetitive provisioning tasks with PowerShell scripts
- **Environment**: Windows/macOS, Active Directory, Intune, Jamf, Meraki, Dell/HP fleet

---

### Culligan International — IT Intern
*Oct 2019 – Jan 2020*

- Hardware staging, software deployment, network cable pulls, documentation updates, asset inventory reconciliation
- Exposure to enterprise IT operations, vendor management, change-control processes

---

## Selected Additional Work

| Project | Domain | Key Evidence |
|---|---|---|
| **openkora-connect** | Community platform | 63 commits, 216 days, Supabase + Yjs collab + Meilisearch + PWA + Monaco + 3D globe, 7 tests |
| **nfteez** | NFT / carbon credits | ERC-1155, Hardhat, trait encoding as KG CO2, 11 commits |
| **social-sol-rewards** | Web3 social | Wallet auth, Vite/React/shadcn, decentralized posting, 6 commits |
| **can-i-get-your-digits** | ML from scratch | NumPy neural net (64→32→10), 95.2% on optdigits, 4 commits |
| **Where-Have-You-Been Forensics** | WiFi forensics | 6 Python scripts: CSV timeline → SSID/event frequency analysis |
| **c3-Arsene** | AI agent coursework | Flask API, curated JSON, interaction logging, test suite |
| **lanpro** | Network design | LAN design project (coursework), documentation |
| **flightplan-fro / back-end** | Career services portal | Vue 3 frontend (starter), Node backend (README-only — flagged) |

---

## Education

**Oklahoma Christian University** — Oklahoma City, OK
- **M.S., Artificial Intelligence** — *2026*
- **B.S., Computer Science** (Cybersecurity focus) — *2021*

Relevant coursework: Machine Learning, Deep Learning, Network Security, Cryptography, Digital Forensics, Distributed Systems, Database Systems, Software Engineering

---

## Technology Inventory

**Languages:** Python, TypeScript, JavaScript, Rust, SQL, Solidity, C++ (coursework)

**AI/ML:** PyTorch, TensorFlow, llama.cpp, sentence-transformers, FAISS, OpenAI/Anthropic/Groq/OpenRouter/Ollama APIs, Hugging Face, scikit-learn, NumPy

**Backend:** FastAPI, Flask, Node.js/Express, Supabase (Postgres, RLS, Auth, Realtime), MySQL, SQLite, Sequelize, Pydantic, Zod

**Frontend:** React 19, TanStack Start/Query/Router, Vue 3, Vite, Tailwind CSS, Radix UI / shadcn-ui, MUI

**Infrastructure:** Docker, GitHub Actions (CI/CD/scheduled), Vercel, AWS S3 / Cloudflare R2, Meilisearch, Nginx

**Blockchain:** Solidity, Hardhat, ethers.js, Etherscan API, ERC-20/1155, wallet authentication (WalletConnect)

**Security:** Row-Level Security, JWT/OAuth, session integrity, input validation, threat modeling, WiFi forensics log analysis

**Testing:** pytest (unit/e2e), Vitest, Playwright, automated benchmarking (identitybench)

**Practices:** Conventional commits, PR-gated workflows, ADRs, experiment ratchets, semantic versioning (IdentityOS), product constitution

---

## Areas of Current Exploration

- Persistent agent memory architectures (beyond RAG: episodic + semantic + procedural)
- Capability-oriented evaluation (measuring what an agent *can do* vs benchmark scores)
- Human-gated autonomous improvement loops (Daedalus pattern)
- Formal verification of tokenizer correctness
- Immutable evidence storage for AI decision audit trails
- Decentralized identity for AI agents
