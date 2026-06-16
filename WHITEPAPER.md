# Zitchain — Technical Whitepaper
## Zitcoin (ZTC) and the Zitchain Architecture

*A transparent, energy-efficient digital currency with adaptive supply and sovereign community governance.*

> **Document status.** Working draft — alive and evolving. This document is the source of truth for the whitepaper and for zitchain.com. One editorial rule runs through everything: **no absolute claims**. Where trust exists, it is named, bounded, and declared (see §13, *Threat Model*). Where something remains unsolved, it is written as an open front (§14) — not hidden. Zitchain does not describe itself as "unbreakable." It describes what it resists, under what assumptions, and what still needs work.

---

### Table of Contents

1. Executive Summary
2. Motivation and Diagnosis
3. Design Principle
4. Architecture Overview
5. The Central Authority (federated sequencer)
6. Governance: the bicameral Central Authority with sortition
7. Data Layer: the replicated, verifiable ledger
8. Verifiable Randomness: the beacon
9. Consensus, Ordering, and Commit
10. Participants and Economic Security
11. Monetary Policy: the Master Algorithm
12. Full Transaction Lifecycle (example)
13. Trust Model and Threat Analysis
14. Open Fronts
15. Positioning
16. Glossary

---

## 1. Executive Summary

**Zitcoin (ZTC)** is a digital currency built on the **Zitchain** architecture. It starts from a simple diagnosis: Bitcoin proved that a global network can reach agreement without a boss — but it pays a high price for that. Colossal energy waste. A finite supply that creates artificial scarcity. A reward model that becomes unsustainable as the network grows. On the other side, traditional fiat money suffers from inflation and from power concentrating in the hands of those who already have it.

Zitchain looks for an honest middle path: the **efficiency and adaptability** that Bitcoin lacks, without falling into the **opacity and capture** of the fiat system. It rests on four ideas:

- **A thin, federated coordination layer** — the Central Authority — that records and orders transactions transparently, without owning the network or being able to act alone.
- **A transaction ledger replicated and verifiable by any participant**, so that data integrity depends on nobody's honesty.
- **Useful work instead of brute force**: the network does not burn energy solving useless puzzles — it spends it only on ordering and validating real transactions.
- **Sovereign community governance**: the heaviest decisions belong, in the end, to the whole network — not to the biggest players, not to the founders.

The intended result is a currency usable by people, institutions, and governments: auditable to the second, cheap to operate, inclusive, and designed from the ground up so that power dilutes instead of concentrates.

---

## 2. Motivation and Diagnosis

**Bitcoin's genius.** Bitcoin introduced **decentralised consensus**: thousands of anonymous participants agree on the validity of transactions without trusting each other, through the rule that no malicious actor can dominate the network without controlling more than half of its power. That essence — the honest majority — is preserved in Zitchain, in the secure miners layer.

**Bitcoin's limits.** Three structural flaws prevent it from being a global-use currency:

1. **Finite supply (21 million).** Creates growing scarcity with demand — useful for storing value, but it makes large-scale circulation unworkable.
2. **The halving paradox.** Mining rewards are cut over time while costs (difficulty, energy) rise. The more expensive the network becomes to operate, the less the incentive to operate it. That is an unsustainable equilibrium.
3. **Useless work.** Bitcoin burns energy solving arbitrary puzzles with no application beyond "proving effort."

**The fiat problem.** Traditional money solves adaptability — supply adjusts. But at the cost of two diseases: **inflation**, decided by a small group, and **power concentration** — whoever is already big has more say, capturing the system to their advantage.

**Zitchain's bet.** Keep the best of each side: fiat's adaptability without its opacity and capture; Bitcoin's verifiability without its waste. And add a fourth piece that neither has by design — **governance built against the concentration of power**.

---

## 3. Design Principle

The entire architecture follows from one rule:

> **Any component that appears centralised is only admitted if the trust it requires can be reduced to "the protocol is public and verifiable by any participant." Where trust cannot be eliminated, it is *federated* (split across several independent entities that do not trust each other) and *bounded* (with explicit limits), and it is always declared.**

This distinguishes Zitchain from Bitcoin without embarrassing it. Bitcoin **eliminates** all trust in a third party. Zitchain **minimises and distributes** trust in a coordination layer, in exchange for efficiency and adaptability. It is a different family — a **hybrid/federated system** — and owning that category clearly is a strength, especially for the institutional and governmental audience this currency targets.

---

## 4. Architecture Overview

Zitchain is organised in three layers. Every design choice maps to an established, studied concept in distributed systems science. That does not dilute the originality of the project — it grounds it.

| Zitchain Component | Function | Established equivalent concept |
|---|---|---|
| **Central Authority (CA)** | Entry point, provisional ordering, reference | Federated sequencer + threshold signature |
| **Three orderbooks + fragmented copies** | Resilient, verifiable storage | Data availability layer (redundancy + commitments) |
| **Ordering work** | Produce the canonical block order | Stake/BFT ordering — not brute force |
| **Secure miners** | Validate and order, with weight | Validators with bonded stake + slashing |
| **Common devices** | Distributed inclusion and verification | Light clients + data availability sampling |
| **Master Algorithm** | Supply, rewards, replication | Algorithmic monetary policy with on-chain inputs |

> **📘 Plain English — Sequencer**
> **What it is:** the component that decides the **order** in which transactions enter the ledger and timestamps them.
> **How it works:** it receives incoming transactions, validates them, and arranges them in a sequence before they are permanently recorded.
> **Example:** think of the numbered ticket you pull at a pharmacy — it defines who was served first. In Zitchain, that ticket machine is not a person or a company. It is a set of entities that must agree with each other.

The three security layers:

- **Central Authority** — the public, transparent layer that records, validates at entry, and provisionally orders transactions, **without owning the network and without being able to act alone**.
- **Secure miners** — participants with dedicated hardware and deposited stake who produce the definitive block order and are accountable for their behaviour.
- **Common devices** — phones, tablets, and PCs that participate by verifying and storing data, broadening inclusion without compromising security.

---

## 5. The Central Authority (federated sequencer)

The CA is the network's entry point and initial organiser. **It is not a government. It does not exercise discretionary control. It cannot act on its own will.** Its trust model rests on three moves.

### 5.1 Federation with threshold signatures

The CA is not an entity. It is a set of **N independent operators** that do not trust each other. No CA action is valid without the joint signature of a minimum threshold of those operators. Zitchain adopts the **8-of-10** threshold: any act requires the agreement of at least 8 of the 10 operators.

> **📘 Plain English — Threshold signature**
> **What it is:** a way of requiring that several entities agree before something happens, without any one of them being in charge.
> **How it works:** the "key" to authorise an action is split into pieces distributed among different people. Only if a minimum number of them combine their pieces is the action authorised.
> **Example:** a bank vault with 10 locks and 10 keys, held by 10 people who do not trust each other. The vault only opens if at least 8 use their key at the same time. Not even 7 acting together can open it.

**Why 8 and not less.** A higher threshold makes it nearly impossible to forge a false authorisation — it would require corrupting 8 independent operators simultaneously. The cost is **availability**: if 8 signatures are needed, just 3 operators going offline stops the CA. For a system that moves real value, this is the right trade-off. *A stoppage is recoverable. A finalised fraud is not.* And the cost of a stoppage is cushioned by the anti-censorship mechanism (§5.4): if the CA stops, the network does not die — transactions advance through another path.

### 5.2 Entry validation and provisional state

Each transaction includes the sender's public key (A), the recipient's public key (B), the ZTC amount, and A's digital signature. The federated CA verifies that A and B exist on the network, that the signature genuinely corresponds to A's private key, and that A has sufficient balance. Once validated, the transaction receives a timestamp and enters **pending state**: A's balance is debited and B's is credited **provisionally, without commit**. It is a reversible and public state.

### 5.3 Total transparency

Everything the CA maintains is public and auditable in real time — both confirmed and pending transactions. There is nothing opaque in its operation. (Important note: transparency allows you to *see* an abuse, but does not by itself *prevent* it — which is why §5.4 exists.)

### 5.4 Anti-censorship: the public queue and forced inclusion

Even federated, the CA still decides *what enters*. To prevent it from **silencing** a valid transaction, the protocol requires every transaction to pass through a **public queue** before touching the CA.

> **📘 Plain English — Public queue (mempool)**
> **What it is:** the public, visible "waiting room" where a transaction is recorded as soon as it is submitted, before being processed.
> **How it works:** upon entering the queue, the transaction receives a signed receipt and a timestamp that nobody can falsify. It is proven that it existed, and when it arrived.
> **Example:** like taking a numbered ticket at a government office. Later, nobody can say "you were never here" — the ticket proves you were, and at what time.

With this receipt, the anti-censorship rule becomes enforceable: if a valid transaction sits in the queue for a defined number of blocks without being processed, **any secure miner can force it in**, bypassing the CA. The CA cannot claim "I never received it" — the public receipt proves otherwise. This is the first mechanism through which the network can act **against** the CA's will — and the first brick of its decentralisation.

---

## 6. Governance: the bicameral Central Authority with sortition

Who sits in the Central Authority? Zitchain's answer is its most important governance innovation, designed to resolve a real tension: **reward those who operate seriously, without recreating the fiat oligarchy** (where whoever has more, decides more).

The solution is a **two-chamber parliament**, each chosen by a different criterion, with **half the seats each**.

> **📘 Plain English — Sortition**
> **What it is:** choosing who holds a position by drawing lots, instead of by election or by wealth.
> **How it works:** you define who is eligible, then draw randomly among the eligible.
> **Example:** the same principle as jury selection in a court — any qualified citizen can be called. It ensures power does not stay in the same hands.

### 6.1 Merit Chamber (50% of seats)

Represents those who genuinely operate the network at scale. The **top 1% of participants by verifiable useful contribution** (fragments stored and served, proofs answered, valid orderings produced — all measurable on-chain) defines who is **eligible**. But *which* of those eligible sit in each epoch is **not decided by wealth** — it is **drawn by the beacon** (§8). Two further brakes against entrenchment: a **seat cap per entity** and a **consecutive term limit**.

> You earn the confidence of serious operators — governments and large operators see themselves represented — without letting the biggest players stay forever.

### 6.2 People's Chamber (50% of seats)

Represents the common network. To be eligible, a node must meet three conditions that make Sybil capture unworkable:

- a **minimum history of time on the network**;
- a **clean record** (no infractions);
- **explicitly declared willingness** to stand.

Among eligible candidates, seats are **drawn by the beacon**. There is no "transparency committee" running the draw — *verifiable randomness is the committee*. Nobody can rig the draw, and anyone can confirm afterwards that it was clean.

> **Why this resists fraud:** creating a thousand fake nodes to flood the draw does not work, because "time on the network with a clean record" cannot be bought or forged at scale. Identity is expensive and unique, exactly where it needs to be.

### 6.3 Both chambers decide together, by qualified majority

**No CA act is valid without approval from both chambers.** The giants cannot act alone; the drawn members cannot either. Capturing the CA would require simultaneously capturing two chambers with completely different entry criteria — a structural barrier, not a good-faith promise.

Current decisions require a **qualified majority** (for example, 60% of both chambers combined). This makes **ties rare**, reserving the heavy mechanism of §6.4 for genuine deadlocks.

### 6.4 The referendum: the network is sovereign

When there is a genuine deadlock — or when the founder uses the veto (§6.5) — the decision **goes to a referendum of the entire eligible network**. The referendum is **sovereign and final**.

The voting rule avoids two opposite traps:

- **not a vote by wallet** (otherwise someone splits their coins across a thousand addresses and multiplies votes — Sybil);
- **not a vote by coin** (otherwise whoever has more ZTC decides more — fiat's plutocracy).

It is **one eligible participant, one vote** — where "eligible" reuses the People's Chamber filter: minimum history and clean record. The phrase that summarises it: *it is not "whoever has Zitchain decides" — it is "whoever **is** Zitchain decides."*

> **📘 Plain English — Quorum**
> **What it is:** the minimum number of voters that must participate for a vote to count.
> **How it works:** if fewer than that minimum show up, the vote does not count.
> **Example:** if only 3% of the network votes, that is not "the network deciding" — it is a minority deciding for everyone. So **without quorum, the current state holds**: a critical parameter is never changed without a real mandate. Inertia, here, is a protection.

### 6.5 The founder as fuse, not as king

During the network's infancy, the founder maintains an anchor of stability. But that anchor is deliberately limited so it **never becomes a single point of power**:

- **It is a veto, not a vote.** The founder can **block** a decision that threatens the network's integrity — but blocking does not decide the outcome in their favour: **it escalates to the network referendum**. The founder never chooses the path; at most, they force the community to pronounce itself.
- **It sits below the referendum.** The highest authority is always the network. The founder is a fuse that blows to protect, never a throne that decides.
- **It has an expiry date (sunset).** The founder's power expires by milestone (capitalisation, number of nodes) or by date. The network removes its own training wheels — and so does the founder's anchor.

This answers the one question any serious evaluator asks about any founder-led project: *"what happens when they die, are coerced, or change their mind?"* Here, the answer is: **nothing breaks** — because above the founder is always the network, and they could never decide alone.

### 6.6 The authority hierarchy

```
NETWORK REFERENDUM (eligible participants)
one participant = one vote · with quorum · SOVEREIGN AND FINAL
        ↑
FOUNDER — FUSE
veto, not vote · escalates, does not decide · expires (sunset)
        ↑
BICAMERAL CENTRAL AUTHORITY
Merit 50% + People 50% · qualified majority
```

Above everything stands the community. No single point — not the biggest, not the founders — can decide alone.

---

## 7. Data Layer: the replicated, verifiable ledger

This layer guarantees that **the integrity and availability of data do not depend on anyone's honesty** — not even the CA's. Any participant reconstructs and verifies the ledger independently.

### 7.1 N complete copies, fragmented

The pending transaction ledger is replicated into **N complete copies**, each split into fragments spread across many miners. No miner holds the entire ledger, but the N copies exist, reconstructable, distributed geographically. N is **calculated automatically** by the Master Algorithm based on network size.

> **📘 Plain English — Erasure coding**
> **What it is:** a mathematical way of splitting data into pieces so that only *some* of them are needed to reconstruct the whole.
> **How it works:** split a file into 10 special pieces — any 6 reconstruct the original. You can lose 4 and lose nothing.
> **Example:** an important document photocopied and spread across several cities. Even if half the copies burn, you reassemble the complete document from what remains.

### 7.2 The distribution map is public and deterministic

The rule deciding "which fragment goes to which node" is **public and protocolar** — exactly like Bitcoin's halving. Any node running the protocol derives the map on its own. **There is no map owner. There is no single recompositor.**

### 7.3 Each fragment is self-verifiable

Each fragment carries a **cryptographic proof** linking it to the original copy. A tampered fragment is detected immediately.

> **📘 Plain English — Cryptographic commitment (Merkle / KZG)**
> **What it is:** a mathematical "fingerprint" of a dataset.
> **How it works:** with the fingerprint, anyone proves that a piece belongs to the original and has not been altered — without needing the whole set.
> **Example:** you receive a page from a sealed book. The fingerprint lets you confirm, from that page alone, that it genuinely belongs to that book and that nobody changed a single word.

### 7.4 Confirm without downloading everything

> **📘 Plain English — Data availability sampling**
> **What it is:** verifying that a huge dataset is fully available by downloading only a small random sample.
> **How it works:** your device requests a few random pieces. If they all appear, it is statistically near-certain that the complete set is there.
> **Example:** tasting several spoonfuls from different spots in a pot of soup — without drinking the whole pot.

---

## 8. Verifiable Randomness: the beacon

Many pieces of Zitchain require randomness: distributing fragments (§7), drawing both chambers (§6), choosing who orders each block (§9). That randomness **cannot** come from the previous block's hash — whoever produces the block could test variations until they get a favourable result. Instead, Zitchain uses a **verifiable randomness beacon**.

> **📘 Plain English — Verifiable randomness beacon (VRF / VDF / drand)**
> **What it is:** a public "dice roller" for the entire network — nobody can predict or choose the number that comes out, and after it comes out, anyone can confirm it was generated honestly.
> **How it works:** the number is produced in a distributed, mathematically provable way — unpredictable before, auditable after.
> **Example:** a live lottery broadcast to the entire world, where it is mathematically impossible to rig the balls — and where anyone can reconfirm the draw was clean.

With the beacon, an attacker never knows in advance where the next fragments will go or who will be drawn — and yet the whole network confirms every draw was honest. **Tactical obscurity without sacrificing auditability.**

---

## 9. Consensus, Ordering, and Commit

### 9.1 Ordering is cheap — security does not come from the effort of ordering

Putting transactions in arrival order is computationally cheap. So, unlike Bitcoin, **Zitchain does not spend energy proving useless work.** Security comes from **who** produces the order: secure miners with deposited stake and weight proportional to their useful contribution (§10).

### 9.2 The three orderbooks and the comparison

The proposed order is reflected in the three orderbooks and compared among them. Because the ledger is **reconstructable and verifiable by any node** (§7), the comparison is no longer "everyone against the CA's truth" — it is "everyone against a state that everyone can verify." **The CA participates in the comparison; it is no longer its sole arbiter.**

### 9.3 Three possible outcomes

- **Full commit** — 100% consistent: the entire block moves from pending to final.
- **Partial commit** — only X% consistent: only those transactions are confirmed; the rest return to pending.
- **Full rollback** — complete disagreement: the entire block is reverted, and nobody loses money (debits and credits were provisional).

The block reward is **proportional to the percentage confirmed**.

> **📘 Plain English — Byzantine Fault Tolerance (BFT)**
> **What it is:** a system's ability to keep functioning correctly even when some participants lie, fail, or try to sabotage it.
> **How it works:** the rules are designed so that, as long as the majority is honest, traitors cannot impose a lie.
> **Example:** generals surrounding a city must coordinate their attack through messengers, knowing some generals may be traitors sending false orders. BFT is the set of rules that ensures the loyal generals all attack at the same time, despite the traitors.

---

## 10. Participants and Economic Security

### 10.1 Secure miners

Dedicated hardware and **bonded ZTC stake**. They produce and attest the definitive block order, store fragments, and are accountable for their behaviour.

> **📘 Plain English — Bonded stake**
> **What it is:** a ZTC deposit "locked" to be able to validate transactions.
> **How it works:** like a rental deposit — guarantees good behaviour. Behave well, get it back; betray the network, lose it.

> **📘 Plain English — Slashing**
> **What it is:** automatic confiscation of stake from anyone caught acting in bad faith.
> **How it works:** the protocol detects dishonest behaviour and burns the offender's stake — no judge needed. Attacking costs real, lost money.

### 10.2 Common devices

Phones, tablets, and PCs participate as **light clients** and availability samplers: they verify proofs, confirm data exists, store redundant fragments — and are rewarded for it. Because their participation does not weight transaction ordering, creating millions of fake devices gives nobody any power.

> **📘 Plain English — Light client**
> **What it is:** a way for a modest device to participate in and verify the network without storing everything.
> **How it works:** instead of downloading the entire network, it verifies small proofs confirming everything is correct — like confirming a payment from the receipt, without auditing the entire bank.

### 10.3 Fraud resistance and the anti-plutocracy weight

The ZTC stake is the **anti-Sybil floor** (lying costs money). But participant **weight** in the network is **not** measured by how many coins they hold — that would recreate fiat's plutocracy. It is measured by **verifiable useful contribution**: fragments stored and served, proofs answered, valid orderings produced. *Real work is measured, not wallets.*

### 10.4 Sustainable rewards

The reward reflects the network's real activity. It responds to **aggregate useful volume** and is distributed by each participant's contribution. It is **never** proportional to the energy spent by an individual participant — that would bring back Bitcoin's waste race.

---

## 11. Monetary Policy: the Master Algorithm

### 11.1 What is immutable and what is adaptive

- **Protocol constants** (emission rule, reward structure): embedded in the code, **immutable like Bitcoin's halving**. Changing them requires a fork the community decides to adopt or not.
- **Operational parameters** (such as N copies): **deterministic functions of public variables** (network size), not discretionary decisions.

### 11.2 On-chain inputs only

The ZTC supply is governed by a rule that reads **only observables inside the network itself** — number of nodes, volume of validated transactions, network size — and **zero external data**.

> **📘 Plain English — Oracle**
> **What it is:** a bridge bringing real-world data into the blockchain.
> **How it works:** an external source tells the network a real-world value, and the network trusts it.
> **Example:** a thermometer hanging outside showing the temperature — useful, but if someone heats it with a lighter, the whole house acts on a lie. **Zitchain refuses to depend on external thermometers.**

### 11.3 What this preserves and what it gives up

**Preserves** elastic supply, anti-deflationary design, and rewards indexed to real activity. **Gives up** only the goal of tracking fiat inflation — the most fragile part, because it depended on manipulable data and made ZTC a derivative of the very fiat it seeks to escape.

### 11.4 An honest position on price

Controlling supply does **not** fix the market price. The Terra/Luna collapse in May 2022 proved that promising a decentralised fixed price is a promise monetary engineering still cannot keep. Zitchain **does not promise a fixed price**. It promises an adaptive, transparent, uncapturable supply. That is an honest position — and it is precisely the honesty that makes it credible.

---

## 12. Full Transaction Lifecycle (example)

**Ana sends 10 ZTC to Bruno.**

1. **Submission.** Ana signs and sends. The transaction enters the **public queue** and receives a timestamped receipt (§5.4). Nobody can now pretend it never existed.
2. **Entry validation.** The **federated CA** verifies keys, signature, and balance (§5.2). At least 8 of 10 operators must agree.
3. **Pending state.** Ana debited 10 ZTC, Bruno credited 10 ZTC — **provisionally**. Nothing is final yet.
4. **Distribution.** The transaction joins a block. The ledger is replicated into N copies, fragmented, each fragment self-verifiable (§7).
5. **Ordering.** Secure miners produce the canonical block order — cheap work, security from stake not energy (§9.1).
6. **Comparison.** The three orderbooks are compared against a state any node can verify independently (§9.2).
7. **Commit.** If everything matches, Ana's debit and Bruno's credit become **final** (§9.3). If not, rollback — nobody loses anything.
8. **Reward.** Participants who did useful work are rewarded proportionally (§10.4).

At no point did anyone have to blindly trust a single entity.

---

## 13. Trust Model and Threat Analysis

**Assumptions.** Honest majority within the CA threshold; honest majority (by contribution) among secure miners; a non-manipulable randomness beacon; eligible identities hard to forge at scale.

**What the architecture resists:**

- **Seizure of an operator / data centre** → 8-of-10 federation and replication with unknown rotating primary. Many independent operators must be compromised simultaneously.
- **Data destruction** → N complete copies, geographically distributed. All copies' fragments would need to be eliminated simultaneously.
- **False ledger** → per-fragment proofs and availability sampling: any node reconstructs and verifies independently.
- **Randomness manipulation** → verifiable beacon: nobody predicts or rigs draws.
- **Dishonest miners** → bonded stake and slashing: attacking costs lost money.
- **Sybil capture** → weight comes from work, not wallet; eligibility requires history and a clean record.
- **Governance capture** → two chambers with opposing entry criteria, beacon sortition, seat caps, term limits, and the sovereign referendum above everything.

**Residual risks (declared):**

- **Censorship / entry monopoly.** The federated CA still decides what enters; mitigated — not eliminated — by the public queue and forced inclusion. The robustness of this mechanism is ongoing work.
- **Price stability.** Not guaranteed; price fluctuates with demand.
- **Distance from "fully trustless."** Zitchain is a *federated* system, not fully trustless — and it says so.

---

## 14. Open Fronts

In order of difficulty:

1. **Anti-censorship robustness** — turning forced inclusion from an idea into an attack-proof mechanism is the practical priority.
2. **Governance parameter calibration** — chamber sizes, qualified majority percentage, referendum quorum, founder sunset schedule.
3. **Monetary rule calibration** — the emission function based only on on-chain observables needs careful economic modelling.

Consensus, the data layer, and verifiable randomness are in known, solvable territory with the pieces of this architecture.

---

## 15. Positioning

Zitchain **is not a Bitcoin clone and does not compete on Bitcoin's terms.** It is a **transparent hybrid system** — a thin, federated coordination layer over a decentralised, verifiable data store, with sovereign community governance. It is a real, coherent, and useful category — exactly the one that makes sense for the audience it has always targeted: people, institutions, and governments that want **full auditability, energy efficiency, and adaptive supply**, without trusting a single operator, and without power concentrating in whoever is already big.

> **The integrity and availability of Zitchain's data do not depend on any entity's honesty: they depend on a public protocol, on data replicated and verifiable by any participant, and on a federated coordination layer whose limits are declared — with the community, in the end, as sovereign. What remains open is identified and is the work agenda, not a hidden problem.**

---

## 16. Glossary

- **Sequencer** — the component that orders and timestamps transactions at entry. In Zitchain, federated.
- **Threshold signature** — authorisation valid only with the agreement of a minimum number of independent entities (Zitchain: 8 of 10).
- **Public queue (mempool)** — the public waiting room for transactions, serving as a censorship-proof receipt.
- **Sortition** — choosing position holders by lot among eligible candidates, instead of by election or wealth.
- **Quorum** — minimum participation for a vote to count; without it, the current state holds.
- **Erasure coding** — redundant fragmentation: only some pieces are needed to reconstruct the whole.
- **Cryptographic commitment (Merkle/KZG)** — a "fingerprint" proving that a piece belongs to the original and has not been altered.
- **Data availability sampling** — confirming that a large dataset is available by checking only random samples.
- **Verifiable randomness beacon (VRF/VDF)** — public source of chance: unpredictable before, auditable after.
- **Bonded stake** — ZTC deposit that guarantees good behaviour and can be confiscated.
- **Slashing** — automatic confiscation of stake from those who act in bad faith.
- **BFT (Byzantine Fault Tolerance)** — ability to function correctly even with participants lying or failing.
- **Light client** — a modest device that verifies the network without storing everything.
- **Oracle** — a bridge for external data into the blockchain; Zitchain avoids it in monetary policy by principle.
- **Plutocracy** — a system where whoever has more wealth has more power; Zitchain is designed against this.

---

## Origin

This architecture was conceived during 10 days of COVID in 2024. Armed with nothing but time and obsession, the author — a data engineer, not a cryptographer — read everything: the original Satoshi paper, every serious critique, every post-mortem, every fork rationale. The goal was not to build something. It was to understand a system at the engineering level: what it does, why it was built that way, and what breaks when you pull a thread.

What came out was a set of notes on a phone. An architecture that tried to keep what works and discard what does not. Then life resumed, the notes stayed on the phone, and a year and a half passed.

In June 2026, during a long weekend, the site was built, this document was written, and the project became public.

*Built by one person. Intended for everyone.*

---

*Zitchain working draft. Subject to revision as open fronts (§14) are closed. Contributions, critiques, and forks welcome.*
