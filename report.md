# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-09T11:25:35+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. DeFi / Trading Infra  —  confidence: High  (score 284.5)

- GitHub repos matching: **49**  (top velocity 212.46 stars/day)
- Headline mentions (last fortnight): **9**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Formation Securities plans Solana stock trading venue under SEC exemption
  - ETH, HYPE, BTC, SILVER, NVDA: Most Traded Perps On Decrypt
  - Tether plans stake in Ethena Labs to widen its DeFi reach

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 144.12 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 16.09 stars/day
  - [ademgokce1/solana-token-swap-tutorial](https://github.com/ademgokce1/solana-token-swap-tutorial) — 13.67 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 49 trading-infrastructure repos at 212.46 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (9 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 2. Dev Tooling & Infra  —  confidence: Medium  (score 231.2)

- GitHub repos matching: **54**  (top velocity 231.16 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 144.12 stars/day
  - [sPennington55/solana-pumpfun-jito-sniper](https://github.com/sPennington55/solana-pumpfun-jito-sniper) — 27.0 stars/day
  - [sPennington55/solana-rent-reclaim-cli-sniper](https://github.com/sPennington55/solana-rent-reclaim-cli-sniper) — 16.5 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 54 tooling repos at 231.16 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 3. Wallets & UX  —  confidence: High  (score 161.4)

- GitHub repos matching: **22**  (top velocity 145.43 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - DTCC Plans Solana Expansion as Wallet Rules Limit Access
  - Jack Dorsey-Backed Bitcoin Wallet Bitkey Hit by Shipping Partner Data Breach

  Top repos:
  - [groupatagde1982/cairnbook](https://github.com/groupatagde1982/cairnbook) — 115.0 stars/day
  - [ninamoll2023/Checker-Mnemonic](https://github.com/ninamoll2023/Checker-Mnemonic) — 18.4 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 6.0 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 22 new wallet/onboarding repos at 145.43 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 2 this period — users clearly need guardrails).

### 4. Meme & Speculation  —  confidence: High  (score 130.3)

- GitHub repos matching: **18**  (top velocity 96.4 stars/day)
- Headline mentions (last fortnight): **1**
- Market 7d avg change: **-12.94%**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec

  Top repos:
  - [sPennington55/solana-pumpfun-jito-sniper](https://github.com/sPennington55/solana-pumpfun-jito-sniper) — 27.0 stars/day
  - [sPennington55/solana-rent-reclaim-cli-sniper](https://github.com/sPennington55/solana-rent-reclaim-cli-sniper) — 16.5 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 16.09 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change -12.94%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change -12.94% so traders see which launches have real retention vs. pure rotation.

### 5. AI Agents on Solana  —  confidence: High  (score 55.1)

- GitHub repos matching: **19**  (top velocity 31.07 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Bitcoin Developers Have a Plan B if AI or Quantum Computers Break Its Future Security
  - Microsoft Wants Governments to Put Legal Limits on AI Development
  - BNB Chain details new layer-1 for trading, private finance and AI

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 13.67 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 6.0 stars/day
  - [teraus111/web3-agent-kit-solana-trading](https://github.com/teraus111/web3-agent-kit-solana-trading) — 3.59 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 31.07 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in samrasmail681-sys/solana-pump-fun-sniper-bot-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 6. Security & Threats  —  confidence: High  (score 50.7)

- GitHub repos matching: **11**  (top velocity 18.69 stars/day)
- Headline mentions (last fortnight): **4**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Megaport confirms 5 Latitude.sh servers breached amid crypto theft claims
  - Jack Dorsey-Backed Bitcoin Wallet Bitkey Hit by Shipping Partner Data Breach
  - EXCLUSIVE: How THORChain reopened Ether trading after the $1.5B Bybit hack

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 13.67 stars/day
  - [fonecc/web3-agent-skills](https://github.com/fonecc/web3-agent-skills) — 3.0 stars/day
  - [getkenning/kenning](https://github.com/getkenning/kenning) — 0.88 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 18.69 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (4 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 7. RWA & Tokenization  —  confidence: Medium  (score 32.2)

- GitHub repos matching: **2**  (top velocity 0.16 stars/day)
- Headline mentions (last fortnight): **4**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Bitcoin Holders Are $177 Billion Underwater, the Largest Paper Loss in History

  Top repos:
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.1 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.06 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (2 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.

### 8. Payments & Stablecoins  —  confidence: High  (score 20.3)

- GitHub repos matching: **6**  (top velocity 4.26 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Zelle picks Solana for ZelleUSD stablecoin and international payments

  Top repos:
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 3.42 stars/day
  - [makedotfun/prize-escrow](https://github.com/makedotfun/prize-escrow) — 0.34 stars/day
  - [orrery-node/orrery](https://github.com/orrery-node/orrery) — 0.18 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.
