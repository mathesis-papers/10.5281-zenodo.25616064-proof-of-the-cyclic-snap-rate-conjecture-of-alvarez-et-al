# Proof of the cyclic snap rate conjecture of Alvarez et al.

**Authors:** Haobo Ma, Wenlin Zhang

We prove the conjecture of Alvarez et al. (arXiv:2611.37654v1, §4(f), p. 11) that the cyclic snap convergence factor C_N increases strictly for N ≥ 3, by varying the exponent in a reciprocal equation. Order the distinct nonconstant root moduli from largest to smallest. At each fixed rank the modulus and its Nth power both increase strictly with N. We sharpen the shuffle asymptotic of Angel, Peres and Wilson to obtain C_{N+1} − C_N ∼ 12π²/N⁴.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25616065](https://doi.org/10.5281/zenodo.25616065)
- Concept DOI: [https://doi.org/10.5281/zenodo.25616064](https://doi.org/10.5281/zenodo.25616064)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [alvarez-et-al-2026-cyclic-snap-rate-monotonicity](https://mathesis-omega-research.apps.chrono-ai.fun/papers/alvarez-et-al-2026-cyclic-snap-rate-monotonicity?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of the cyclic snap rate conjecture of Alvarez et al.. Mathesis, version 1. https://doi.org/10.5281/zenodo.25616065

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6f0dfa99a27c47cf8af9ffdae4bc2764cc8b83f1/D5/S3/Zeros/CyclicSnapMonotonicity.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6f0dfa99a27c47cf8af9ffdae4bc2764cc8b83f1/D5/S3/Zeros/CyclicSnapMonotonicity.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
