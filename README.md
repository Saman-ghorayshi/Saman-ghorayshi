<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e293b,100:334155&height=120&section=header&text=Systems,%20Web3%20&%20Security%20Engineer&fontSize=28&fontColor=ffffff&fontAlignY=40&desc=Cryptography%20%C2%B7%20WebAuthn%20%C2%B7%20Multi-Chain%20QA%20%C2%B7%20Cloudflare%20Edge%20%C2%B7%20Python&descSize=13&descColor=94a3b8&descAlignY=65&animation=fadeIn" width="100%"/>

</div>

<br/>

## 👨‍💻 About Me

Software & Systems Engineer specialized in **cryptographic privacy tools, high-reliability edge pipelines, and adversarial Web3 / DeFi quality assurance**.

- 🛡️ **Test-Driven & Adversarial:** 350+ automated unit, fuzzing, and live integration tests across production repositories. Passionate about uncovering the silent consensus errors, race conditions, and RPC dropouts that unit tests miss.
- 🔐 **Cryptography & Systems:** Zero-dependency implementation of WebAuthn passkey assertion (raw COSE/CBOR binary parsing), client-side AES-256-GCM encryption, and custom on-device quantized neural embeddings.
- ⚡ **Multi-Chain & Cloud Edge:** Production serverless pipelines across Solana, EVM (Ethereum, Base, BSC, Arbitrum), Bitcoin, and TRON using Cloudflare Workers, Queues, and D1 SQLite.

📬 **Direct Contact:** [Telegram: @saman_ghorayshi](https://t.me/saman_ghorayshi) · [Email](mailto:saman12382usp@gmail.com) · [Portfolio](https://saman-ghorayshi.github.io) · [Twitter/X](https://x.com/saman_ghorayshi)

<br/>

## 🛠️ Core Tech Stack

<table>
<tr>
<td valign="top" width="33%">

**Blockchains & Security**
- **Solana** (Anchor, PDAs, Claim Tickets)
- **EVM** (Ethereum, Base, BSC, Arbitrum)
- **Bitcoin & TRON** (Mempool & Block RPCs)
- **Crypto:** AES-256-GCM, PBKDF2, WebAuthn

</td>
<td valign="top" width="33%">

**Backend & Reliability**
- **Languages:** Python (AsyncIO, FastAPI), TypeScript
- **Cloud/Edge:** Cloudflare Workers, D1 SQLite, R2
- **Patterns:** Outbox Queues, Circuit Breakers, Idempotency
- **Databases:** PostgreSQL, SQLite, Redis

</td>
<td valign="top" width="33%">

**QA & Test Automation**
- **Testing:** `node:test`, `pytest`, `vitest`
- **Automation:** Playwright, Puppeteer, Selenium
- **Fuzzing:** Network Fault Injection, State Fuzzing
- **CI/CD:** GitHub Actions Matrix Builds, Docker

</td>
</tr>
</table>

<br/>

## 🌟 Featured Engineering Flagships

<table>
<tr>
<td width="50%">

### 🔐 [VaultTab](https://github.com/saman-ghorayshi/vault-tab)
*Zero-Knowledge Encrypted Tab Manager & Passkey Vault (MV3)*

- **Hardware Passkeys:** Zero-dependency WebAuthn hardware passkey registration and assertion with raw COSE/CBOR decoding.
- **Client Encryption:** Zero-knowledge AES-256-GCM + PBKDF2 (600,000 iterations) with salt and IV entropy.
- **On-Device Machine Learning:** Hand-rolled Word2Vec neural embedder with negative sampling $O(k+1)$, int8 weight quantization, and K-Means clustering in pure JavaScript.
- **38 automated unit & invariant tests** passing across Node 20/22/24 CI.

</td>
<td width="50%">

### 🐋 [WhaleSignal](https://github.com/saman-ghorayshi/whalesignal)
*Multi-Chain On-Chain Whale Intelligence & Alert Engine*

- Architected a 3-worker pipeline (Scanner → Analyst → Bot) across **6 blockchains** (BTC, ETH, BSC, Base, TRON, Solana) running on Cloudflare Workers and D1.
- Built an adversarial test harness isolating live RPC failovers, swallowed circuit breaker exceptions, and database lock conditions.
- **265+ automated tests** in `node:test` + daily scheduled CI evaluation runs.

</td>
</tr>
<tr>
<td width="50%">

### 📑 [Marinade Finance mSOL Audit](./MARINADE_FINANCE_MSOL_QA_AUDIT.md)
*DeFi Liquid Staking QA & Economic Invariant Case Study*

- Audited liquid unstake state machines and Claim Ticket PDA lifecycles on Solana.
- **Critical Finding:** Discovered that delayed unstakes in the final 2-hour epoch window silently rolled user lockups from ~36h to 80+ hours without dynamic warning.
- **Slippage Discovery:** Uncovered route opacity between internal reserves and external AMMs that silently cost stakers 1.2%–1.8% in net slippage.

</td>
<td width="50%">

### 🔋 [Battery Guard (Anti-Theft Intrusion System)](https://github.com/saman-ghorayshi/battery-music-notifier)
*Cross-Platform Anti-Theft & Intrusion Detection System*

- Engineered a 4-tier network failover (USB ADB tunnel → UDP beacon → HTTPS Worker Relay → Telegram).
- Auto-probes local SOCKS5 proxy ports (v2ray, Clash, Hiddify) with handshake verification to survive hostile network conditions.
- Automated webcam intruder capture on failed Windows logons (Event 4625) with local face verification.
- **80+ automated tests** verifying socket ACKs, brute-force shields, and rate limits.

</td>
</tr>
</table>

<br/>

<div align="center">
  <sub>Built with engineering rigor, tested with adversarial scrutiny.</sub>
</div>
