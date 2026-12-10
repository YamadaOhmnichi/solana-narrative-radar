# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-10T03:04:06+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. DeFi / Trading Infra  —  confidence: High  (score 253.7)

- GitHub repos matching: **50**  (top velocity 189.72 stars/day)
- Headline mentions (last fortnight): **8**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Formation Securities plans Solana stock trading venue under SEC exemption
  - Tether plans stake in Ethena Labs to widen its DeFi reach
  - France’s DeFi liability proposal could leave platforms paying

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 128.11 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 14.75 stars/day
  - [ademgokce1/solana-token-swap-tutorial](https://github.com/ademgokce1/solana-token-swap-tutorial) — 12.62 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 50 trading-infrastructure repos at 189.72 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (8 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 2. Dev Tooling & Infra  —  confidence: Medium  (score 209.0)

- GitHub repos matching: **52**  (top velocity 209.02 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 128.11 stars/day
  - [sPennington55/solana-pumpfun-jito-sniper](https://github.com/sPennington55/solana-pumpfun-jito-sniper) — 27.0 stars/day
  - [sPennington55/solana-rent-reclaim-cli-sniper](https://github.com/sPennington55/solana-rent-reclaim-cli-sniper) — 16.5 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 52 tooling repos at 209.02 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 3. Meme & Speculation  —  confidence: High  (score 123.7)

- GitHub repos matching: **16**  (top velocity 90.34 stars/day)
- Headline mentions (last fortnight): **1**
- Market 7d avg change: **-12.67%**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec

  Top repos:
  - [sPennington55/solana-pumpfun-jito-sniper](https://github.com/sPennington55/solana-pumpfun-jito-sniper) — 27.0 stars/day
  - [sPennington55/solana-rent-reclaim-cli-sniper](https://github.com/sPennington55/solana-rent-reclaim-cli-sniper) — 16.5 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 14.75 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change -12.67%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change -12.67% so traders see which launches have real retention vs. pure rotation.

### 4. Wallets & UX  —  confidence: Medium  (score 91.8)

- GitHub repos matching: **21**  (top velocity 83.83 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - DTCC Plans Solana Expansion as Wallet Rules Limit Access

  Top repos:
  - [groupatagde1982/cairnbook](https://github.com/groupatagde1982/cairnbook) — 57.5 stars/day
  - [ninamoll2023/Checker-Mnemonic](https://github.com/ninamoll2023/Checker-Mnemonic) — 15.33 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 6.0 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 21 new wallet/onboarding repos at 83.83 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 1 this period — users clearly need guardrails).

### 5. AI Agents on Solana  —  confidence: High  (score 50.8)

- GitHub repos matching: **19**  (top velocity 26.77 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - AI Productivity Gains Won’t Prevent More Rate Hikes, Fed Chair Says
  - AI Agents Now Drive Nearly 80% of Token Usage on OpenRouter
  - BNB Chain details new layer-1 for trading, private finance and AI

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 12.62 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 6.0 stars/day
  - [teraus111/web3-agent-kit-solana-trading](https://github.com/teraus111/web3-agent-kit-solana-trading) — 3.53 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 26.77 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in samrasmail681-sys/solana-pump-fun-sniper-bot-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 6. Security & Threats  —  confidence: High  (score 40.3)

- GitHub repos matching: **13**  (top velocity 16.29 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Megaport confirms 5 Latitude.sh servers breached amid crypto theft claims
  - EXCLUSIVE: How THORChain reopened Ether trading after the $1.5B Bybit hack
  - UK regulator plans tighter DeFi rules, citing $6.3B Binance hack: Report

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 12.62 stars/day
  - [fonecc/web3-agent-skills](https://github.com/fonecc/web3-agent-skills) — 1.5 stars/day
  - [57blocks/ai-security-audit](https://github.com/57blocks/ai-security-audit) — 1.08 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 16.29 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (3 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 7. Payments & Stablecoins  —  confidence: High  (score 28.1)

- GitHub repos matching: **7**  (top velocity 4.07 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Zelle picks Solana for ZelleUSD stablecoin and international payments
  - Solana Recruits Coinbase, Mastercard and Stripe for a 60-Member Quantum Defense Squad

  Top repos:
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 3.25 stars/day
  - [makedotfun/prize-escrow](https://github.com/makedotfun/prize-escrow) — 0.33 stars/day
  - [orrery-node/orrery](https://github.com/orrery-node/orrery) — 0.18 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.

### 8. RWA & Tokenization  —  confidence: Medium  (score 24.2)

- GitHub repos matching: **2**  (top velocity 0.16 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Bluefin to shut down perps, refocus on spot trading and tokenized RWAs

  Top repos:
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.1 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.06 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (2 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.
