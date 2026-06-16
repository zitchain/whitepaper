# Zitchain Whitepaper

> **A fairer monetary architecture. Built by people, for people.**

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Status: Working Draft](https://img.shields.io/badge/Status-Working%20Draft-yellow)](https://zitchain.com/whitepaper)
[![Website](https://img.shields.io/badge/Website-zitchain.com-gold)](https://zitchain.com)

---

## What is Zitchain?

**Zitcoin (ZTC)** is a cryptocurrency built on the **Zitchain** architecture — a hybrid federated system designed to keep what works from Bitcoin and fiat, and discard what doesn't.

Bitcoin proved decentralisation was possible. Zitcoin proves it can be fair.

### The four core ideas

- **Federated sequencer** — a Central Authority of 10 independent operators requiring 8-of-10 threshold signatures. It cannot act alone. It cannot silence a valid transaction.
- **Verifiable replicated ledger** — N complete copies, fragmented with erasure coding. Any participant reconstructs and verifies independently. No trusted recompositor.
- **Useful work only** — security comes from bonded stake and slashing, not from burning energy on arbitrary puzzles.
- **Sovereign community governance** — a bicameral system (Merit Chamber + People's Chamber, both sortition-selected) with a community referendum as the final authority above everything — including the founder.

### The social premise — this is the most important part

Every monetary system ever built has ended up serving those who already had power.
Bitcoin fixed the ledger. It didn't fix power — the richest miners and the largest 
wallets still have the most influence.
Fiat is worse: a small group decides supply, and the system compounds power toward 
whoever already has it.

Zitchain was built on a different premise:

> **Not "who has the most coins decides." But "who IS Zitchain decides."**

This shows up in every design decision:
- Governance weight comes from **contribution**, not from wallet size
- Common devices — phones, tablets, everyday computers — are first-class participants
- The People's Chamber is sortition-selected — any eligible node can govern, not just 
  the rich ones
- The referendum is **one participant, one vote** — not one coin, one vote
- The founder has a **sunset clause** — power transfers to the community by design, 
  not by promise

This is not a marketing line. It is the reason every architectural decision was made 
the way it was. The architecture is a consequence of this premise, not the other way around.

---

## Read the Whitepaper

→ [WHITEPAPER.md](./WHITEPAPER.md)

Or read it on the website: [zitchain.com/whitepaper](https://zitchain.com/whitepaper)

---

## Status

This is a **working draft**. The architecture is coherent and stress-tested, but three open fronts remain — documented honestly in [§14 of the whitepaper](./WHITEPAPER.md#14-frentes-em-aberto) and open as GitHub Issues below.

This is not hidden. It is the agenda.

---

## Open Questions — Help Wanted

These are the three open fronts. Each has a GitHub Issue for discussion:

| # | Topic | Issue |
|---|---|---|
| 1 | Anti-censorship: hardening the forced inclusion mechanism | [#1](../../issues/1) |
| 2 | Governance parameters: chamber sizes, quorum, founder sunset schedule | [#2](../../issues/2) |
| 3 | Master Algorithm: modelling the emission curve with on-chain-only inputs | [#3](../../issues/3) |

If you work in applied cryptography, distributed systems, or monetary economics — these are the hard problems. Pull requests, issues, and forks are welcome.

---

## Origin

This architecture was conceived during 10 days of COVID in 2024, after an obsessive deep-dive into Bitcoin at the engineering level. It sat in a notes app for a year and a half. In June 2026, it became this.

**Author:** Tiago F. Silva — Data Engineer, Portugal
**GitHub:** [@tiagofsilva-dev](https://github.com/tiagofsilva-dev)
**Website:** [zitchain.com](https://zitchain.com)

---

## License

This work is released under [CC0 1.0 Universal](./LICENSE) — public domain. Use it, build on it, fork it.

The goal is a fairer monetary system. Not a patent.

