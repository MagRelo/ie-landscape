# Competitors index

| Name | Segment | Multilevel? | On-chain payout? | Public traction | File |
|---|---|---|---|---|---|
| Impact.com | Web2 affiliate SaaS | No | No | FY to Jan 2027 guidance: >$345M ARR, ~$150B partner-referred GMV, >$6.5B partner payouts (press release, 2026-12-09) | [web2](web2-affiliate-referral-saas.md) |
| PartnerStack | Web2 affiliate SaaS | No | No | raise/acquisition (unverified) | [web2](web2-affiliate-referral-saas.md) |
| Rewardful / FirstPromoter / ReferralCandy / Tolt | Web2 referral tools | Some 2-tier | No | n/a | [web2](web2-affiliate-referral-saas.md) |
| Layer3 | Crypto quests | No | Yes (rewards) | $16.6M 2024 revenue (Alea) | [quests](crypto-quest-platforms.md) |
| Galxe (winding down: campaigns end 2026-12-05, claims close 2026-12-15) | Crypto quests | No | Yes (rewards) | 36M users lifetime (self-reported); Quest/ID/Passport shutting down, announced 2026-11-09 | [quests](crypto-quest-platforms.md) |
| Fuul | On-chain referral infra | Yes (R1–R4) | Yes | $2M+ paid (site, unverified) | [infra](onchain-referral-infra.md) |
| Orderly multilevel affiliate | On-chain referral infra (perp DEX) | Yes (≤15, differential rates) | Per-trade from builder fees | none public | [infra](onchain-referral-infra.md) |
| ShareMint | On-chain referral infra | No | Yes | (unverified) | [infra](onchain-referral-infra.md) |
| Attrace | On-chain referral infra | (unverified) | Yes | n/a | [infra](onchain-referral-infra.md) |
| ThunderCore referral-solidity | Library | Yes (3) | Yes (native) | OSS | [infra](onchain-referral-infra.md) |
| BULK referral + invite slots | On-chain referral infra (perp DEX) | Yes (2: 10% / 1%) | Weekly USDC | $1.668B cumulative perp volume, $7.11M TVL (DefiLlama, 2026-11-02) | [infra](onchain-referral-infra.md) |
| Deferral | Academic implementation | Yes (equal split) | Yes (custodial) | research | [infra](onchain-referral-infra.md) |
| Split402 | Agent / x402 | No | Deferred batches | n/a | [agent](agent-x402-attribution.md) |
| IETF AREF (draft-stone-aref-00) | Agent spec | Yes (any depth) | Escrow-based | draft -00 | [agent](agent-x402-attribution.md) |
| x402 builder codes / ERC-8021 | Attribution tagging | n/a | n/a | PR #3666 merged 2026-10-06 | [agent](agent-x402-attribution.md) |
| x402-mesh (StartupHub.ai) | Agent / x402 | No (one hop, vendor→vendor) | Atomic 2-way splitter on Base (no deployed address published) | 7 stars; npm 9 downloads/month | [agent](agent-x402-attribution.md) |
| x402 multi-payee splits | Agent payment splits | No (flat, ≤8 extra legs; EVM `split` proposal: 1 fee leg) | Yes (atomic; SVM SDK merged 2026-11-24, unreleased) | spec merged 2026-10-26; no usage numbers | [agent](agent-x402-attribution.md) |
| x402 `clearing` scheme | Agent payment rail (off-chain netting, Base) | No (seller + operator fee only) | Netted closes only; no per-payment tx | spec + TS merged 2026-12-12; package unreleased | [agent](agent-x402-attribution.md) |
| Omnibook affiliate pilot | Recent signal (agent-native options exchange) | Yes (3: 30/10/5 at top tier; rate set by referrer's own 30-day volume) | No (reviewed daily credit to in-app balance) | none verified (self-reported 31K+ signups; live since 2026-12-09) | [signals](recent-signals.md) |
| RISEx Referral V2 | Recent signal (perp DEX) | No (direct only; 4–15% by 30-day referred volume) | Weekly claim to platform balance | none public (live 2026-11-12) | [signals](recent-signals.md) |
| Binance Sub-Affiliate | Recent signal (CEX) | Yes (≤7 levels, ≤50 per team, differential rates) | No (Binance pays directly) | none public (launched 2026-11-09) | [signals](recent-signals.md) |
| edgeX referral upgrade | Recent signal | No (3 rate tiers) | Daily claim | n/a | [signals](recent-signals.md) |
| Engy (SN53) | Recent signal | No | USDC or credits | n/a | [signals](recent-signals.md) |
| Pump.fun Callout Rewards | Recent signal | No | Yes (USDC daily) | ~$15M budget | [signals](recent-signals.md) |
| SayGM | Recent signal | No | Yes (alpha) | n/a | [signals](recent-signals.md) |
| Xyper Points | Recent signal | Recruit-a-team tier | Points → token | n/a | [signals](recent-signals.md) |
| Clicks | Recent signal | No | n/a | 0 stars | [signals](recent-signals.md) |
| Proof of Humanity | Vouching / invite accountability | n/a (vouches) | n/a | live mainnet | [vouching](vouching-invite-accountability.md) |
| Ethos Network | Vouching / invite accountability | Invite bond | Slash on misplaced endorsement | (unverified) | [vouching](vouching-invite-accountability.md) |
| Lobsters | Vouching / invite accountability | Invite tree | Off-chain mod actions | long-running | [vouching](vouching-invite-accountability.md) |
| Idena | Vouching / invite accountability | Invitation rewards | Rewards withheld | live | [vouching](vouching-invite-accountability.md) |
| Polkadot / EigenLayer | Vouching / invite accountability (delegator slash) | n/a | Pro-rata stake slash | production | [vouching](vouching-invite-accountability.md) |

**referralTree for comparison:** multilevel (≤10, ≈0.6 decay), on-chain atomic payout via oracle-signed `rewardRoots`, live in Play the Cut (product metrics reset to 0 on 2026-10-19: $0 paid, 0 settlements).

Each entry covers: what it is, mechanism, traction (public numbers with sources only) and how it differs from referralTree. The vouching segment is design reference (sponsor liability), not a payout competitor. To add one, use the template in [CONTRIBUTING.md](../CONTRIBUTING.md).
