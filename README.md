# Arbitrary logarithmic savings for prime coverings and Jacobsthal’s function

[![Palomar registered v1](https://data.palomar-registry.org/badges/PALOMAR-2026-12-19-000207.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-19-000207) [![DOI 10.5281/zenodo.25373124](https://zenodo.org/badge/DOI/10.5281/zenodo.25373124.svg)](https://doi.org/10.5281/zenodo.25373124) [![Lean 4.35.0-rc2](https://img.shields.io/badge/Lean-4.35.0--rc2-4B6F9C)](https://github.com/leanprover/lean4/releases/tag/v4.35.0-rc2) [![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-2E7D56)](LICENSE)

**Hoonseok Yoon** · College of Medicine, The Catholic University of Korea, Seoul, Republic of Korea

Lean proofs of Theorems 1.1 and 1.2 of the [paper, version 1.0](https://doi.org/10.5281/zenodo.25373124). The [challenge](Challenge.lean) can be read on its own. It imports four Mathlib modules. The [solution](Solution.lean) imports the completed proof. Both files use the same definitions and statements.

## What the two results say

Write $Y(x)$ for the greatest length of an interval covered by choosing one residue class for each prime $p\leq \lfloor x\rfloor$. By translation the interval may start at 1. For $n>0$, let $j(n)$ be the least length such that every interval of that many consecutive integers contains an integer coprime to $n$. Set $h(k)=\sup_{\omega(n)\leq k}j(n)$ over positive $n$. The number $\omega(n)$ counts **distinct** prime factors. Their sizes are unrestricted.

**Theorem 1.1** · `AllLogPowers.logarithmic_powers`

For every fixed real $A>0$,

$$
Y(x)\ll_A \frac{x^2}{(\log x)^A},\qquad
h(k)\ll_A \frac{k^2}{(\log k)^A}.
$$

The two big-O bounds allow separate constants and starting points depending on $A$. The first variable tends to infinity over the reals and the second over the natural numbers. The code uses `u + i` with integer $u$ and $0\le i<m$ to cover signed intervals, including those crossing zero.

**Theorem 1.2** · `AllLogPowers.many_survivors`

Let $L=\log z$, $w=L/(\log L)^2$, $B=L/\log w$, $V_0=\prod_{p\leq w}(1-1/p)$ and $N=\lfloor z^2/L^A\rfloor$, with the product over primes. There exists **one absolute** $c>0$ such that, for every fixed real $A\geq2$, all sufficiently large real $z$ and every assignment $f$ of residues,

$$
\left|\{1\leq n\leq N:\ n\not\equiv f(p)\pmod p\ \text{for all primes }p\leq z\}\right|
\ \geq\ c\,\frac{N V_0}{B^2}.
$$

The threshold for $z$ can depend on $A$ and is uniform in $f$. The proof gives $c=313e^\gamma/10000$ in [`PrimeCover.survivors_bound`](Upstream/Main.lean). It proves a direct bound for every covered length and produces an actual uniform Jacobsthal length for all sufficiently large $k$. [`PrimeCover.Paper`](PrimeCover/Paper.lean) proves boundedness where the extrema are used and relates the uniform and individual definitions. This rules out an accidental bound from Lean’s default values for empty infima or unbounded suprema.

These results leave $Y(x)\ll x^{2-\varepsilon}$ for fixed $\varepsilon>0$ and $Y(x)\le x^{1+o(1)}$ open. The exponent cannot be varied with the argument on the strength of these quantifiers. The comparisons cover the two conclusions. Sections 9 and 10 of the paper and questions of priority lie outside their scope.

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
* [Rahil Banthia](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000091&version=1) proved the earlier exponents $2+1/8$ and $1/8$. The present proof uses his numerical margin for the reference sum. The interval conventions go back to the Formal Conjectures project via his challenge.
* The [Zenodo companion](https://zenodo.org/records/25373124/files/prime-coverings-lean.zip) contains Yoon’s Lean 4.34.1 proof for all fixed powers. Its SHA-256 is `fbbe2361ab95b961657385ce52ef98f7f9936634aea684e0850a104c5b3bae46`. The current repository includes the 97 `PrimeCover` and 37 `Upstream` modules needed by the proof. They use public imports and exposed sections. The path enumerator in `PrimeCover.Envelope` is public so that the definition of `family` can refer to it. `Upstream.Margin` uses the namespaced `JacobsthalLogGain.ReferenceEighth`.
* Five files in `JacobsthalLogGain/` and 762 in `deps/` are byte-for-byte copies from [Banthia’s registered revision](https://github.com/anotb/erdos-687-palomar/tree/448df91424da4b0908348bfaa4b92a6275d7cfb0). The five numerical modules there are from his v0.2.0 port. Their proof bodies agree with the v0.2.1 input in the Zenodo companion after removing module headers, imports, SPDX lines, axiom printouts and blank lines. The [manifest](deps/provenance.json) records both source and port hashes for the external libraries. See [dependency notes](deps/README.md) for the patches.
* [Lean v4.35.0-rc2](lean-toolchain) and [Mathlib 065356127](https://github.com/leanprover-community/mathlib4/tree/065356127b1dc0016f66b7283ce0ce2c4055aa55) match the registered port. [Lake’s manifest](lake-manifest.json) fixes every Git dependency. The sole local dependency is the included `deps/` package. No external proof checkout or generated grouping is necessary.

## Credits and review

Hoonseok Yoon directed the research. GPT-6.3 Astra Max assisted with the mathematics and writing. OpenAI Codex assisted with the research, Lean proofs, packaging and checks, including parallel agents in the original development. Claude and Gemini through Antigravity reviewed the earlier statement file before completion of the original proof. Those reviews did not cover this Challenge or the port. No independent human review is claimed. See [formalization.yaml](formalization.yaml) for the scope and attribution.

The Lean sources are distributed under [Apache-2.0](LICENSE). See [NOTICE](NOTICE), [deps/NOTICE](deps/NOTICE) and [upstream notices](deps/attribution). The published paper carries its own CC BY 4.0 license.
