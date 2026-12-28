<div align="center">

<a href="https://saman-ghorayshi.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="Saman Ghorayshi — Backend, Distributed Systems and Applied AI Engineer" src="./assets/hero-dark.svg" width="100%">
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
    <img alt="Backend &amp; AI CV" src="./assets/btn-cv-backend-dark.svg" height="36">
  </picture>
</a>&nbsp;
<a href="https://saman-ghorayshi.github.io/Saman_Ghorayshi_Web3_QA_CV_2026.pdf">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-cv-web3-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/btn-cv-web3-light.svg">
    <img alt="Web3 &amp; QA CV" src="./assets/btn-cv-web3-dark.svg" height="36">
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
  <img alt="Core Focus Areas across Production Backend, Applied AI, Live Edge Systems and Web3 Security" src="./assets/pillars-dark.svg" width="100%">
</picture>

</div>

<br/>

### Production Systems &amp; Research

- **VoIP AI &amp; Sales Analytics (Zitech):** Hardened live Asterisk/SIP AudioSocket voice agents and CRM sync using versioned CAS outbox leases to prevent duplicate writes, JSON-schema enum decoding that cut LLM schema rejections by **59%**, and 11 sales-manager analytics endpoints (`140ms` p50 on 1,000 calls).
- **Multi-Tenant `.NET 10` / PostgreSQL 17 e-Signature &amp; Billing:** Fixed wallet concurrency (`FOR UPDATE` / `SKIP LOCKED`), froze tariff snapshots for idempotent payment callbacks, ran canary schema migrations (`002→006`), and lazy-split the React bundle (`545 KB → 283 KB`).
- **HR Box Microservices (Zitech):** Built a FastAPI + PostgreSQL 16 + React 19 protocol-reading control plane with Fernet-encrypted live settings and a 4-hour BigBlueButton Persian STT pipeline exporting Word-matched A4 RTL PDFs.
- **Shaer-Fa 9B — Classical Persian Poetry (IUST B.Sc. Thesis):** Audited **1.61M Ganjoor couplets** to build zero-leak `shaer_fa_v3` (**33.5k train / 1.8k val, 130 meters**), deterministic rhyme/radif verifiers (**0.9864 / 0.9593 F1**), and Dual-Adapter DDPO on `Qwen3.5-9B` (**0.982 rank, 70% strict qafiyeh, 0 copies; 18/20 unseen strict-dual**).
- **Live Edge Products:** **[Rahyab](https://rahyab-tehran.charonam.workers.dev/)** (live Tehran Bus, BRT, and Metro arrival times &amp; route planning) · **[Offline Konkur PWA](https://konkur-bot.charonam.workers.dev/app)** (browser exam runner working offline via IndexedDB with local sync) · **NewsCurator** (Cloudflare Workers + D1 tech news aggregator).
- **Bilingual HR Resume Matcher:** FastAPI + React recruiting app that parses Persian/English CVs, ranks candidates against job rubrics, and runs locally in Docker (private university software-design course repo).
- **ESP32-S3 Hardware Prototypes:** Embedded USB HID, ESP-NOW, and BLE experiments built on TinyUSB and ESP-IDF / Arduino.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img alt="" src="./assets/divider-dark.svg" width="100%">
</picture>
</div>

### Public Projects &amp; Live Demos

| Repository | Stack | What it does &amp; Live Links |
|---|---|---|
| **[edge-gateway](https://github.com/Saman-ghorayshi/edge-gateway)** | Go 1.25 · Redis Lua · Postgres · K8s | Reverse proxy and API gateway built for flaky WAN links with primary/backup failover, atomic Redis Lua rate limits, TLS 1.3/mTLS, and Prometheus metrics · [Docs](https://saman-ghorayshi.github.io/edge-gateway/) |
| **[bidar](https://github.com/Saman-ghorayshi/bidar)** | Python · Kotlin · CF Workers · Node | Cross-device laptop and phone alarm relay with AndroidKeyStore ECDSA P-256 hardware disarm keys · [Console](https://saman-ghorayshi.github.io/bidar/) |
| **[whalesignal](https://github.com/Saman-ghorayshi/whalesignal)** | JS · Python · CF Workers · D1 · R2 | **SONAR** — tracks large wallet moves across six blockchains (BTC, ETH, SOL, TRON, BSC, Base) with ~90× fewer D1 row reads and live market snapshots · [Portal](https://saman-ghorayshi.github.io/whalesignal/) |
| **[vault-tab](https://github.com/Saman-ghorayshi/vault-tab)** | JS · WebAuthn · AES-256-GCM · MV3 | Zero-knowledge encrypted browser tab vault using hardware passkeys (COSE/CBOR) and local quantized Word2Vec search · [Demo](https://saman-ghorayshi.github.io/vault-tab/) |
| **[keeperhub-sentinel](https://github.com/Saman-ghorayshi/keeperhub-sentinel)** | Python · Aave V3 · MCP | Aave V3 health-factor monitor and auto-rebalancer using SHA3-256 Intent-Commit-Verify hashing · [Site](https://saman-ghorayshi.github.io/keeperhub-sentinel/) |
| **[text-steganography](https://github.com/Saman-ghorayshi/text-steganography)** | Python · Web Crypto · Binary I/O | Password-encrypts and hides text inside Unicode, PNG LSB, or 16-bit PCM WAV files directly in the browser, with steganalysis checks · [Demo](https://saman-ghorayshi.github.io/text-steganography/) |
| **[undetect](https://github.com/Saman-ghorayshi/undetect)** | Python · Computer Vision · FFT | Measures how well open-source AI image detectors catch partial face edits across a 6-stage pipeline · [Results](https://saman-ghorayshi.github.io/undetect/) |
| **[EntropyEngine](https://github.com/Saman-ghorayshi/EntropyEngine)** | C++20 · CMake · raylib | Canonical A* state-space search solver and visualizer using `std::hash<GameState>` symmetry folding (~100× smaller search space) |
| **[jobfiner](https://github.com/Saman-ghorayshi/jobfiner)** | Python · Selenium · TF-IDF / LLM | Multi-board job scraper, semantic CV fit scorer, terminal dashboard, and application workflow helper |
| **[bluetooth-dongle-fix](https://github.com/Saman-ghorayshi/bluetooth-dongle-fix)** | PowerShell · Win32 PnP | Automated Windows Code 31 (`CM_PROB_FAILED_ADD`) dual-radio USB Bluetooth diagnostic and repair toolkit · [Guide](https://saman-ghorayshi.github.io/bluetooth-dongle-fix/) |
| **[Saman-ghorayshi.github.io](https://github.com/Saman-ghorayshi/Saman-ghorayshi.github.io)** | HTML · CSS · Three.js / Canvas · JS | Bilingual (`EN` / `فارسی RTL`) interactive scroll portfolio with 3D sculpture, studio artwork gallery, and downloadable CVs · [Live Site](https://saman-ghorayshi.github.io/) |

<br/>

<details>
<summary><strong>Shaer-Fa 9B · Evaluation Ladder</strong></summary>

<br/>

| Stage (`Qwen3.5-9B`, Kaggle Dual-T4) | Mean Rank | Strict Qafiyeh (30-prompt) | OOV Rhyme Rate | Key Mechanism |
|---|---:|---:|---:|---|
| Base `Qwen3.5-9B` | `0.282` | `0 / 30` | — | Unconstrained baseline |
| `SFT v4.2` (`shaer_fa_v3`) | `0.871` | `15 / 30` (`50.0%`) | `11.7%` | Zero-leak 33.5k train / 130 meters corpus |
| `Dual-Adapter DDPO` (`97.16% pref_acc`) | `0.942` | `18 / 30` (`60.0%`) | `5.0%` | Exact `logits_to_keep`, 2.3× OOV cut |
| **`DDPO + BoN4` (WQRM-Fa v4)** | **`0.982`** | **`21 / 30` (`70.0%`)** | **`5.0%`** | `0` Ganjoor copies · `0.935–0.941` RM AUC |
| **Unseen Generalization (V9.2)** | — | **`18 / 20` (`90.0%`)** | — | Strict-dual meter + rhyme on unseen prompts |

</details>

<details>
<summary><strong>Tech Stack Overview</strong></summary>

<br/>

<table>
<tr>
<td valign="top" width="33%">

**Backend &amp; Distributed Systems**
- Python (FastAPI, SQLAlchemy, asyncio)
- Go 1.25 (`pgx`, reverse proxy) · `.NET 10` (C#)
- C++20 (CMake) · TypeScript / Node.js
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

**Web3, Security &amp; Infrastructure**
- Solana (PDAs, ATA) · EVM · Aave V3 · BTC/TRON
- AndroidKeyStore ECDSA P-256 · WebAuthn
- AES-256-GCM · Fernet · SHA3-256 Commits
- Docker Compose · Caddy · Keycloak SSO
- Playwright / CDP · Pytest · `node:test` · Vitest
- GitHub Actions Multi-OS CI · Gitleaks

</td>
</tr>
</table>

</details>

<br/>

<div align="center">
  <sub>Interactive bilingual portfolio at <a href="https://saman-ghorayshi.github.io">saman-ghorayshi.github.io</a> · Direct contact via <a href="mailto:saman12382usp@gmail.com">saman12382usp@gmail.com</a> or <a href="https://t.me/uewe5">t.me/uewe5</a></sub>
</div>
