# Erdős Problem #687 — Arbitrary logarithmic savings for prime coverings and Jacobsthal’s function

[![Erdős Problem #687](https://img.shields.io/badge/Erd%C5%91s%20Problem-%23687-8B4513)](https://www.erdosproblems.com/687) [![Palomar registered v1](https://data.palomar-registry.org/badges/PALOMAR-2026-12-19-000207.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000207) [![DOI 10.5281/zenodo.25373124](https://zenodo.org/badge/DOI/10.5281/zenodo.25373124.svg)](https://doi.org/10.5281/zenodo.25373124) [![Lean 4.35.0-rc2](https://img.shields.io/badge/Lean-4.35.0--rc2-4B6F9C)](https://github.com/leanprover/lean4/releases/tag/v4.35.0-rc2) [![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-2E7D56)](LICENSE)

**Hoonseok Yoon** · College of Medicine, The Catholic University of Korea, Seoul, Republic of Korea

[Erdős Problem #687](https://www.erdosproblems.com/687) asks how long an interval can be covered by choosing one residue class for each prime up to x. Theorem 1.1 improves Rahil Banthia’s earlier logarithmic saving for Y(x) to every fixed logarithmic power.

This repository contains Lean proofs of Theorems 1.1 and 1.2 of the [paper, version 1.0](https://doi.org/10.5281/zenodo.25373124). The [challenge](Challenge.lean) can be read on its own. It imports four Mathlib modules. The [solution](Solution.lean) imports the completed proof. Both files use the same definitions and statements.

## Relation to Erdős Problem #687

| Bound for the maximum covered length Y(x) | What Theorem 1.1 gives |
| --- | --- |
| $Y(x) = o(x^2)$ | Follows by taking $A=1$. Banthia’s earlier bound already implies this. |
| $Y(x) \ll_A x^2/(\log x)^A$ | Proved for every fixed real $A>0$. |
| $Y(x) \ll x^{2-\varepsilon}$ for some fixed $\varepsilon>0$ | Remains open. |
| $Y(x) \le x^{1+o(1)}$ | The near-linear bound remains open. |

## What the two results say

### Theorem 1.1 — How long can a complete cover be?

For each prime p ≤ ⌊x⌋, choose one residue class modulo p. Let **Y(x)** be the greatest length of an interval of consecutive integers that these classes can cover completely. Translating the interval and the chosen classes together lets us start at 1.

For a positive integer n, let **j(n)** be the least length such that every interval of that length contains an integer coprime to n. Let **h(k)** be the supremum of j(n) over all positive n with at most k **distinct** prime factors, of any size.

For every fixed real A > 0 and all sufficiently large x and k,

- **Y(x) ≤ C₁ · x² / (log x)<sup>A</sup>**
- **h(k) ≤ C₂ · k² / (log k)<sup>A</sup>**

The constants C₁ and C₂ and the two thresholds may depend on A. For example, we can choose A = 100 and then let x and k grow. The theorem gives no uniform bound when A grows with x or k.

[Lean statement](Challenge.lean) · `AllLogPowers.logarithmic_powers`

### Theorem 1.2 — How many integers escape every chosen class?

Fix a real A ≥ 2. For each prime p ≤ z, choose a residue f(p) modulo p. Let **S** be the set of integers from 1 through N that avoid every chosen class. Even the choice that covers the most integers must leave many survivors.

> **Number of survivors in S ≥ c · N · V₀ / B²**

**One absolute constant c > 0 works for every A.** For each fixed A, the bound holds for all sufficiently large real z and every assignment f. The threshold for z may depend on A and is independent of f.

The quantities in the bound are

- L = log z
- N = ⌊z² / L<sup>A</sup>⌋
- w = L / (log L)²
- B = L / log w
- V₀ = the product of (1 − 1/p) over all primes p ≤ w.

The proof gives c = 313 · e<sup>γ</sup> / 10000, where γ is the Euler–Mascheroni constant. See [`PrimeCover.survivors_bound`](Upstream/Main.lean).

[Lean statement](Challenge.lean) · `AllLogPowers.many_survivors`

### How the results fit together

A single survivor rules out a complete cover of the interval. The quantitative lower bound also leaves room to handle prime factors larger than z when proving the bound for h(k). Each such prime can cover at most ⌊N / z⌋ + 1 positions in the interval.

The proof bounds every covered length directly and gives a uniform Jacobsthal length for all sufficiently large k. It treats intervals starting at any integer, including intervals crossing zero. [`PrimeCover.Paper`](PrimeCover/Paper.lean) establishes boundedness where needed and relates the uniform and individual definitions, ruling out accidental bounds from Lean’s default values for empty infima or unbounded suprema.

A bound of the form Y(x) ≤ C · x<sup>2 − ε</sup> for some fixed ε > 0 remains open, as does the stronger goal Y(x) ≤ x<sup>1 + o(1)</sup>. The formal comparison covers the two theorem statements. Sections 9 and 10 of the paper and questions of priority lie outside its scope.

## Reproduce the checks

Use a fresh checkout with Git, [elan](https://github.com/leanprover/elan) and access to GitHub and the Mathlib cache. Run these commands in the directory containing `lean-toolchain`. A first build imports the full Mathlib cache and compiles the included proof sources. Reserve several gigabytes and allow time for the independent checks.

```sh
lean --version
lake exe cache get
lake build Challenge Solution
lake comparator
```

The last command requires Linux with working `bubblewrap`. Use a trusted installation of the pinned Lean release. The local configuration enables the bundled NanoDa checker. Palomar controls its own independent checkers and isolation policy. A local run does not register this repository.

The two deliberate `sorry` proofs occur **only** in `Challenge.lean`. The proof tree of `Solution` excludes that module. There are no definition holes. Comparator checks both named theorems against their challenge statements. The only permitted axioms are `propext`, `Classical.choice` and `Quot.sound`. To inspect the axioms separately after building, run

```sh
lake env lean --stdin <<'LEAN'
import Solution
#print axioms AllLogPowers.logarithmic_powers
#print axioms AllLogPowers.many_survivors
#print axioms PrimeCover.survivors_bound
#print axioms PrimeCover.main_proof
LEAN
```

## Proof and sources

The [proof map](PROOF-MAP.md) follows the two lengths through the argument. The longer length determines the sieve tree. Counting at the shorter length requires control of whole families of progressions. Pinned sampling, rational alignment and early stopping give this control for each fixed exponent. The formal proof uses a per-prime slope bound, two-bin pruning and a moving window for stopping.

* [OpenAI’s Jacobsthal development](https://github.com/openai/math/tree/fd4aeeb2ee4fc729c18d98444fed42fd0529eeeb/lean/OAI/NumberTheory/Jacobsthal) supplies the tree, reference limit and many analytic estimates.
* [Rahil Banthia](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000091&version=1) proved the earlier logarithmic exponents 2 + 1/8 for Y(x) and 1/8 for h(k). The present proof uses his numerical margin for the reference sum. The interval conventions go back to the Formal Conjectures project via his challenge.
* The [Zenodo companion](https://zenodo.org/records/25373124/files/prime-coverings-lean.zip) contains Yoon’s Lean 4.34.1 proof for all fixed powers. Its SHA-256 is `fbbe2361ab95b961657385ce52ef98f7f9936634aea684e0850a104c5b3bae46`. The current repository includes the 97 `PrimeCover` and 37 `Upstream` modules needed by the proof. They use public imports and exposed sections. The path enumerator in `PrimeCover.Envelope` is public so that the definition of `family` can refer to it. `Upstream.Margin` uses the namespaced `JacobsthalLogGain.ReferenceEighth`.
* Five files in `JacobsthalLogGain/` and 762 in `deps/` are byte-for-byte copies from [Banthia’s registered revision](https://github.com/anotb/erdos-687-palomar/tree/448df91424da4b0908348bfaa4b92a6275d7cfb0). The five numerical modules there are from his v0.2.0 port. Their proof bodies agree with the v0.2.1 input in the Zenodo companion after removing module headers, imports, SPDX lines, axiom printouts and blank lines. The [manifest](deps/provenance.json) records both source and port hashes for the external libraries. See [dependency notes](deps/README.md) for the patches.
* [Lean v4.35.0-rc2](lean-toolchain) and [Mathlib 065356127](https://github.com/leanprover-community/mathlib4/tree/065356127b1dc0016f66b7283ce0ce2c4055aa55) match the registered port. [Lake’s manifest](lake-manifest.json) fixes every Git dependency. The sole local dependency is the included `deps/` package. No external proof checkout or generated grouping is necessary.

## Credits and review

Hoonseok Yoon directed the research. GPT-6.3 Astra Max assisted with the mathematics and writing. OpenAI Codex assisted with the research, Lean proofs, packaging and checks, including parallel agents in the original development. Claude and Gemini through Antigravity reviewed the earlier statement file before completion of the original proof. Those reviews did not cover this Challenge or the port. No independent human review is claimed. See [formalization.yaml](formalization.yaml) for the scope and attribution.

The Lean sources are distributed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE), [deps/NOTICE](deps/NOTICE) and [upstream notices](deps/attribution). The published paper carries its own CC BY 4.0 license.
