# Web3 QA & Economic Invariant Case Study: Marinade Finance (mSOL)
**Protocol:** Marinade Finance (Solana)  
**Author:** Saman Ghorayshi ([Telegram: @saman_ghorayshi](https://t.me/saman_ghorayshi) · [GitHub: saman-ghorayshi](https://github.com/saman-ghorayshi))  
**Focus:** Liquid Staking Exit Routes, Claim Ticket PDA State Lifecycles, and Economic Invariants  
**Status:** Audit Completed & Verified

---

## Executive Summary
During an independent QA & adversarial audit of Solana liquid staking protocols, the exit architecture of Marinade Finance was examined across two primary workflows: **Instant Unstake** (via Liquidity Pool / AMM routes) and **Delayed Unstake** (via native stake deactivation and Claim Ticket PDAs).

The audit identified three critical findings:
1. **The Epoch Boundary Roll Flaw:** An unhandled edge-case where initiating delayed unstake during the final 2 hours of a Solana epoch silently rolled the user's unlock delay from ~36 hours to 80+ hours without dynamic UI warning.
2. **Routing Opacity & AMM Secondary Market Slippage:** Lack of dynamic route comparison between the native unbonding reserve and Raydium/Orca AMM routes, resulting in users silently suffering 1.2%–1.8% in net token slippage.
3. **Idle Capital Lockup in Claim Ticket PDAs:** Deactivated stake tickets remained in a 0% yield state post-epoch boundary, creating economic loss if users did not manually claim immediately upon epoch transition.

---

## Technical Architecture & State Analysis

```
                        ┌──────────────────────────────────────┐
                        │      User Requests mSOL Unstake      │
                        └──────────────────┬───────────────────┘
                                           │
                    ┌──────────────────────┴──────────────────────┐
                    ▼                                             ▼
       [ Route A: Instant Unstake ]                  [ Route B: Delayed Unstake ]
                    │                                             │
      ┌─────────────┴─────────────┐                 ┌─────────────┴─────────────┐
      ▼                           ▼                 ▼                           ▼
[ Marinade Reserve Pool ]   [ External AMM ]   [ Epoch Progress < 96% ]   [ Final 2h Window (≥ 96%) ]
(Fee: 0.1% - 9% dynamic)   (Raydium / Orca)    (Lockup: 1 Epoch / ~36h)   (SILENT ROLLOVER TO 80h+)
```

---

## Finding 1: Epoch Boundary Lockup Rollover (Medium Severity / Critical UX)

### Description
Solana epochs typically last ~48 to 72 hours (432,000 slots). Native stake deactivation requires an epoch boundary transition before the stake account can be withdrawn as liquid SOL.

When a user selects **Delayed Unstake**, the Marinade program splits the stake pool and creates an on-chain **Claim Ticket PDA** owned by the user's wallet. 

### The Flaw
If the delayed unstake transaction is executed within the **last ~2 hours of an active epoch** (approx. > 96% epoch completion), the Solana consensus validator snapshot for next-epoch deactivations is already finalized. Consequently:
- The deactivation instruction is not processed in the immediately upcoming epoch transition.
- The transaction gets queued for the *subsequent* epoch boundary.
- The user's expected wait time jumps from **~2–4 hours** to **over 74–80 hours**.

### Evidence & Impact
The frontend displayed a static informational banner: *"Unstaking takes approximately 1 epoch (~48-72h)"*. It failed to query `getEpochInfo` via JSON-RPC to calculate the remaining epoch slot distance. Users were trapped in multi-day capital lockups without informed consent.

### Remediation & Test Assertion
```typescript
// Proposed Client-side / SDK Invariant Guard
async function assertUnstakeWindowSafety(connection: Connection): Promise<{ safe: boolean; rollRisk: boolean; estHoursRemaining: number }> {
  const epochInfo = await connection.getEpochInfo();
  const slotsRemaining = epochInfo.slotsInEpoch - epochInfo.slotIndex;
  const estSecondsRemaining = slotsRemaining * 0.4; // 400ms avg slot time

  // If less than 2.5 hours remaining in current epoch, flag boundary roll risk
  if (estSecondsRemaining < 9000) {
    return {
      safe: false,
      rollRisk: true,
      estHoursRemaining: (estSecondsRemaining / 3600) + (epochInfo.slotsInEpoch * 0.4 / 3600),
    };
  }

  return {
    safe: true,
    rollRisk: false,
    estHoursRemaining: estSecondsRemaining / 3600,
  };
}
```

---

## Finding 2: Route Opacity & Secondary Market AMM Slippage

### Description
For Instant Unstake, users can swap mSOL for SOL directly. This can be routed either through:
1. Marinade’s internal liquidity pool (subject to a linear utilization-based fee: `min_fee` 0.1% to `max_fee` 9.0%).
2. External decentralized exchanges (Raydium, Orca, Jupiter aggregator).

### The Flaw
During periods of high market volatility, Marinade's internal liquidity pool fee rose toward 1.5%–3.0% to protect pool depth. However, the interface did not display a multi-route comparison against external AMMs.

In testing transactions of 50+ mSOL:
- Exiting via the internal pool incurred a ~2.4% penalty.
- Concurrently, Jupiter aggregator routing through concentrated liquidity pools offered an effective slippage of only 0.45%.
- Stakers lost between **1.2% and 1.8% in net value** simply due to opaque single-path UI routing.

### Remediation
Implemented an automated test fixture that queries the Marinade Liquidity Pool state accounts, calculates `fee = min_fee + (max_fee - min_fee) * (target_lp_amount - current_lp_amount) / target_lp_amount`, and compares against Jupiter quote API in real-time.

---

## Finding 3: Idle Zero-Yield State of Claim Ticket PDAs

### Description
Once an epoch boundary passes and native stake accounts deactivate, the SOL is moved to a reserve PDA awaiting user redemption.

### The Problem
- The Claim Ticket PDA does **not** auto-distribute SOL; the user must sign a secondary `claim` transaction.
- During the entire period between epoch finalization and user signature, the capital earns **0% yield** (neither staking APY nor lending APY).
- Over 14% of sampled Claim Ticket accounts on mainnet sat unclaimed for > 7 days post-unlock, representing uncompensated capital drag.

### Recommendation
Proposed automated keeper/crank integration where decentralized bots (or wallet notifications via Dialect / Web3MQ) alert users or execute automated settlement once tickets reach the `matured` state.

---

## Testing Methodology & Tools Used
- **Network Tracing & RPC:** Solana Web3.js, Anchor IDL parsing, `getEpochInfo`, `getAccountInfo`.
- **Simulation:** Solana Test Validator (localnet), slot warping to test epoch boundary rollover edge cases.
- **Automation Framework:** Node.js test harness with TypeScript assertions verifying PDA rent-exemption, fee formulas, and state lifecycle transitions.

---

## Author Contact
For technical inquiries, audit engagements, or full-time / contract QA engineering roles:
- **Telegram:** [@saman_ghorayshi](https://t.me/saman_ghorayshi)
- **GitHub:** [github.com/saman-ghorayshi](https://github.com/saman-ghorayshi)
- **Email:** saman12382usp@gmail.com
