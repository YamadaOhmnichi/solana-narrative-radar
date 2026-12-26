# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-26T13:06:22+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. Dev Tooling & Infra  —  confidence: Medium  (score 338.4)

- GitHub repos matching: **47**  (top velocity 338.4 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [Felipeellis/gforce-m-tron-pro](https://github.com/Felipeellis/gforce-m-tron-pro) — 112.0 stars/day
  - [nabilfoster1/anchor-browser](https://github.com/nabilfoster1/anchor-browser) — 111.33 stars/day
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 45.48 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 47 tooling repos at 338.4 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 2. AI Agents on Solana  —  confidence: High  (score 160.2)

- GitHub repos matching: **24**  (top velocity 136.18 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - The Year in AI Security 2026: The Machines Start Hacking on Their Own
  - The Best AI Large Language Models of 2026
  - The Year in Ethereum 2026: A Smaller 'Ship of Theseus' Races Quantum and AI Threats

  Top repos:
  - [nabilfoster1/anchor-browser](https://github.com/nabilfoster1/anchor-browser) — 111.33 stars/day
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 10.57 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 5.69 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 136.18 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in nabilfoster1/anchor-browser-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 3. DeFi / Trading Infra  —  confidence: High  (score 137.6)

- GitHub repos matching: **54**  (top velocity 105.61 stars/day)
- Headline mentions (last fortnight): **4**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Crypto wallet tracker Cielo to shut down five months after trading bot acquisition
  - S&P ranks Ethereum lowest risk for DeFi lending, ahead of Solana and Base
  - S&P ranks Ethereum lowest risk for DeFi lending, ahead of Solana and Base

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 45.48 stars/day
  - [Solizardking/Crust](https://github.com/Solizardking/Crust) — 11.83 stars/day
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 10.57 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 54 trading-infrastructure repos at 105.61 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (4 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 4. Security & Threats  —  confidence: High  (score 98.5)

- GitHub repos matching: **12**  (top velocity 50.5 stars/day)
- Headline mentions (last fortnight): **6**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Hylo offers 10% bounty to recover funds after $9.86M Solana exploit
  - Megaport confirms 5 Latitude.sh servers breached amid crypto theft claims
  - The Year in AI Security 2026: The Machines Start Hacking on Their Own

  Top repos:
  - [ur4ix/SolOS](https://github.com/ur4ix/SolOS) — 42.29 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 5.69 stars/day
  - [57blocks/ai-security-audit](https://github.com/57blocks/ai-security-audit) — 1.83 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 50.5 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (6 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 5. Meme & Speculation  —  confidence: High  (score 91.4)

- GitHub repos matching: **12**  (top velocity 65.06 stars/day)
- Headline mentions (last fortnight): **3**
- Market 7d avg change: **-1.19%**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec
  - Welcome to The Trenches: Decrypt and Phantom's New Meme Coin Situation Room
  - Tokenized stocks find an unlikely growth engine in memecoins

  Top repos:
  - [ur4ix/SolOS](https://github.com/ur4ix/SolOS) — 42.29 stars/day
  - [akshaykdm40-debug/solana-sniper-bot](https://github.com/akshaykdm40-debug/solana-sniper-bot) — 6.94 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 6.11 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change -1.19%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change -1.19% so traders see which launches have real retention vs. pure rotation.

### 6. RWA & Tokenization  —  confidence: Medium  (score 32.6)

- GitHub repos matching: **3**  (top velocity 0.59 stars/day)
- Headline mentions (last fortnight): **4**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - From Screen Price to Wallet: How a Tokenized Stock Swap Actually Works

  Top repos:
  - [octaquant/intentproof](https://github.com/octaquant/intentproof) — 0.5 stars/day
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.05 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.04 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (3 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.

### 7. Wallets & UX  —  confidence: High  (score 30.6)

- GitHub repos matching: **16**  (top velocity 14.56 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Crypto wallet tracker Cielo to shut down five months after trading bot acquisition
  - From Screen Price to Wallet: How a Tokenized Stock Swap Actually Works

  Top repos:
  - [groupatagde1982/cairnbook](https://github.com/groupatagde1982/cairnbook) — 6.39 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 3.38 stars/day
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 1.83 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 16 new wallet/onboarding repos at 14.56 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 2 this period — users clearly need guardrails).

### 8. Payments & Stablecoins  —  confidence: Medium  (score 11.5)

- GitHub repos matching: **8**  (top velocity 3.51 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization

  Top repos:
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 1.83 stars/day
  - [escro-ai/escro.ai](https://github.com/escro-ai/escro.ai) — 1.0 stars/day
  - [makedotfun/prize-escrow](https://github.com/makedotfun/prize-escrow) — 0.28 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.
