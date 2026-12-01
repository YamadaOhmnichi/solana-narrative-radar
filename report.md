# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-01T02:07:17+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. DeFi / Trading Infra  —  confidence: High  (score 1821.2)

- GitHub repos matching: **52**  (top velocity 1765.25 stars/day)
- Headline mentions (last fortnight): **7**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Formation Securities plans Solana stock trading venue under SEC exemption
  - Strategy Buys $71.5M in Bitcoin as It Faces Removal From MSCI Stock Indexes
  - Bluefin to shut down perps, refocus on spot trading and tokenized RWAs

  Top repos:
  - [donniesantana8528/raydium-mev-bot](https://github.com/donniesantana8528/raydium-mev-bot) — 200.0 stars/day
  - [WilbertGolden59/flashbots-trading-bot](https://github.com/WilbertGolden59/flashbots-trading-bot) — 198.0 stars/day
  - [saddle-mint/ledger-mev-bot](https://github.com/saddle-mint/ledger-mev-bot) — 190.0 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 52 trading-infrastructure repos at 1765.25 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (7 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 2. Meme & Speculation  —  confidence: Medium  (score 1768.5)

- GitHub repos matching: **21**  (top velocity 1765.25 stars/day)
- Headline mentions (last fortnight): **0**
- Market 7d avg change: **1.63%**
- Cross-source confirmation: **1/3**

  Top repos:
  - [donniesantana8528/raydium-mev-bot](https://github.com/donniesantana8528/raydium-mev-bot) — 200.0 stars/day
  - [WilbertGolden59/flashbots-trading-bot](https://github.com/WilbertGolden59/flashbots-trading-bot) — 198.0 stars/day
  - [saddle-mint/ledger-mev-bot](https://github.com/saddle-mint/ledger-mev-bot) — 190.0 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change 1.63%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change 1.63% so traders see which launches have real retention vs. pure rotation.

### 3. Dev Tooling & Infra  —  confidence: Medium  (score 493.6)

- GitHub repos matching: **50**  (top velocity 493.58 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [wheatear25/pump-fun-volume-bot-mev-x64](https://github.com/wheatear25/pump-fun-volume-bot-mev-x64) — 188.0 stars/day
  - [namespace-recursion/solana-sniper-bot](https://github.com/namespace-recursion/solana-sniper-bot) — 187.0 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 53.25 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 50 tooling repos at 493.58 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 4. AI Agents on Solana  —  confidence: High  (score 95.2)

- GitHub repos matching: **18**  (top velocity 63.17 stars/day)
- Headline mentions (last fortnight): **4**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - This AI Chatbot Can Process Encrypted Prompts—But Don't Share Your Secrets With It Just Yet
  - Anthropic Delays Its Next AI Model’s Training, Puts Speed Limit on Self-Improving AI
  - This AI System Automatically Finds Ways to Beat Nation-State Internet Censorship

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 53.25 stars/day
  - [teraus111/web3-agent-kit-solana-trading](https://github.com/teraus111/web3-agent-kit-solana-trading) — 4.1 stars/day
  - [SpaceDataRig/space-data-rig](https://github.com/SpaceDataRig/space-data-rig) — 3.04 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 63.17 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in samrasmail681-sys/solana-pump-fun-sniper-bot-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 5. Security & Threats  —  confidence: High  (score 79.2)

- GitHub repos matching: **9**  (top velocity 55.24 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Crypto investigators flag suspected $106M theft, $786K Solana bot drain
  - UK regulator plans tighter DeFi rules, citing $6.3B Binance hack: Report
  - Crypto hack losses equal 57 cents per $1 earned onchain: Ark’s Valente

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 53.25 stars/day
  - [GuiBibeau/artex-program](https://github.com/GuiBibeau/artex-program) — 1.2 stars/day
  - [Phat1911/Tributary](https://github.com/Phat1911/Tributary) — 0.17 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 55.24 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (3 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 6. Wallets & UX  —  confidence: High  (score 27.0)

- GitHub repos matching: **17**  (top velocity 10.99 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - DTCC Plans Solana Expansion as Wallet Rules Limit Access
  - Bitcoin Researchers Propose Quantum-Resistant Signatures That Preserve Wallet Features

  Top repos:
  - [floatdotxyz/float](https://github.com/floatdotxyz/float) — 4.59 stars/day
  - [h100envy/gem-search](https://github.com/h100envy/gem-search) — 4.21 stars/day
  - [nibblescreative-afk/darkseek](https://github.com/nibblescreative-afk/darkseek) — 0.9 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 17 new wallet/onboarding repos at 10.99 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 2 this period — users clearly need guardrails).

### 7. RWA & Tokenization  —  confidence: Medium  (score 24.3)

- GitHub repos matching: **4**  (top velocity 0.31 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Bluefin to shut down perps, refocus on spot trading and tokenized RWAs
  - RWA protocol stUSDT winds down 3 years after $2.3B TVL peak

  Top repos:
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.17 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.07 stars/day
  - [truenorth-lj/sofinance-public](https://github.com/truenorth-lj/sofinance-public) — 0.04 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (4 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.

### 8. Payments & Stablecoins  —  confidence: Medium  (score 16.9)

- GitHub repos matching: **5**  (top velocity 0.94 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization
  - Zelle picks Solana for ZelleUSD stablecoin and international payments

  Top repos:
  - [makedotfun/prize-escrow](https://github.com/makedotfun/prize-escrow) — 0.39 stars/day
  - [orrery-node/orrery](https://github.com/orrery-node/orrery) — 0.25 stars/day
  - [startgameauthor/contingency](https://github.com/startgameauthor/contingency) — 0.15 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.
