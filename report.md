# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-04T07:57:04+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. DeFi / Trading Infra  —  confidence: High  (score 155.8)

- GitHub repos matching: **48**  (top velocity 99.76 stars/day)
- Headline mentions (last fortnight): **7**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Formation Securities plans Solana stock trading venue under SEC exemption
  - EXCLUSIVE: How THORChain reopened Ether trading after the $1.5B Bybit hack
  - Bluefin to shut down perps, refocus on spot trading and tokenized RWAs

  Top repos:
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 29.5 stars/day
  - [ademgokce1/solana-token-swap-tutorial](https://github.com/ademgokce1/solana-token-swap-tutorial) — 23.43 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 23.43 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 48 trading-infrastructure repos at 99.76 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (7 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 2. Security & Threats  —  confidence: High  (score 143.9)

- GitHub repos matching: **12**  (top velocity 111.89 stars/day)
- Headline mentions (last fortnight): **4**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Crypto investigators flag suspected $106M theft, $786K Solana bot drain
  - ApeCoin Drops to Record Low After ApeChain Exploit Conjures 268M APE
  - EXCLUSIVE: How THORChain reopened Ether trading after the $1.5B Bybit hack

  Top repos:
  - [EmberNetworkio/gcoin](https://github.com/EmberNetworkio/gcoin) — 86.0 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 23.43 stars/day
  - [getkenning/kenning](https://github.com/getkenning/kenning) — 0.93 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 111.89 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (4 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 3. Meme & Speculation  —  confidence: Medium  (score 92.7)

- GitHub repos matching: **17**  (top velocity 85.06 stars/day)
- Headline mentions (last fortnight): **0**
- Market 7d avg change: **-3.84%**
- Cross-source confirmation: **1/3**

  Top repos:
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 29.5 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 23.43 stars/day
  - [QuantumOrb/QuantOrb](https://github.com/QuantumOrb/QuantOrb) — 8.84 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change -3.84%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change -3.84% so traders see which launches have real retention vs. pure rotation.

### 4. Dev Tooling & Infra  —  confidence: Medium  (score 66.2)

- GitHub repos matching: **55**  (top velocity 66.24 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [ademgokce1/solana-token-swap-tutorial](https://github.com/ademgokce1/solana-token-swap-tutorial) — 23.43 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 23.43 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 7.53 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 55 tooling repos at 66.24 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 5. AI Agents on Solana  —  confidence: High  (score 64.8)

- GitHub repos matching: **20**  (top velocity 40.78 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Bitcoin Crashes to Two-Year Low: It’s Not Just AI and Quantum Fears
  - Ethereum's Vitalik Buterin Criticizes 'Vagueposting' Over AI Threats to Cryptography
  - BNB Chain details new layer-1 for trading, private finance and AI

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 23.43 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 7.53 stars/day
  - [teraus111/web3-agent-kit-solana-trading](https://github.com/teraus111/web3-agent-kit-solana-trading) — 3.92 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 40.78 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in samrasmail681-sys/solana-pump-fun-sniper-bot-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 6. Payments & Stablecoins  —  confidence: High  (score 29.4)

- GitHub repos matching: **5**  (top velocity 5.42 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Zelle picks Solana for ZelleUSD stablecoin and international payments
  - Polygon Brings Its Cross-Border Payments Stack to Coinbase’s Base

  Top repos:
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 4.64 stars/day
  - [makedotfun/prize-escrow](https://github.com/makedotfun/prize-escrow) — 0.42 stars/day
  - [orrery-node/orrery](https://github.com/orrery-node/orrery) — 0.21 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.

### 7. Wallets & UX  —  confidence: Medium  (score 26.7)

- GitHub repos matching: **20**  (top velocity 18.72 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - DTCC Plans Solana Expansion as Wallet Rules Limit Access

  Top repos:
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 7.53 stars/day
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 4.64 stars/day
  - [h100envy/gem-search](https://github.com/h100envy/gem-search) — 4.02 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 20 new wallet/onboarding repos at 18.72 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 1 this period — users clearly need guardrails).

### 8. RWA & Tokenization  —  confidence: Medium  (score 24.2)

- GitHub repos matching: **3**  (top velocity 0.23 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Bluefin to shut down perps, refocus on spot trading and tokenized RWAs
  - RWA protocol stUSDT winds down 3 years after $2.3B TVL peak

  Top repos:
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.13 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.07 stars/day
  - [truenorth-lj/sofinance-public](https://github.com/truenorth-lj/sofinance-public) — 0.03 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (3 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.
