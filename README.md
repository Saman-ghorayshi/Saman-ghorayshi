# Saman Ghorayshi

**Backend, Distributed Systems, Applied AI & Adversarial QA Engineer** · Final-year B.Sc. Computer Science @ IUST (Tehran)

I build failure-tested systems across **Python (FastAPI), Go, C++20, TypeScript, PostgreSQL, Redis, Cloudflare Workers, Android (Kotlin), and ESP32**—backed by automated test matrices, live telemetry, and reproducible verification.

[Portfolio & CVs](https://saman-ghorayshi.github.io) · [Telegram (@uewe5)](https://t.me/uewe5) · [X (@euewe5)](https://x.com/euewe5) · [Email](mailto:saman12382usp@gmail.com)

---

### Production & Research Highlights

- **HR Box (Zitech) — Backend & AI Engineer (Oct 2026 – Present):** Shipped production FastAPI + PostgreSQL 16 + React 19 microservices—Protocol Reading control plane (8 Alembic migrations, 38 OpenAPI 3.1 endpoints, idempotent Didar CRM outbox worker, Fernet-encrypted live settings, **134 tests**) and 4-hour BigBlueButton Persian STT Meeting Minutes (**157 tests**, Word-matching A4 RTL PDF export).
- **Persian Poetry RLVR (IUST B.Sc. Thesis):** Audited **1.61M Ganjoor couplets** & P3R/Chaame corpora; deterministic rhyme/radif verifiers scored **0.9864 rhyme F1 / 0.9593 radif F1**; Kaggle Dual-T4 Stage-3 RLVR-v2 (`sft_ref` + ParsBERT reward, 720 rollouts) achieved **7/10 V3 rhyme & 0.8720 V3 rank** on held-out `P01–P10` vs **0/10 & 0.2820** for frontier `Qwen3-14B`.
- **Rahyab ([Live Engine](https://rahyab-tehran.charonam.workers.dev/)):** 70k-LOC real-time Tehran Bus/BRT/Metro multimodal router (time-dependent Dijkstra/RAPTOR, dated-timetable arrive-by planning, `/meet`, **2,000+ automated tests**).
- **Offline Konkur PWA ([Live App](https://konkur-bot.charonam.workers.dev/app)):** Zero-internet IndexedDB exam runner with +3/−1 scoring, idempotent UUID sync outbox, and **139 automated tests**.

---

### Flagship Public Repositories

| Repository | Stack | Verified Proof & Live Links |
|---|---|---|
| **[edge-gateway](https://github.com/Saman-ghorayshi/edge-gateway)** | Go · Redis Lua · Postgres · K8s | High-concurrency API gateway & reverse proxy for bad networks: isolated primary/backup failover, atomic Redis Lua limiters, TLS 1.3/mTLS, Prometheus histograms (**12/12 Go packages + live E2E failover verified**) · [Live Docs](https://saman-ghorayshi.github.io/edge-gateway/) |
| **[bidar](https://github.com/Saman-ghorayshi/bidar)** | Python · Kotlin · CF Workers · Node | Cross-platform anti-theft & censorship-resilient relay suite (`bidar_core` SDK + AndroidKeyStore ECDSA P-256 + **208 pytest + 10 Worker tests**, **11/11 CI matrix + APK + Gitleaks green**). |
| **[whalesignal](https://github.com/Saman-ghorayshi/whalesignal)** | JS · Python · CF Workers · D1 | Multi-chain on-chain whale intelligence & LLM alert pipeline across 6 chains (**259 tests**, **112,000+ live tracked whales**) · [Live Portal](https://saman-ghorayshi.github.io/whalesignal/) |
| **[vault-tab](https://github.com/Saman-ghorayshi/vault-tab)** | JS · WebAuthn · AES-256-GCM · MV3 | Zero-knowledge encrypted tab vault with raw COSE/CBOR hardware passkeys & on-device quantized Word2Vec search (**60 tests**) · [Live Demo](https://saman-ghorayshi.github.io/vault-tab/) |
| **[keeperhub-sentinel](https://github.com/Saman-ghorayshi/keeperhub-sentinel)** | Python · Aave V3 · MCP · Pytest | Autonomous Aave V3 health-factor monitor & auto-rebalancer using SHA3-256 Intent-Commit-Verify hashing (**233 tests**) · [Live Site](https://saman-ghorayshi.github.io/keeperhub-sentinel/) |
| **[text-steganography](https://github.com/Saman-ghorayshi/text-steganography)** | Python · Web Crypto · Binary I/O | 5-layer encrypted steganography across text, PNG LSB & 16-bit PCM WAV (**142 tests**) · [Live Web Crypto Demo](https://saman-ghorayshi.github.io/text-steganography/) |
| **[EntropyEngine](https://github.com/Saman-ghorayshi/EntropyEngine)** | C++20 · CMake · CTest · raylib | A* state-space search solver & visualizer using custom `std::hash<GameState>` canonicalization (**~100× search-space reduction**). |
| **[jobfiner](https://github.com/Saman-ghorayshi/jobfiner)** | Python · Selenium · TF-IDF / LLM | Multi-board job scraper, semantic CV fit scorer, terminal dashboard & automation (**141 tests**). |
| **[undetect](https://github.com/Saman-ghorayshi/undetect)** | Python · Computer Vision · FFT | 6-stage AI-detector robustness & blind-spot evaluation pipeline (**60 tests**) · [Live Research Page](https://saman-ghorayshi.github.io/undetect/) |

---

### Core Stack

<table>
<tr>
<td valign="top" width="33%">

**Backend & Distributed Systems**
- Python (FastAPI, SQLAlchemy, asyncio)
- Go 1.22+ (`pgx`, reverse proxy) · C++20
- TypeScript / Node.js · CF Workers (D1, R2)
- PostgreSQL 16 (Alembic) · Redis Lua

</td>
<td valign="top" width="33%">

**Applied AI, NLP & Hardware**
- PyTorch · RLVR / GRPO · Kaggle Dual-T4
- LLM APIs (OpenAI, Gemini, Groq)
- Whisper / Persian STT · OpenVINO
- ESP32-S3 (TinyUSB, ESP-NOW, BLE)

</td>
<td valign="top" width="33%">

**Security, Web3 & Adversarial QA**
- Solana (PDAs) · EVM · Aave V3 · BTC/TRON
- AndroidKeyStore P-256 · WebAuthn · AES-GCM
- Playwright · Pytest · Vitest · `node:test`
- Docker · Caddy · Keycloak · GitHub Actions

</td>
</tr>
</table>
