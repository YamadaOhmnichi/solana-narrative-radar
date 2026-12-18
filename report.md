# Solana Narrative Radar — Fortnightly Report

Generated: 2026-12-18T05:25:36+00:00  |  Methodology v0.1

## On-chain context (live, public RPC)

- Network throughput: **3495.3 TPS avg** (30 recent samples, non-vote share tracked)  
- TPS trend across samples: **3.83%**  
- Solana core: **4.2.2**

## Detected Narratives (ranked)

### 1. DeFi / Trading Infra  —  confidence: High  (score 204.9)

- GitHub repos matching: **55**  (top velocity 132.9 stars/day)
- Headline mentions (last fortnight): **9**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - S&P ranks Ethereum lowest risk for DeFi lending, ahead of Solana and Base
  - The SEC Just Blessed DeFi Lending—Without Writing a Rule
  - Bitcoin Bounces But Fear Index Stays Low: Is a Double Bottom Forming?

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 67.41 stars/day
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 20.67 stars/day
  - [akshaykdm40-debug/solana-sniper-bot](https://github.com/akshaykdm40-debug/solana-sniper-bot) — 13.88 stars/day

  **Build ideas:**
  - Copy-trading guardrail bot: open-source program + bot that mirrors KOL wallets but with hard loss caps and sandwich-protection, riding the 55 trading-infrastructure repos at 132.9 stars/day.
  - Perp risk dashboard: real-time liquidation-heat map over Solana perps using public RPC; headlines show perp/DeFi coverage (9 hits) while retail seeks clearer risk tooling.
  - Intent-based DEX aggregator SDK with MEV-protection defaults — the aggregator lane is crowded but the intent/MEV-protection angle is under-served based on repo descriptions sampled.

### 2. Dev Tooling & Infra  —  confidence: Medium  (score 160.4)

- GitHub repos matching: **50**  (top velocity 160.38 stars/day)
- Headline mentions (last fortnight): **0**
- Cross-source confirmation: **1/3**

  Top repos:
  - [Wangdev0/ebti](https://github.com/Wangdev0/ebti) — 67.41 stars/day
  - [sumjainceo/bitcode](https://github.com/sumjainceo/bitcode) — 41.0 stars/day
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 20.67 stars/day

  **Build ideas:**
  - Local-first Solana dev container: one command that ships validator, airdropped test keypair, and explorer UI (rides the 50 tooling repos at 160.38 stars/day).
  - Program-diff explorer: show what changed between two deployed program versions (upgrade authority audit trail) — infra trusts need this as more programs go live.
  - Free hosted RPC status page with per-method latency/limits across public providers; every new dev hits rate limits on day one.

### 3. Wallets & UX  —  confidence: Medium  (score 69.4)

- GitHub repos matching: **20**  (top velocity 61.44 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Ledger Customer Data Exposed Again, This Time Through Bitcoin Wallet Maker’s Reviews Vendor

  Top repos:
  - [sumjainceo/bitcode](https://github.com/sumjainceo/bitcode) — 41.0 stars/day
  - [groupatagde1982/cairnbook](https://github.com/groupatagde1982/cairnbook) — 11.5 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 4.36 stars/day

  **Build ideas:**
  - One-tap embedded wallet for Telegram mini-apps on Solana, targeting the wallet-UX friction visible in 20 new wallet/onboarding repos at 61.44 stars/day.
  - Session-key wallet: a SPL program that issues 24h scoped keys (spend cap, program allowlist) so dapps never touch the main key — direct answer to onboarding drop-off that wallet repos are attacking.
  - Wallet-drain canary service: continuous simulation that alerts users when a signature request would exfiltrate tokens (security headlines: 1 this period — users clearly need guardrails).

### 4. AI Agents on Solana  —  confidence: High  (score 62.5)

- GitHub repos matching: **25**  (top velocity 38.54 stars/day)
- Headline mentions (last fortnight): **3**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Senate Panel Threatens to Compel Nvidia’s Board Chair to Testify Over AI Chip Exports to China
  - Morning Minute: AI Takes Aim at Bitcoin’s Cryptography
  - Anthropic Refuses to Share Full AI Safety Report With UK Lawmakers, Even in Confidence

  Top repos:
  - [blsssdsavip/ai-trading-desk](https://github.com/blsssdsavip/ai-trading-desk) — 20.67 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 7.86 stars/day
  - [setyamickala/airdrop-agent](https://github.com/setyamickala/airdrop-agent) — 4.36 stars/day

  **Build ideas:**
  - Agent-wallet runtime: a Go/Type SDK that gives every AI agent a non-custodial Solana wallet with per-action spend limits and an auditable on-chain action log (rides the 25 new agent repos at 38.54 stars/day).
  - Agent-to-agent escrow program: an Anchor program where two agents lock funds against a task hash and release on verifiable completion — targets the trust gap visible in blsssdsavip/ai-trading-desk-style automation repos.
  - Agent fee rail: x402-style HTTP 402 paywall in Rust/TS that lets any API monetize per-call for AI agents paying in USDC — stablecoin rail already has deep volume/mcap ratio on Solana.

### 5. Meme & Speculation  —  confidence: Medium  (score 60.3)

- GitHub repos matching: **16**  (top velocity 44.35 stars/day)
- Headline mentions (last fortnight): **1**
- Market 7d avg change: **3.96%**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec

  Top repos:
  - [akshaykdm40-debug/solana-sniper-bot](https://github.com/akshaykdm40-debug/solana-sniper-bot) — 13.88 stars/day
  - [mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen](https://github.com/mudhinpc-droid/solana-memecoin-pump-fun-volume-booster-befalen) — 8.75 stars/day
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 7.86 stars/day

  **Build ideas:**
  - Launchpad honesty score: index every pump.fun-style launch by LP lock, mint authority, holder concentration and dev-wallet behavior; surfaces the few credible launches (avg 7d change 3.96%).
  - Anti-sniper launch template: open-source fair-launch program (no-bundle, capped per-wallet buys) that new launchpads can adopt — a counter-position to the sniper-bot repos in the dataset.
  - Meme-velocity dashboard: tracks avg 7d change 3.96% so traders see which launches have real retention vs. pure rotation.

### 6. Security & Threats  —  confidence: High  (score 51.1)

- GitHub repos matching: **14**  (top velocity 11.09 stars/day)
- Headline mentions (last fortnight): **5**
- Cross-source confirmation: **2/3**

  Sample headlines:
  - Hylo offers 10% bounty to recover funds after $9.86M Solana exploit
  - Megaport confirms 5 Latitude.sh servers breached amid crypto theft claims
  - Brazil’s Mercado Bitcoin Reopens Crypto Withdrawals Six Weeks After Hack

  Top repos:
  - [samrasmail681-sys/solana-pump-fun-sniper-bot](https://github.com/samrasmail681-sys/solana-pump-fun-sniper-bot) — 7.86 stars/day
  - [57blocks/ai-security-audit](https://github.com/57blocks/ai-security-audit) — 2.2 stars/day
  - [GuiBibeau/artex-program](https://github.com/GuiBibeau/artex-program) — 0.32 stars/day

  **Build ideas:**
  - Open drainer-signature registry: community-maintained feed of known malicious program IDs + a free API dapps/wallets can query before signing (drainer repos at 11.09 stars/day show industrial-scale scam ops).
  - Pre-sign simulation widget: embeddable, self-hosted tool that runs a tx against a forked state and flags token transfers to unknown owners — targets the phishing/drainer headline cluster (5 hits).
  - Rug-pull early warning for launchpads: on-chain LP-lock + authority-change monitor with public API; pairs with the meme-launchpad narrative instead of fighting it.

### 7. RWA & Tokenization  —  confidence: Medium  (score 16.1)

- GitHub repos matching: **2**  (top velocity 0.12 stars/day)
- Headline mentions (last fortnight): **2**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - ‘Memecoins had to walk’ so tokenized RWAs could run: Solana exec
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization

  Top repos:
  - [FoundationStoneAlgorithms/TokenWork](https://github.com/FoundationStoneAlgorithms/TokenWork) — 0.07 stars/day
  - [Hymetdotfun/hymet](https://github.com/Hymetdotfun/hymet) — 0.05 stars/day

  **Build ideas:**
  - RWA disclosure registry: standard JSON schema + on-chain hash for tokenized asset disclosures; low-current-signal (2 repos, Medium confidence) makes this a land-grab moment.
  - Treasury-bill yield mirror: transparent program mirroring T-bill yields to a SPL token with per-epoch attestation.
  - Commodity tokenization starter kit (warehouse-receipt model) for regional exchanges.

### 8. Payments & Stablecoins  —  confidence: Medium  (score 13.8)

- GitHub repos matching: **11**  (top velocity 5.81 stars/day)
- Headline mentions (last fortnight): **1**
- Cross-source confirmation: **1/3**

  Sample headlines:
  - Japan’s SBI, SMFG launch Solana venture for stablecoins, tokenization

  Top repos:
  - [arnabbhowmik07/Ghost](https://github.com/arnabbhowmik07/Ghost) — 2.36 stars/day
  - [escro-ai/escro.ai](https://github.com/escro-ai/escro.ai) — 1.24 stars/day
  - [Mizd1r/runefi](https://github.com/Mizd1r/runefi) — 1.0 stars/day

  **Build ideas:**
  - Invoice-or implementation: Solana Pay QR + email fallback + automatic USDC settlement for freelancers in emerging markets (stablecoin rails have deep volume/mcap ratio).
  - Subscription billing program: SPL streaming contract with cancel-anytime semantics for SaaS pricing on-chain.
  - Cross-border payroll pilot: batch USDC payouts with memo-based reconciliation; targets remittance-adjacent repos and stablecoin volume signals.
