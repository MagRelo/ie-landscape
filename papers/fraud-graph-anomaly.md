# Fraud and graph anomaly detection

Detecting coordinated fake behavior from structure and timing in large graphs. These supply the concrete signals for the graph health service.

**Category takeaway:** coordinated fraud shows up as **dense blocks** (FRAUDAR), **lockstep timing** (CopyCatch, SynchroTrap) and **unusual local subgraph counts** (motifs). Referral farms produce all three.

---

### CopyCatch: Stopping Group Attacks by Spotting Lockstep Behavior in Social Networks
- **Citation:** A. Beutel, W. Xu, V. Guruswami, C. Palow, C. Faloutsos. Proc. 22nd International World Wide Web Conference (WWW '13), 2013.
- **Link:** <https://doi.org/10.1145/2488388.2488400> (verified via Crossref)
- **Summary:** Detects groups of users who act on the same set of objects (Facebook Page likes) within the same narrow time window, i.e., lockstep behavior. Formulates it as finding near-bipartite-cores in a time-annotated graph and deployed it at Facebook.
- **Implication for referralTree:** Registration and settlement timestamps are public. Flag bursts where many new nodes register under related referrers in the same window; that's the "lockstep timing" shape in graph-topologies.

### FRAUDAR: Bounding Graph Fraud in the Face of Camouflage
- **Citation:** B. Hooi, H. A. Song, A. Beutel, N. Shah, K. Shin, C. Faloutsos. Proc. 22nd ACM SIGKDD (KDD '16), 2016.
- **Link:** <https://doi.org/10.1145/2939672.2939747> (verified via Crossref)
- **Summary:** Finds dense subgraphs (e.g., fake followers/reviews) with a greedy algorithm and a density metric that downweights popular objects, giving provable bounds on how much fraud can hide even when fraudsters add camouflage edges to legitimate targets.
- **Implication for referralTree:** Camouflage maps to farms that also refer a few real users. A FRAUDAR-style density score over (referrer, referee, settlement) is robust to that.

### Uncovering Large Groups of Active Malicious Accounts in Online Social Networks (SynchroTrap)
- **Citation:** Q. Cao, X. Yang, J. Yu, C. Palow. Proc. ACM CCS 2014.
- **Link:** <https://doi.org/10.1145/2660267.2660269> (verified via Crossref)
- **Summary:** Clusters accounts by similarity of their timestamped actions, since malicious accounts controlled together act in loosely synchronized ways. Scalable implementation deployed at Facebook and Instagram.
- **Implication for referralTree:** Use action-similarity across wallets (registration times, settlement triggers, funding sources) to catch farms that avoid structural tells.

### Beyond Payment Checks: A Security Analysis of Fund Recovery in x402
- **Citation:** Jianyi Zhang, Jinxu Shi. *Beyond Payment Checks: A Security Analysis of Fund Recovery in x402.* arXiv:2612.17937 (v1, 11 Dec 2026 UTC), 2026.
- **Link:** <https://arxiv.org/abs/2612.17937> (verified on arXiv: title, authors, v1 date via the arXiv API, 2026-12-14)
- **Summary:** x402's guarantees end at settlement. Refunds, returns of unused balance and merchant settlements rely on add-on recovery mechanisms. The authors model each recovery obligation by amount, beneficiary and funding source, and test 28 implementation and service paths across nine mechanism families (docs, source code, paired adverse/control runs, and paid calls to live x402 services). They find four ways in which payment checks pass while recovery fails or can't be verified. (i) Beneficiary binding: a valid refund signature pays whoever submits it. (ii) Reserve protection: whole-claim refunds leave a buyer unpaid after a withdrawal, even when the shortfall is smaller than the claim. (iii) Path preservation: refunds stay stuck on a failing plugin, or a Solana program sweeps an unspent deposit to the treasury once the payer's token account is closed. (iv) Attribution: status/API responses misreport fund movement, and a finalized live transfer can't be tied to the refund it was supposed to pay. Fixes: recipient-bound claims, surplus-only withdrawals, and recreating accounts before distribution.
- **Implication for referralTree:** if a referralTree payout rides as an x402 split leg, any refund happens *after* the referral leg has been paid, so the claw-back path is ours to get right. Bind every claw-back or correction to a named recipient, let the pool withdraw only true surplus above outstanding refund liabilities, and log each payout and reversal with an identifier that links it to the original settlement. Then "who was paid back, from what" can be proved, not just asserted. This pairs with Rashid & Rath (refund double-dip) on the timing side.

### Network Motifs: Simple Building Blocks of Complex Networks
- **Citation:** R. Milo, S. Shen-Orr, S. Itzkovitz, N. Kashtan, D. Chklovskii, U. Alon. Science 298(5594), 2002, pp. 824–827.
- **Link:** <https://doi.org/10.1126/science.298.5594.824> (verified via Crossref)
- **Summary:** Defines network motifs, small subgraph patterns that occur far more often than in randomized networks with the same degree sequence, and shows different network types have characteristic motif profiles.
- **Implication for referralTree:** Gives a principled baseline for "unusual shape": compare a group's motif counts (stars, paths, brooms) against degree-preserving random trees, rather than hand-tuned thresholds.

### Refunded but Rewarded: The Double Dip Attack on Cashback Reward Engines
- **Citation:** S. M. Z. U. Rashid, S. Rath. *Refunded but Rewarded: The Double Dip Attack on Cashback Reward Engines.* Computers & Security 171:105129, Dec 2026 (arXiv:2604.16427, v1 5 Apr 2026).
- **Link:** <https://doi.org/10.1016/j.cose.2026.105129> (verified via Crossref: title, authors, vol. 171, article 105129, Dec 2026 issue); abstract read on <https://arxiv.org/abs/2604.16427> (verified on arXiv). Backfill: online since Aug 2026, first seen in the December issue.
- **Summary:** Tests how reward engines handle refunds, using small experiments on six card and wallet accounts the authors hold. One debit cashback program never reverses rewards on refunds (deterministic "double dip"); one card lets rewards be redeemed before the merchant return window closes; one claws back at statement close but makes rewards redeemable at settlement, leaving a window to extract value; three enforce indefinite negative balances with proportional clawback. Formalizes reward engines as state machines with two invariants (Reward Integrity, Refund–Reward Consistency) and gives defensive pseudo-algorithms; the main flaw was reported via bug bounty.
- **Implication for referralTree:** Not graph fraud but the same settlement-timing hole a referral payout has: an upline reward that becomes withdrawable before the refund/chargeback window closes can be double-dipped. Keep rewards non-withdrawable until the underlying sale is past its reversal window (the bond/vesting period), and allow negative balances so a later refund claws back proportionally along the whole path.

