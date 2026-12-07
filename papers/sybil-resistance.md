# Sybil resistance

Fake identities are the central attack on any per-identity reward. This literature says what's impossible without a trusted authority and how far graph structure can get you.

**Category takeaway:** without some identity authority Sybils can't be prevented (Douceur); graph-based defenses bound the damage *per attack edge* if the honest region is fast-mixing, but they're really community detection and degrade on real graphs with tight communities (Viswanath et al.). For referralTree the "attack edge" is an oracle-approved registration, which is why oracle policy is the real defense.

---

### The Sybil Attack
- **Citation:** J. R. Douceur. *The Sybil Attack.* Peer-to-Peer Systems (IPTPS 2002), LNCS 2429, Springer, 2002.
- **Link:** <https://doi.org/10.1007/3-540-45748-8_24> (verified via Crossref)
- **Summary:** Shows that in a distributed system without a logically centralized identity authority, a single entity can always present multiple identities, and that resource-testing defenses only work under unrealistic assumptions. Coined "Sybil attack".
- **Implication for referralTree:** Justifies the oracle-gated `register`: some authority must vouch for identities. Be explicit that referralTree's Sybil resistance is exactly as good as each group's oracle policy.

### SybilGuard: Defending Against Sybil Attacks via Social Networks
- **Citation:** H. Yu, M. Kaminsky, P. B. Gibbons, A. Flaxman. *SybilGuard.* ACM SIGCOMM 2006 (CCR 36(4)); extended in IEEE/ACM Trans. Networking 16(3), 2008.
- **Links:** <https://doi.org/10.1145/1151659.1159945>; <https://doi.org/10.1109/tnet.2008.923723> (both verified via Crossref)
- **Summary:** Uses the fact that Sybils connect to honest users through relatively few "attack edges". Random routes in the social graph let honest nodes accept others while bounding accepted Sybils to about O(√n log n) per attack edge.
- **Implication for referralTree:** Map the idea directly: a farm's sub-tree hangs off honest nodes through a few edges. Sparse-cut regions are a key graph-health signal.

### SybilLimit: A Near-Optimal Social Network Defense against Sybil Attacks
- **Citation:** H. Yu, P. B. Gibbons, M. Kaminsky, F. Xiao. *SybilLimit.* IEEE Symposium on Security and Privacy 2008; IEEE/ACM ToN 18(3), 2010.
- **Links:** <https://doi.org/10.1109/sp.2008.13>; <https://doi.org/10.1109/tnet.2009.2034047> (both verified via Crossref)
- **Summary:** Improves SybilGuard's bound to O(log n) accepted Sybils per attack edge, near-optimal for this class, using multiple short random routes; validates fast-mixing assumptions on real social graphs.
- **Implication for referralTree:** Sets the realistic ceiling for purely structural detection; extra signals (timing, funding sources) are needed for better.

### SybilInfer: Detecting Sybil Nodes using Social Networks
- **Citation:** G. Danezis, P. Mittal. *SybilInfer.* Network and Distributed System Security Symposium (NDSS) 2009.
- **Link:** <https://www.ndss-symposium.org/ndss2009/sybillnfer-detecting-sybil-nodes-using-social-networks/> (paper page; verified). PDF <https://www.princeton.edu/~pmittal/publications/sybilinfer-ndss09.pdf>
- **Summary:** Bayesian inference over a probabilistic model of honest social graphs (fast-mixing random walks) to label nodes honest or Sybil, with a probability on each label. Reports better accuracy than SybilGuard/SybilLimit.
- **Implication for referralTree:** Probabilistic labels fit a "flag / down-weight / skiplist" ladder better than binary verdicts; graph health scores should carry confidence.

### Aiding the Detection of Fake Accounts in Large Scale Social Online Services (SybilRank)
- **Citation:** Q. Cao, M. Sirivianos, X. Yang, T. Pregueiro. 9th USENIX NSDI '12, 2012, pp. 197–210.
- **Link:** <https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/cao> (verified)
- **Summary:** Ranks users by the landing probability of short, early-terminated random walks from trusted seeds (power iteration, O(n log n)). Deployed at Tuenti: about 90% of the 200K lowest-ranked accounts warranted suspension versus about 5% for the user-report process.
- **Implication for referralTree:** The most deployable algorithm here: seed trust from known-good addresses (e.g., settled, long-lived users), rank the rest, feed low ranks to skiplist review.

### An Analysis of Social Network-Based Sybil Defenses
- **Citation:** B. Viswanath, A. Post, K. P. Gummadi, A. Mislove. ACM SIGCOMM 2010.
- **Link:** <https://doi.org/10.1145/1851182.1851226> (verified via Crossref)
- **Summary:** Shows the leading social-graph Sybil defenses all effectively rank nodes by how well they connect to a trusted node's local community, i.e., they're community detection. Consequence: they mislabel honest users outside the trusted community, and are vulnerable when Sybils embed near the seed.
- **Implication for referralTree:** Referral trees are full of legitimate tight communities (a contest league, a Discord). Don't auto-skiplist on structure alone; combine with timing and economic signals and keep a human/oracle confirm step.

## Recent (2026): Sybil cost bounds for payment and reward systems

### AgentValve: Sybil-Resilient Payment Authorization for Permissionless AI Markets
- **Citation:** J. Zhang, Z. Luo, A. Kate. *AgentValve: Sybil-Resilient Payment Authorization for Permissionless AI Markets.* arXiv:2610.12948 (v1, 9 Oct 2026).
- **Link:** <https://arxiv.org/abs/2610.12948> (verified on arXiv)
- **Summary:** Models reputation as finite *capacity* on a directed trust graph and authorizes an agent payment only along trust paths with enough spare capacity; a smart contract atomically reserves that capacity per admitted payment. An honest agent's loss is bounded by the capacity it extends into the adversarial region, so minting identities inside that region can't raise the bound. Payment-backed capacity creation plus a bounded route length stop attackers from draining honest capacity for free. Prototype on six months of Ethereum data: exposure stays bounded with up to 10,000 synthetic Sybils; witness-commit cuts admission cost by up to 40.8% vs baselines; ~$0.04–$0.21 per common payment (authors' figures).
- **Implication for referralTree:** A concrete on-chain version of "a sponsor's liability is capped by what they extended": give each referrer a finite vouching capacity that their sub-tree's payouts draw on, and a farm hanging under them can only ever cost what that edge holds. Bounded route length is the same lever as the depth-10 cap, here with a security proof attached.

### NFT-Based Reward Mechanisms: Sybil Farming, Vesting, and Stochastic Verification
- **Citation:** M. A. Javarone, S. Leonardos, C. Ventre. *NFT-Based Reward Mechanisms: Sybil Farming, Vesting, and Stochastic Verification.* arXiv:2609.13064 (v1, 11 Sep 2026; v2, 4 Dec 2026). Accepted in *Frontiers in Blockchain* 9:1998436 (received 14 Sep 2026, accepted 13 Nov 2026), doi:10.3389/fbloc.2026.1998436.
- **Link:** <https://arxiv.org/abs/2609.13064> (verified on arXiv); journal page <https://www.frontiersin.org/journals/blockchain/articles/10.3389/fbloc.2026.1998436/abstract> (verified 2026-12-07; the DOI did not yet resolve at doi.org or Crossref that day)
- **Summary:** A farmer runs many linked identities that submit fraudulent reward claims subject to vesting; the issuer randomly audits during vesting, and when one identity is caught the whole cluster is forfeited and a penalty paid. Rewards grow linearly in identities while the chance of escaping detection falls geometrically. **v2 sharpens the result:** farming is deterred *exactly* when a single identity is unprofitable, giving a closed-form deterrence frontier that is less demanding than v1's sufficient condition and equal to the threshold of an unlinked model where each detected account pays the penalty. So linkage caps how big a profitable farm can get but does not move the deterrence threshold. When small audit capacity is nearly free, vesting alone is not optimal, and v2 shows this depends on the shape of the audit-cost function near zero.
- **Implication for referralTree:** Size the claw-back ladder (vesting window, audit rate, bond) so that *one* fake node is unprofitable on its own; that alone deters farms. Forfeiting the whole linked sub-tree is still worth doing because it limits how large a farm that slips through can grow, but it is a damage cap, not the deterrent. (Earlier wording here treated cluster forfeiture as the main lever; corrected 2026-12-07.) Ventre co-authored earlier MLM-mechanism work, so this sits close to the incentive-tree literature.

### Tempting the Agent: The Economics of Reputation without Persistent Identity in AI Agent Markets
- **Citation:** F. Gatta, M. Naviglio, F. Tarantelli. *Tempting the Agent: The Economics of Reputation without Persistent Identity in AI Agent Markets.* arXiv:2609.02992 (v1, 2 Sep 2026; v2, 21 Oct 2026).
- **Link:** <https://arxiv.org/abs/2609.02992> (verified on arXiv)
- **Summary:** Dynamic model in which reputation is capital that attracts future demand; at each point an agent chooses to stay honest, invest in quality, or take a one-shot deviation that cashes out its reputation and restarts under a penalized new identity. Derives how the temptation to deviate depends on identity-reset cost, reputation persistence, demand sensitivity and enforcement design, with comparative statics on optimal quality. Names ERC-8004, ERC-8183 and x402 as the motivating on-chain agent setting.
- **Implication for referralTree:** A skip-list or slash only disciplines a referrer if coming back under a fresh code is expensive. Capping children per code and going effectively invite-only raises exactly that reset cost (a new identity needs a new invite from someone willing to be accountable for it), so the cap and the accountability ladder should be designed together.

### Sybil-Proofness of Generalized Adaptive Clinching and Implications for Blockchain Mechanism Design
- **Citation:** C. Zhang, Y. Li, E. Shi, M. Zhang, L. Xia, Q. Han. *Sybil-Proofness of Generalized Adaptive Clinching and Implications for Blockchain Mechanism Design.* arXiv:2610.36629 (v1, 27 Oct 2026).
- **Link:** <https://arxiv.org/abs/2610.36629> (verified on arXiv)
- **Summary:** Proves that a generalized adaptive clinching auction (Dobzinski–Lavi–Nisan) is Sybil-robust incentive compatible: a bidder gains nothing by splitting into any finite number of identities with arbitrary value reports, *provided* the identities' aggregate reported budget can't exceed the bidder's enforceable true budget. Applies this to a two-sided AMM mechanism. A companion paper by the same group, arXiv:2610.36635 (v1, 27 Oct 2026), shows that combining Sybil identities with budget over-reporting and value misreporting makes incentive compatibility plus weak efficiency impossible for deterministic anonymous batch AMMs, and that dropping any one of the three restores feasibility.
- **Implication for referralTree:** Another result where Sybil-proofness comes from a conserved, enforceable resource, not from identity checks. For referralTree the analog is making the thing Sybils split (invite slots, a per-code child cap, a bonded stake) conserved across identities; splitting a code's children across fake sub-codes then buys nothing.

### Anduin: A Sybil-Resistant Agentic Marketplace Reputation System
- **Citation:** R. Ramji, P. Vander Vos, Z. Zeng, D. V. Le (Circle Research). *Anduin: A Sybil-Resistant Agentic Marketplace Reputation System.* arXiv:2611.05586 (v1, 3 Nov 2026).
- **Link:** <https://arxiv.org/abs/2611.05586> (verified on arXiv)
- **Summary:** Builds a bipartite buyer–provider graph from a 157-day x402 settlement dataset (66,073,201 payments across 16 blockchains, Mar 23–Aug 26, 2026; 162,882 buyers, 50,390 providers; $6.1M volume, median payment $0.01) and rates a candidate provider by routing flow from providers the buyer already pays. Three flow ratings (max-flow and two relaxed variants) come with expenditure lower bounds for Sybil attackers: since every path starts at the buyer's own settled payments, fake nodes add nothing unless the attacker routes real money into that neighborhood. Against simulated adversaries over 813 buyers, manipulation costs 20% of those buyers' total spend and is ~23x harder than collaborative filtering (authors' figures). Cold start is not solved: new buyers still need curated allow-lists.
- **Implication for referralTree:** The graph health score should be personalized and payment-anchored: seed trust from settled, paid outcomes and measure a sub-tree by how much real settled value flows into it from already-trusted nodes, not by registrations or edge counts. Since a referral edge costs nothing to fake but a settled payment does, the payment record is the thing to score. It also gives a published, real x402 usage baseline (see [agent-x402-attribution](../competitors/agent-x402-attribution.md)).

### Beyond Identity Creation: Bilinear Sybil Cost in Identities and Time
- **Citation:** H. Maleki, N. Sainz, J. Legarda, I. Santos-Grueiro. *Beyond Identity Creation: Bilinear Sybil Cost in Identities and Time.* arXiv:2611.06268 (v1, 4 Nov 2026; submitted to IEEE TIFS).
- **Link:** <https://arxiv.org/abs/2611.06268> (verified on arXiv)
- **Summary:** Argues Sybil defenses should price *keeping* identities active, not just creating them: a defense has bilinear Sybil cost with ratio A if keeping s identities active for T periods costs at least sT/A honest units. Gives four sufficient conditions (identity binding, freshness, a shared deadline, sequential non-batchable work), proves none follows from the other three, and shows a verifiable delay function on an identity-bound input meets all four without payments (A of 2–8 for CPUs, ~28 for a hypothetical ASIC, vs 10^3–10^7 for hash puzzles; authors' figures).
- **Implication for referralTree:** A one-time oracle-approved `register` is a creation cost only; a farm that sits idle in the tree and wakes up to collect `rewardRoots` pays nothing to stay there. Pair the per-code child cap with a per-period "still active" requirement (a fresh settled outcome or a renewed vouch) so that holding s nodes for T periods costs on the order of s·T, which is the cost a dormant depth-10 chain currently avoids.

### Braid: Sybil-Resistant Decentralized Identity with Trustless Key Recovery and Non-Transferable Anonymous Credentials
- **Citation:** R. Song, T. Zheng, S. Gao, G. Li, X. Liu, B. Xiao. *Braid: Sybil-Resistant Decentralized Identity with Trustless Key Recovery and Non-Transferable Anonymous Credentials.* CCS '26 (ACM SIGSAC Conference on Computer and Communications Security, The Hague, Nov 15–19, 2026), pp. 3014–3028; published 14 Nov 2026.
- **Link:** <https://doi.org/10.1145/3830454.3832631> (verified via Crossref)
- **Summary:** A decentralized-identity system that creates on-chain bindings between identifiers and gradually merges identifiers belonging to the same holder into one "associated identifier"; because every identifier in an association is presumed to be one person, fraud by any of them is attributable, and the association grows with interactions, so Sybil resistance is progressive rather than a one-time check. The same association structure lets a holder recover a lost or partly compromised key by proving knowledge of it, and identifier–key bindings plus ownership proofs make credentials non-transferable while presentation stays zero-knowledge. The authors contrast it with schemes that give only campaign-scoped Sybil protection; association and presentation take 2.41 s and 3.31 s on consumer devices (authors' figures).
- **Implication for referralTree:** Sybil protection that only lives inside one `groupId` (or one airdrop campaign) is the weak, campaign-scoped kind; the stronger pattern is linking the keys one holder controls (agent key, Kernel wallet, delegate keys) into one accountable identity that carries across groups, so a skiplist or penalty on one key reaches the others. Worth keeping in mind for the agent-first register flow, where one person can mint many keys cheaply.

### Identity Amortization: Shared Resources and the Cost of Sybil Attacks
- **Citation:** H. Maleki, N. Sainz, J. Legarda, I. Santos-Grueiro. *Identity Amortization: Shared Resources and the Cost of Sybil Attacks.* arXiv:2610.32685 (v1, 23 Oct 2026; cs.CR). Backfilled 2026-11-23; same group as the bilinear-cost paper above and *Sustained Participation as a Security Resource: The Bounded Participation Channel* (arXiv:2609.35300, v1 28 Sep 2026).
- **Link:** <https://arxiv.org/abs/2610.32685> (verified on arXiv)
- **Summary:** Sybil defenses usually price each identity by requiring one resource (a phone number, an address, a deposit). When one resource can back several identities, the attacker's cost per identity drops; the paper calls this identity amortization, gives exact tests for when it occurs, where it starts and how large the error is, and shows a sharing cap below the onset removes it. On published phone-verification prices, per-account cost estimates overstate the real provisioning cost 1.6–4.3x; Tor's raised per-address relay limit cut modeled attack cost by 8–72% (authors' figures).
- **Implication for referralTree:** Whatever the oracle checks at `register` (phone, email, wallet age, a stake) is a shareable resource; budget the per-node Sybil cost at the price divided by how many accounts one resource can back, and cap reuse explicitly (one verified resource → one node per `groupId`), otherwise the per-code child cap overstates what a farm pays.

### Manipulation-resistant reputation for peer-to-peer scientific publishing: a combination-therapy approach
- **Citation:** F. Prost. *Manipulation-resistant reputation for peer-to-peer scientific publishing: a combination-therapy approach.* arXiv:2611.27625 (v1, 20 Nov 2026; cs.CR).
- **Link:** <https://arxiv.org/abs/2611.27625> (verified on arXiv)
- **Summary:** In open networks with cheap identities, describe each gaming action by its effect on every reputation signal, then aggregate signals by their **minimum**. In a global linear model, either some mix of gaming actions raises every signal by more than it costs, or the net gain from gaming is bounded by how unbalanced the attacker's honest profile is; locally, gaming gives no first-order gain exactly when the weighting sits on the attacker's weakest signals. Simulations on synthetic data show fake-identity networks, collusion rings and floods of generated papers lose rank beyond small intensities, at the cost of a weaker rank–quality correlation for honest accounts; recomputing 100,000 identities takes 1.0–1.6 s (author's figures). The protocol (MagMell) is specified but not implemented.
- **Implication for referralTree:** For the graph health score, combine signals (settled value, branching, retention, payout-by-generation) with a min or weakest-link rule instead of a weighted sum, so a farm can't make up for one cheap-to-fake signal by inflating another; expect and disclose some loss of ranking accuracy for honest sub-trees.
