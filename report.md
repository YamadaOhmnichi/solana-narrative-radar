# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-31T06:24:47+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. Dev Tooling & Infra  —  confidence: Medium  (score 238.5)

- GitHub repos matching: **49**  (top velocity 238.49 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [Felipeellis/gforce-m-tron-pro](https://github.com/Felipeellis/gforce-m-tron-pro) — 73.25 stars/day
  - [nabilfoster1/anchor-browser](https://github.com/nabilfoster1/anchor-browser) — 72.62 stars/day
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 37.87 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 49 tooling repos at 238.49 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 2. AI Agents on Solana  —  confidence: High  (score 136.7)

- GitHub repos matching: **21**  (top velocity 96.73 stars/day)
- Headline mentions (last fortnight): **5**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Solana lender Save to shut down after exploit, citing AI security risks
  - Meta’s AI Chief Apologizes After Leaked Audio Reveals What He Thinks of Human Workers
  - FBI Investigates Hack That Stole Code From Google’s Most Powerful AI Model

  Top repos:
  - [nabilfoster1/anchor-browser](https://github.com/nabilfoster1/anchor-browser) — 72.62 stars/day
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 11.26 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 4.85 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 96.73 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in nabilfoster1/anchor-browser-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 3. Security & Threats  —  confidence: High  (score 128.4)

- GitHub repos matching: **13**  (top velocity 32.43 stars/day)
- Headline mentions (last fortnight): **12**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Coinbase confirms $87.5M loss from Christmas Day exploit
  - Solana lender Save to shut down after exploit, citing AI security risks
  - Hylo offers 10% bounty to recover funds after $9.86M Solana exploit

  Top repos:
  - [ur4ix/SolOS](https://github.com/ur4ix/SolOS) — 24.58 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 4.85 stars/day
  - [57blocks/ai-security-audit](https://github.com/57blocks/ai-security-audit) — 1.7 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 32.43 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (12 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 4. DeFi / Trading Infra  —  confidence: High  (score 120.2)

- GitHub repos matching: **56**  (top velocity 96.16 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Crypto wallet tracker Cielo to shut down five months after trading bot acquisition
  - S&P ranks Ethereum lowest risk for DeFi lending, ahead of Solana and Base
  - CFTC Overstepped in Approving Stock Perps, Judge Rules, Halting Kalshi and Coinbase Bets

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 37.87 stars/day
  - [Solizardking/Crust](https://github.com/Solizardking/Crust) — 15.73 stars/day
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 11.26 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 56 trading-infrastructure repos at 96.16 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (3 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 5. Meme & Speculation  —  confidence: High  (score 90.1)

- GitHub repos matching: **14**  (top velocity 49.32 stars/day)
- Headline mentions (last fortnight): **1**
- Market 7d avg change: **16.37%**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec

  Top repos:
  - [ur4ix/SolOS](https://github.com/ur4ix/SolOS) — 24.58 stars/day
  - [akshaykdm40-debug/solana-sniper-bot](https://github.com/akshaykdm40-debug/solana-sniper-bot) — 5.29 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 5.15 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change 16.37%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change 16.37% so traders see which launches have real retention vs. pure rotation.

### 6. Wallets & UX  —  confidence: Medium  (score 16.7)

- GitHub repos matching: **17**  (top velocity 8.72 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Crypto wallet tracker Cielo to shut down five months after trading bot acquisition

  Top repos:
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 3.07 stars/day
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 1.61 stars/day
  - [Gakmots/Meridia-Wallet](https://github.com/Gakmots/Meridia-Wallet) — 1.12 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 17 new wallet/onboarding repos at 8.72 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 1 this period — users clearly need guardrails).

### 7. RWA & Tokenization  —  confidence: Medium  (score 16.3)

- GitHub repos matching: **3**  (top velocity 0.31 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization

  Top repos:
  - [octaquant/intentproof](https://github.com/octaquant/intentproof) — 0.22 stars/day
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.05 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.04 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (3 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.

### 8. Payments & Stablecoins  —  confidence: Low  (score 10.9)

- GitHub repos matching: **8**  (top velocity 2.93 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **0/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization

  Top repos:
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 1.61 stars/day
  - [escro-ai/escro.ai](https://github.com/escro-ai/escro.ai) — 0.92 stars/day
  - [Mizd1r/runefi](https://github.com/Mizd1r/runefi) — 0.13 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.
