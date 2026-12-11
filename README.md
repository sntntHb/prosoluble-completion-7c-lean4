# Resolution of Open Problem (7.C) on the True Prosoluble Completion (`arXiv:math/0512242v2`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234794-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4794)
[![Verify Lean 4](https://github.com/sntntHb/prosoluble-completion-7c-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/prosoluble-completion-7c-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076122.svg)](https://doi.org/10.5281/zenodo.25076122)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) affirmative resolution of **Open Problem (7.C)** from Arzhantseva, de la Harpe, and Kahrobaei, *The true prosoluble completion of a group: examples and open problems* (`arXiv:math/0512242v2`, *Geometriae Dedicata* 124 (2007), 5–26; `ARXM-30185`).

## Main Result (`Prosoluble7C.problem_7C_resolution`)

Let $F_2 = \langle x, y \rangle$ be the free group of rank $2$, and let $P\mathcal{S}(G) = \varprojlim_{j \ge 0} G / D^j(G)$ be the true prosoluble completion. There exist a countable subgroup $\Gamma \le P\mathcal{S}(F_2)$ containing the canonical image of $F_2$ and a homomorphism $\psi : F_2 \to \Gamma$ such that:

1. $\Gamma$ is **residually soluble**;
2. $\Gamma$ is **not isomorphic to any free group**;
3. for every $j \ge 0$ (in particular all $j \ge 1$), $\psi$ induces a group isomorphism $F_2 / D^j(F_2) \xrightarrow{\sim} \Gamma / D^j(\Gamma)$;
4. equivalently, $P\mathcal{S}(\psi) : P\mathcal{S}(F_2) \xrightarrow{\sim} P\mathcal{S}(\Gamma)$ is a group isomorphism.

The proof constructs a tower of right-ordered soluble Magnus-type groups $G_{m+1} = (\mathbb{Z}[G_m]^2) \rtimes G_m$, establishes the Fox fundamental identity and absence of zero-divisors in $\mathbb{Z}[G_m]$, and diagonalizes over all $(N, W) \in \mathbb{N} \times F_3$ using augmentation-1 commutator perturbations.

*Scope note:* Completely disjoint from open PR `#2344` (Problem 6.G).

## Files

- [`ProsolubleCompletion7C.lean`](ProsolubleCompletion7C.lean) — 3,207-line standalone pure Lean 4 (`Init`-only) formalization (`Prosoluble7C.problem_7C_resolution` depends only on `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (tower $G_0, G_1, G_2, G_3$, Fox identity, perturbation identities, diagonalization switch at $m = 2$, enumeration bijection, and Lean hygiene audit).
- [`REPORT.md`](REPORT.md) — complete proof and verification summary.

## Verification

```bash
lean ProsolubleCompletion7C.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.
