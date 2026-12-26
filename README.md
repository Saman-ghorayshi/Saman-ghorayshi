<div align="center">

<a href="https://saman-ghorayshi.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="Saman Ghorayshi — Backend, Distributed Systems, Applied AI & Adversarial QA Engineer" src="./assets/hero-dark.svg" width="100%">
  </picture>
</a>

<br/>

<a href="https://saman-ghorayshi.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-portfolio-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-portfolio-light.svg">
    <img alt="Live Portfolio" src="./assets/btn-portfolio-dark.svg" height="36">
  </picture>
</a>&nbsp;
<a href="https://saman-ghorayshi.github.io/Saman_Ghorayshi_Backend_AI_CV_2026.pdf">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-cv-backend-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-cv-backend-light.svg">
    <img alt="Backend & AI CV" src="./assets/btn-cv-backend-dark.svg" height="36">
  </picture>
</a>&nbsp;
<a href="https://saman-ghorayshi.github.io/Saman_Ghorayshi_Web3_QA_CV_2026.pdf">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-cv-web3-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-cv-web3-light.svg">
    <img alt="Web3 & QA CV" src="./assets/btn-cv-web3-dark.svg" height="36">
  </picture>
</a>&nbsp;
<a href="https://t.me/uewe5">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-telegram-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-telegram-light.svg">
    <img alt="Telegram @uewe5" src="./assets/btn-telegram-dark.svg" height="36">
  </picture>
</a>&nbsp;
<a href="https://x.com/euewe5">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-x-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-x-light.svg">
    <img alt="X @euewe5" src="./assets/btn-x-dark.svg" height="36">
  </picture>
</a>&nbsp;
<a href="mailto:saman12382usp@gmail.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-email-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-email-light.svg">
    <img alt="Email" src="./assets/btn-email-dark.svg" height="36">
  </picture>
</a>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg">
  <img alt="Engineering Proof Ledger" src="./assets/pillars-dark.svg" width="100%">
</picture>

</div>

<br/>

### Production Systems &amp; Research

- **Enterprise VoIP AI &amp; Sales Analytics (Zitech):** Hardened live Asterisk/SIP AudioSocket + FastAPI + SQLite WAL CRM sync backend; eliminated duplicate CRM writes via versioned CAS outbox leases, cut **59%** LLM schema rejections via JSON-schema enum decoding, and shipped 11 sales-manager analytics endpoints (`140ms` p50 on 1,000-call benchmark; **2,796 + 239 tests**).
- **Multi-Tenant `.NET 10` / PostgreSQL 17 e-Signature &amp; Billing:** Engineered `FOR UPDATE` / `SKIP LOCKED` wallet concurrency, frozen tariff snapshots, idempotent payment callbacks, isolated `002→006` canary migrations, and React lazy splitting (`545 KB → 283 KB`; **273/273 integration tests + 28/28 Chromium CDP QA states**).
- **HR Box Microservices (Zitech):** Shipped FastAPI + PostgreSQL 16 + React 19 Protocol Reading control plane (8 Alembic migrations, 38 OpenAPI 3.1 endpoints, Fernet-encrypted live settings, **134 tests**) and 4-hour BigBlueButton Persian STT &amp; Word-matching A4 RTL PDF export pipeline (**157 tests**).
- **Shaer-Fa 9B — Classical Persian Poetry RLVR/DDPO (IUST B.Sc. Thesis):** Audited **1.61M Ganjoor couplets**; built zero-leak `shaer_fa_v3` (**33.5k train / 1.8k val, 130 meters**), rhyme/radif verifiers (**0.9864 / 0.9593 F1**), and 9-stage Kaggle Dual-T4 `Qwen3.5-9B` Dual-Adapter DDPO (`DDPO+BoN4` **0.982 rank, 70% qafiyeh, 0 copies**; V9.2 unseen **18/20 strict-dual**).
- **Live Edge Systems:** **[Rahyab](https://rahyab-tehran.charonam.workers.dev/)** (70k-LOC Tehran multimodal transit router, **2,000+ tests**) · **[Offline Konkur PWA](https://konkur-bot.charonam.workers.dev/app)** (zero-internet IndexedDB exam runner) · **NewsCurator v10** (live CF Workers + D1 tech aggregator, **93/93 tests**).

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img alt="" src="./assets/divider-dark.svg" width="100%">
</picture>
</div>

### Flagship Public Repositories

| Repository | Stack | Verified Architecture &amp; Live Links |
|---|---|---|
| **[edge-gateway](https://github.com/Saman-ghorayshi/edge-gateway)** | Go 1.25 · Redis Lua · Postgres · K8s | WAN-resilient reverse proxy &amp; API gateway: isolated primary/backup failover, atomic Redis Lua limiters, TLS 1.3/mTLS, Prometheus histograms (**12/12 Go packages + live E2E**) · [Live Docs](https://saman-ghorayshi.github.io/edge-gateway/) |
| **[bidar](https://github.com/Saman-ghorayshi/bidar)** | Python · Kotlin · CF Workers · Node | Cross-device security &amp; censorship-resilient relay suite (`bidar_core` SDK + AndroidKeyStore ECDSA P-256 + **208 Pytest + 10 Worker tests**, **11/11 CI + APK + Gitleaks green**) |
| **[whalesignal](https://github.com/Saman-ghorayshi/whalesignal)** | JS · Python · CF Workers · D1 · R2 | **SONAR** — 8-worker, 6-chain whale intelligence &amp; LLM alert pipeline (**268 Node + 67 Python tests**, ~90× D1 row-read reduction, Base58Check TRON, Solana ATA deltas) · [Live Portal](https://saman-ghorayshi.github.io/whalesignal/) |
| **[vault-tab](https://github.com/Saman-ghorayshi/vault-tab)** | JS · WebAuthn · AES-256-GCM · MV3 | Zero-knowledge encrypted tab vault with raw COSE/CBOR hardware passkeys &amp; on-device quantized Word2Vec search (**60 tests**) · [Live Demo](https://saman-ghorayshi.github.io/vault-tab/) |
| **[keeperhub-sentinel](https://github.com/Saman-ghorayshi/keeperhub-sentinel)** | Python · Aave V3 · MCP · Pytest | Autonomous Aave V3 health-factor monitor &amp; auto-rebalancer using SHA3-256 Intent-Commit-Verify hashing (**233 tests**) · [Live Site](https://saman-ghorayshi.github.io/keeperhub-sentinel/) |
| **[text-steganography](https://github.com/Saman-ghorayshi/text-steganography)** | Python · Web Crypto · Binary I/O | 5-layer encrypted steganography across Unicode text, PNG LSB &amp; 16-bit PCM WAV with steganalysis detection (**142 tests**) · [Live Demo](https://saman-ghorayshi.github.io/text-steganography/) |
| **[EntropyEngine](https://github.com/Saman-ghorayshi/EntropyEngine)** | C++20 · CMake · CTest · raylib | Canonical A* state-space search solver &amp; visualizer using custom `std::hash<GameState>` symmetry folding (**~100× search-space reduction**) |
| **[undetect](https://github.com/Saman-ghorayshi/undetect)** | Python · Computer Vision · FFT | 6-stage AI-detector robustness &amp; blind-spot evaluation pipeline (**60 tests**) · [Research Page](https://saman-ghorayshi.github.io/undetect/) |
| **[jobfiner](https://github.com/Saman-ghorayshi/jobfiner)** | Python · Selenium · TF-IDF / LLM | Multi-board job scraper, semantic CV fit scorer, terminal dashboard &amp; workflow automation (**141 tests**) |
| **[bluetooth-dongle-fix](https://github.com/Saman-ghorayshi/bluetooth-dongle-fix)** | PowerShell · Win32 PnP · Diagnostics | Automated Windows Code 31 / `CM_PROB_FAILED_ADD` dual-radio USB Bluetooth diagnostic &amp; repair toolkit · [Guide](https://saman-ghorayshi.github.io/bluetooth-dongle-fix/) |

<br/>

<details>
<summary><strong>Applied AI Research · Shaer-Fa 9B Ablation Ladder &amp; Verification Proof</strong></summary>

<br/>

| Stage (`Qwen3.5-9B`, Kaggle Dual-T4) | Mean Rank | Strict Qafiyeh (30-prompt) | OOV Rhyme Rate | Key Architectural Mechanism |
|---|---:|---:|---:|---|
| Base `Qwen3.5-9B` | `0.282` | `0 / 30` | — | Unconstrained frontier baseline |
| `SFT v4.2` (`shaer_fa_v3`) | `0.871` | `15 / 30` (`50.0%`) | `11.7%` | Zero-leak 33.5k train / 130 meters corpus |
| `Dual-Adapter DDPO` (`97.16% pref_acc`) | `0.942` | `18 / 30` (`60.0%`) | `5.0%` | Bit-exact `logits_to_keep`, 2.3× OOV cut |
| **`DDPO + BoN4` (WQRM-Fa v4)** | **`0.982`** | **`21 / 30` (`70.0%`)** | **`5.0%`** | `0` Ganjoor copies · `0.935–0.941` RM AUC |
| **V9.2 Unseen Generalization** | — | **`18 / 20` (`90.0%`)** | — | Strict-dual meter + rhyme on unseen prompts |

</details>

<details>
<summary><strong>Full Technical Architecture Matrix · Languages, Data, AI &amp; Security QA</strong></summary>

<br/>

<table>
<tr>
<td valign="top" width="33%">

**Backend &amp; Distributed Systems**
- Python (FastAPI, SQLAlchemy, asyncio)
- Go 1.25 (`pgx`, reverse proxy) · `.NET 10` (C#)
- C++20 (CMake, CTest) · TypeScript / Node.js
- Cloudflare Workers (D1, R2, KV, Queues)
- PostgreSQL 16/17 (`FOR UPDATE`, Alembic)
- SQLite WAL (CAS Outbox) · Redis Lua

</td>
<td valign="top" width="33%">

**Applied AI, NLP &amp; Embedded**
- PyTorch · QLoRA · SFT · RLVR / GRPO / DDPO
- Deterministic Verifiers &amp; Reward Models
- Constrained JSON-Schema Decoding
- Asterisk/SIP Voice AI · Whisper Persian STT
- React 19 · Next.js · Offline IndexedDB PWAs
- ESP32-S3 (TinyUSB, ESP-NOW, BLE)

</td>
<td valign="top" width="33%">

**Web3, Security &amp; Adversarial QA**
- Solana (PDAs, ATA) · EVM · Aave V3 · BTC/TRON
- AndroidKeyStore ECDSA P-256 · WebAuthn
- AES-256-GCM · Fernet · SHA3-256 Commits
- Pytest · Playwright / CDP · `node:test` · Vitest
- Docker Compose · Caddy · Keycloak SSO
- GitHub Actions Multi-OS CI · Gitleaks

</td>
</tr>
</table>

</details>

<br/>

<div align="center">
  <sub>Interactive scroll dossier &amp; live telemetry at <a href="https://saman-ghorayshi.github.io">saman-ghorayshi.github.io</a> · Direct inquiries via <a href="mailto:saman12382usp@gmail.com">saman12382usp@gmail.com</a> or <a href="https://t.me/uewe5">t.me/uewe5</a></sub>
</div>
