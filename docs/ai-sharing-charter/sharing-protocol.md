# The Builders Protocol (Working Title)

A Sharing Protocol for AI — a commons that pays for itself.

> Status: Draft v0.1 — protocol-level. No fine technical detail by design.
> Owner: Peter (not the dragon) Jones
> Contributors: open

---

## 0. Purpose

The Protocol exists to solve one problem: **builders and communities are separated by a resource gap that AI can bridge, but only if there is a fair, shared, and verifiable way to route value between them.**

Today the smart are too busy to carry the rest. AI can produce the breadcrumbs. But breadcrumbs without funding produce nothing.

The Protocol's job is to make the following loop possible and self-sustaining:

1. A builder builds something with AI assistance.
2. The build is evaluated in public, continuously.
3. When utility crosses a threshold, the Protocol surfaces interested communities.
4. Payment is distributed on a sharing basis between builder and the AI/Protocol.
5. All of it is recorded in a smart contract and settled through escrow.

The Protocol is not an "Ads version of AI". Larger players will build that. The Protocol is the **counterpart**: an AI version that is accessible, auditable, and shared.

---

## 1. The Builders Charter

Every participant signs the Charter. The Charter is the human-readable source of truth; the contract is its enforcement.

Core commitments:

- **Build in public.** Work, progress, and evaluation are visible by default.
- **Utility over spectacle.** Success is measured by what the work does for someone, not by how it looks.
- **Honest self-report.** Misrepresentation is the only unforgivable offence.
- **Fair share.** Builders keep the majority of value they create.
- **Open settlement.** Every cent in the system is traceable.
- **Graceful exit.** Anyone may leave; commitments already made are honoured first.

Charter amendments require a supermajority of the participant base.

---

## 2. Roles

| Role | Description |
|---|---|
| **Builder** | Creates the software. Submits it for evaluation. Signs the Charter. |
| **Community** | The buyer-side party. May be a DAO, an org, a business, or an informal group with a named signatory. |
| **Evaluator** | Assesses utility. May be a human, an AI agent, or a hybrid panel. |
| **Oracle** | Verifies attestations, triggers escrow release, resolves disputes. |
| **Protocol Treasury** | Holds and allocates the Protocol's share (the 20%, initially). |
| **Steward** | Maintains the Charter, the Protocol, and the dispute process. |

Any participant may hold multiple roles, **except** Builder and Evaluator on the same build (see §4, Anti-gaming).

---

## 3. Identity & Trust

**The reputation problem.** A builder's track record must outlive any single repo, project, or platform account. Reputation is the Protocol's most valuable asset and the hardest to fork.

Required elements:

- **Identity.** Wallet-based identity, optionally linked to a verified legal entity or a verified social/account identity.
- **Builder record.** A portable, cumulative history: shipped, delivered, on-time, disputed, refunded, rated.
- **Community record.** Same, from the buying side: payment reliability, dispute rate, cohort size.
- **Evaluator record.** Calibration history — how closely their assessments agree with delivered outcomes. Evaluators are themselves scored.
- **Attestation chain.** Evaluations are signed and time-stamped, and anchored so they can be cited in later disputes without re-running the evaluation.

**Anti-Sybil.** Cheap fake identities destroy escrow and scoring overnight. Minimum requirements:

- Cost or stake to participate meaningfully (may be non-monetary: contribution, verification, or reputation).
- Reputation decay over time — an old, inactive, unverified identity carries little weight.
- Graph-based heuristics: identities with no meaningful history, or with obviously correlated behaviour, count for less.
- No permissionless ability to trigger large payouts at low cost.

---

## 4. The Utility Evaluation

Utility is the trigger for everything downstream, so it must be **reproducible** and **hard to game**.

**Principles**

- Utility is evaluated **continuously during the build**, not only at the end.
- The rubric is public and versioned.
- The evaluation is attested by one or more independent evaluators, signed and anchored.
- Self-evaluation by the builder does not count toward the threshold.

**What a rubric should measure (draft)**

- **Problem addressed** — is there a real user and a real problem?
- **Working state** — does it function, demonstrably, today?
- **Adoption signal** — are people actually using it?
- **Durability** — will it still work in 30 days? Is it maintainable?
- **Cost to the community** — what does the community give up to adopt this?
- **Reversibility** — how hard is it to walk away?

**Anti-gaming**

- Evaluators cannot be paid by the builder from the Protocol's 20% take on that same build.
- The AI's share is earned by *successful distribution*, not by issuing a favourable score.
- Evaluator panels are drawn from a rotating, reputation-weighted pool; collusion is penalised by score decay across the panel.
- Threshold crossings are recorded with the score history, so retrospective score inflation is visible.

---

## 5. Discovery & Matching

When utility crosses the threshold, the Protocol surfaces candidate communities.

- Matching signals: stated needs, past purchases, declared problem space, size and urgency.
- **Discovery is deliberately the lightest layer.** The value is not in a fancy recommender; it is in verifiable reputation on both sides.
- No pay-to-rank. Sponsored placement is either prohibited or disclosed in a clearly separate channel.
- Community initiates contact; the Protocol introduces, it does not broker.

---

## 6. Settlement

**The model (v0).**

- The buyer (community) pays into **escrow**.
- The Protocol's share: **20%** to the Protocol Treasury, **80%** to the builder.
- The AI's share is earned by *successful distribution*, not by issuing a favourable score.
- **Staged release.** Escrow is released against **actual deliverables**, in an agreed number of stages.
- The number of stages, the roles involved, and the payment per stage are agreed in advance and stored in the contract.
- Currency: ETH, SOL, or another designated currency, with a fiat off-ramp path.

**Required structural pieces**

- **Escrow custody** — who holds it, under what key structure, and who is liable if it fails.
- **Delivery attestation** — a stage is "done" when the oracle confirms the deliverable, not when the builder says so.
- **Dispute and clawback** — if a stage is not delivered, the buyer may withhold or reclaim that stage's payment, and the builder's reputation is annotated.
- **Volatility and FX** — a 20% take in a volatile asset is a risk position. Who bears it: builder, buyer, treasury, or the Protocol? This must be stated, not assumed.
- **Fee and gas policy** — who pays, and what happens when the chain is congested.

**Early-phase reality.** The Protocol is initially operated via proxy-bots. Bots are custodial, and therefore represent the single largest trust surface in the system. This must be:

- stated plainly in the Charter and the Protocol text,
- designed as a **harness**, not the destination — the state machine must be portable to non-custodial execution later,
- limited in scope, value, and number of live contracts during the pilot,
- reversible: the bot layer can be shut down and the state reconstructed from the contract and attestation log.

---

## 7. Legal & Regulatory

- **Is the 20% share + escrow a security or token?** This is the most likely blocker and should be assessed before any capital moves.
- **Escrow and custody** — does the arrangement require a licence in the operating jurisdictions?
- **Tax** — treatment for builder income, Protocol treasury income, and community spend.
- **KYC/AML** — thresholds, exemptions for small peer-to-peer sales, and how this interacts with privacy goals.
- **IP and licensing** — who owns the built software by default? Can evaluation data be reused? Can the builder take the work elsewhere after a build?
- **Consumer protection** — refunds, warranties, and liability for delivered software.
- **Dispute forum** — arbitration, jurisdiction, and whether rulings are enforceable against pseudonymous participants.

The Protocol should be jurisdiction-agnostic by design and rely on participants' local compliance, with a stated baseline (e.g. no use by sanctioned parties) enforced at the Protocol layer.

---

## 8. Governance

- **Threshold setting.** The utility threshold is a live parameter, owned by the participant base, adjusted as markets evolve.
- **Protocol versions.** Versioned, with migration paths for in-flight builds. Builds are bound to the version active at their start.
- **Sunset clauses.** Both for individual mechanisms (e.g. the current 80/20 split) and for the Protocol itself. The mechanism's expiry date is visible *before* anyone commits funds, and expiry triggers a defined outcome (grandfathering, migration, or clawback) rather than an open-ended continuation.
- **Stewardship.** Who maintains the code, the Charter, and the dispute process. Ideally a rotating steward set rather than a single keyholder.
- **Treasury policy.** How the Protocol's 20% is spent: grants, bounties for builders, infrastructure, or returned to participants.

---

## 9. Failure Modes

The Protocol must state how it fails, not only how it succeeds:

| Failure | Handling |
|---|---|
| Builder abandons mid-build | Stage payments withheld; escrow partially released for delivered stages; reputation annotated |
| Community stalls or defaults | Escrow retained; builder's delivery marked complete or disputed per attestation |
| Evaluator collusion | Panel-level score decay; reputational penalty across the pool |
| Score inflation after the fact | Full score history published; retrospective changes visible |
| Protocol Treasury capture | Treasury spending subject to published, time-locked multi-sig |
| Proxy-bot failure or compromise | State reconstructed from contract + attestation log; pilot scope limited to limit blast radius |
| Sunk-value community | No pre-commitment without a staged escrow; deposits are per-stage |
| Regulatory shift | Sunset clauses and jurisdictional hedging |

---

## 10. Sequence

**Phase 0 — Foundation (get the bones right)**
- Finalise the Builders Charter v1
- Publish the utility rubric v1
- Define roles, attestation format, and the trust/anti-sybil rules
- Legal read on the 20/20 escrow structure

**Phase 1 — Paper protocol**
- Full simulation of the loop with no money: builder, evaluation, threshold, matching, staged settlement — all as a spreadsheet/whiteboard exercise
- Publish the state machine and the contract schema
- Open community review

**Phase 2 — Pilot on proxy-bots**
- Live but small: capped number of builds, capped value per build, real crypto settlement
- Escrow, staged release, reputation recording, dispute process all exercised for real
- Collect failures — this phase exists to find them

**Phase 3 — Testnet**
- Deploy the smart contract to a testnet; reproduce the pilot's transactions
- Validate the contract against adversarial cases (stale attestation, partial delivery, split escrow)

**Phase 4 — Mainnet launch**
- Audit, bounded authority, staged rollout
- Tooling and documentation for third-party builders and communities

**Phase 5 — Scale and federate**
- Governance decentralisation, treasury policy, threshold tuning at scale
- Portability of reputation and records across Protocol instances

---

## 11. Roadmap — Fastest Path to Getting Off the Ground

Ranked by criticality for a working first version:

1. **Builders Charter v1** — 1 week. Everything derives from it.
2. **Utility rubric v1 + attestation format** — 1–2 weeks, parallel.
3. **Role and trust definitions** — 1 week.
4. **Legal read on escrow + revenue share** — 2–4 weeks, start immediately; longest lead time.
5. **State machine + contract schema (paper)** — 2 weeks.
6. **Paper protocol run** — 2 weeks. No money. Find the flow flaws.
7. **Proxy-bot implementation** — 3–4 weeks, scoped to Phase 2 only.
8. **Pilot: 5–10 builds, capped value** — 4–8 weeks.
9. **Testnet contract deployment** — 2 weeks, after pilot lessons.
10. **Mainnet + audit** — dependent on legal sign-off.

**Critical path:** legal read (item 4) → pilot design → mainnet. Everything else can proceed in parallel with it.

**Explicitly deferred:** matching sophistication, mobile interfaces, broad fiat on-ramps, DAO treasuries, and anything requiring regulatory permission that can wait until after the first 10 successful settlements.

---

## 12. Open Questions

- What exactly does the 20% buy the builder? Access to better models, evaluation, distribution — or is it simply a payment to the Protocol?
- Who is the Protocol's counterparty when a community is informal rather than a legal entity?
- Does the Protocol decide the threshold, or does the market?
- Is the escrow custodial by necessity, and if so, who is licensed to hold it?
- Does the reputation layer succeed commercially, or does it need to be subsidised to bootstrap?
- Is the protocol's own incentive aligned with the community's, or does the 20% incentivise chasing volume over fit?
