# Erdős Problem #887, part (ii): Lean proof from openai/math

**Status (17:49 ET, 12 Dec 2026).** The Lean build passes against openai/math commit 0a7d702 on Lean v4.35.0-rc2 with Mathlib `0653561`: `Erdos887.erdos_887.parts.ii` depends only on `propext`, `Classical.choice` and `Quot.sound`. An independent AI reader checked a paper proof of the same statement from Theorem A of the same release; the Lean follows the route below. No human referee has reviewed the proof.

**Result.** `Challenge.lean` states, and `Solution.lean` gives the Lean proof of, part (ii) of Erdős Problem 887 in its formal-conjectures form (`Erdos887.erdos_887.parts.ii`, commit 599cfdf): there is K such that, for every C > 0 and all large n, n has at most K divisors in (⌊√n⌋, ⌈√n + C·n^(1/4)⌉). Part (i) asks for the value of K and is not proved here. Palomar entry [PALOMAR-2026-12-04-000050](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-04-000050) formalizes a different statement, the Rosenfeld variant `Erdos887.erdos_887.variants.rosenfeld_infinite`, not part (ii).

**Proof.** Once n ≥ C^20, the interval lies in (n^(1/2), n^(1/2) + n^(3/10)). `Erdos886Route.main` in `Derivations.lean` bounds the divisors of n in (n^(1/2), n^(1/2) + n^(1/2−ε)) for every ε > 0; take ε = 1/5. Its proof: let d₀ be the least such divisor and d₁, …, d_k others, k = ⌈4/ε⌉ + 1, and write d_i/d₀ = A_i/B_i in lowest terms. Then A_i/(A_i − B_i) > n^ε, and every prime of z_i(1 − z_i), z_i = A_i/B_i, divides n·∏(A_i − B_i). The joint radical bound of openai/math (`OAI.NumberTheory.Vojta.Unbounded.LinearForms.jointRadicalBound`, commit 0a7d702) gives log n < C' off a hypersurface P = 0. P excludes at most deg P values of each coordinate (Mathlib `MvPolynomial.eq_zero_of_eval_zero_at_prod_finset`), so K = deg P + 1 works.

**OAI/.** The import closure of the openai/math modules used (646 files), copied from `lean/` of openai/math at commit 0a7d702 under its Apache-2.0 licence (`OAI/LICENSE`). `OAI/PATCHES.md` lists the changes for Lean v4.35.0-rc2 (Mathlib renames, no statement changes). `OAI/SHA256SUMS` lists the files.

**Build.** Lean v4.35.0-rc2, Mathlib `0653561`: `lake exe cache get && lake build`.

**License.** Apache-2.0 (`LICENSE`). Statements copied from formal-conjectures (Google DeepMind) are under its Apache-2.0 licence.

Max Guillabert (CRX), 12 December 2026.
