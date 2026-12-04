# CAIN-42 — RSI evidence hub

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

This repository is **navigation, not evidence**. It maps each sealed bundle to the repositories that mirror it and names the OMEGA seal that covers it.

- [REPOS.json](REPOS.json) — every repository, what it is for, how many bundles it carries
- [BUNDLES.json](BUNDLES.json) — bundle → mirrors → seal
- [BUNDLES.md](BUNDLES.md) — the same as a table

## How to audit anything here

1. Pick a bundle row in [BUNDLES.md](BUNDLES.md).
2. Clone a mirror, run `pip install cryptography`, then `python3 verify_all.py <bundle>`.
3. The verifier recomputes the bundle from its own files; it imports no CAIN code.
4. Compare its Merkle root with the seal in [BUNDLES.json](BUNDLES.json).

A seal proves CAIN-42 re-ran the bundle's verifier and the IP guard at sealing time. It is **not** a third-party audit, and external reviewer attestations remain **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
