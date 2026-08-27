# Arsène Manzi

**Software / AI Engineer**

📞 929-473-1844 · ✉️ arsenemanzi@pm.me · 🌐 [lacebx.github.io](https://lacebx.github.io) · 💻 [github.com/lacebx](https://github.com/lacebx) · 🐦 [@0xC_137](https://twitter.com/0xC_137)

<!-- TODO: add LinkedIn URL, location, portfolio links before sending -->

---

## Summary

Full-stack and AI engineer with 5+ years of hands-on experience spanning Python/FastAPI backend systems, TypeScript/React applications, machine learning (RAG pipelines, LLM fine-tuning), and blockchain development. Track record of shipping production-grade systems end-to-end — including a portable AI identity platform with automated benchmarking, a Stripe-integrated interview platform maintained across 18 months of versioned releases, and an immutable web archive with full test coverage. MS in Artificial Intelligence; strong cybersecurity foundation.

---

## Technical Skills

- **Languages:** Python, TypeScript, JavaScript, Rust, SQL, Solidity
- **Backend:** FastAPI, Flask, Node.js, Express, REST APIs, Pydantic
- **Frontend:** React 19, TanStack Start/Query, Vue 3, Vite, Tailwind CSS, Radix/shadcn
- **AI/ML:** RAG pipelines, FAISS vector search, sentence-transformers, LLM fine-tuning (Phi-2/GGUF, llama.cpp), OpenAI/Groq/Anthropic/Ollama APIs, TensorFlow
- **Data & Infra:** Supabase (Postgres/RLS), MySQL, Sequelize ORM, AWS S3, Docker, GitHub Actions CI/CD, Meilisearch
- **Practices:** Test-driven development (pytest, Vitest, Playwright), conventional commits, PR-based workflows, benchmark ratcheting

---

## Experience

### RadicalX — Team Lead / AI Engineer
*Dec 2023 – Mar 2024*

- Led a development team, owning project execution and delivery as Team Lead.
- Built "ReX," an AI career-coaching product leveraging OpenAI, Vertex AI, and TensorFlow for personalized mentorship.

### Greenbrier (a TMG Company) — Web3 Analyst
*Mar 2023 – Jul 2023*

- Analyzed and implemented Web3 technologies, applying blockchain and decentralized-systems expertise to business use cases.

### Oklahoma Christian University — IT Support Technician
*Jan 2022 – Apr 2023*

- Provided technical support to faculty, staff, and students; resolved hardware/software issues and optimized IT systems.

### Culligan International — IT Intern
*Oct 2019 – Jan 2020*

- Supported installation, configuration, and maintenance of hardware/software; contributed to network infrastructure and IT documentation.

---

## Selected Projects

### [IdentityOS](https://github.com/lacebx/IdentityOS) — Portable AI Identity Layer *(Python, FastAPI)*
Open-source platform giving AI agents persistent, portable identities (persona, memory, goals, relationships) exportable as JSON and servable across LLM providers.
- Architected multi-provider adapter system (OpenAI, Anthropic, Groq, OpenRouter, Ollama) with automatic key rotation (~46K LOC).
- Built an automated benchmarking harness with regression ratchets (0% → 77% task success), running overnight improvement loops via GitHub Actions with human-gated merges.
- Shipped SDK + CLI packages, 30+ test suites (unit/e2e/persistence), CI, and full documentation under Apache-2.0.

### [Candidate's Choice / "Unfortunately."](https://github.com/lacebx/candidate-s-choice) — Reverse Job Interview Platform *(TypeScript, React 19, Supabase)*
Satirical platform where users interview, score, and reject AI company representatives; Stripe-gated membership.
- Maintained actively for 18 months across 22 merged PRs and 6 versioned releases (v0.1 → v0.6).
- Implemented server-owned credit/session lifecycle preventing double-spend and stale-session exploits; 12 SQL migrations with row-level security.
- Covered by 29 Vitest suites with CI; integrated Groq-powered AI judgment engine.

### [The Public Record Archive](https://github.com/lacebx/the-public-record-archive) — Immutable Web Archive *(TypeScript, TanStack Start, AWS S3)*
Evidence-grade archiving infrastructure: scheduled RSS ingestion → snapshot storage with integrity hashes → searchable UI with diff/verification API.
- Delivered 20 routes, Playwright e2e + unit tests, Vercel deployment, and cron-based snapshot workflows in a focused one-week build.

### me0-mini MVP — Personal AI Assistant *(Python, Flask, llama.cpp)*
Conversational "digital twin" answering questions about its owner via retrieval-augmented generation.
- Fine-tuned Phi-2 (quantized GGUF) and combined it with FAISS vector search over curated personal data; containerized with Docker and deployed via CI.

### [bpe-tokenizer-rust](https://github.com/lacebx/bpe-tokenizer-rust) — BPE Tokenizer in Rust
From-scratch Rust port of Karpathy's minbpe (Basic + GPT-4-style Regex tokenizers) with byte-exact parity validation against reference outputs, CLI, embedded tests, Docker image, and CI.

### CBDC Wallet & Platform — Full Stack Developer *(React, Node.js, Express, MySQL, ethers.js)*
Proof-of-concept Central Bank Digital Currency wallet and management platform for the Rwandan market.
- Delivered secure account creation, programmable transaction rules, and real-time on-chain transparency via the Etherscan API, with separate user and admin dashboards.

### Student Engagement App
Application helping universities monitor student career readiness: students earn points completing assigned tasks, with progress shared to employers for candidate matching.

---

## Education

**Oklahoma Christian University**
- M.S., Artificial Intelligence
- B.S., Computer Science — Cybersecurity focus
