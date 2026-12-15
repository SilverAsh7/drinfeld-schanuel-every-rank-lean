# Schanuel-type theorems for Drinfeld modules of every rank at the infinite place

Companion repository for the preprint **Schanuel-type theorems for Drinfeld modules of every rank at the infinite place** (Version 1), Zenodo, DOI [10.5281/zenodo.25220329](https://doi.org/10.5281/zenodo.25220329).

Let $\phi$ be a Drinfeld $\mathbb{F}_q[T]$-module of rank $r\ge1$ over the algebraic closure $\overline{k}$ of $k=\mathbb{F}_q(\theta)$, with exponential $e_\phi$, period lattice $\Lambda_\phi$, and endomorphism field $E_\phi$ of degree $s$ over $k$, and let $\mathcal{P}_\phi$ be the field generated over $\overline{k}$ by its periods and quasi-periods. We prove that for all $u_1,\dots,u_n$ in $\mathbb{C}_\infty$, \[ \trdeg_k k\bigl(\mathcal{P}_\phi,u_1,\dots,u_n,e_\phi(u_1),\dots,e_\phi(u_n)\bigr) \ \ge\ \frac{r^2}{s}+\dim_{E_\phi}\frac{k\Lambda_\phi+\sum_iE_\phi u_i} {k\Lambda_\phi}, \] that the bound is sharp for every possible overlap of the $u_i$ with the rational period space $k\Lambda_\phi$, that the second term is multiplied by $r$ when the quasi-logarithms of the $u_i$ are adjoined, and that $\trdeg_kk(u,e_\phi(u))\ge\dim_{E_\phi}\sum_iE_\phi u_i$. The arguments may be transcendental and $E_\phi/k$ may be inseparable. In rank one these statements reduce to Denis's conjecture for the Carlitz module, which we proved in earlier work; the content of this paper is the case $r\ge2$. We give the rank-two statements with the quasi-logarithms in projected form, and we prove that the iterated values of the exponential and of the quasi-periodic functions at algebraic points form an algebraically independent family over the field of logarithms of algebraic points. For a finite family of Drinfeld modules the naive count $\sum_ir_i^2/s_i$ is false, for two different reasons; we give the two counterexamples and prove the sharp inequality whose pure term is the dimension $g_*$ of the Zariski closure of the $T$-adic Galois image of the family. For pairwise non-isogenous modules without extra endomorphisms, $g_*=1+\sum_i(r_i^2-1)$. The proofs compute the transcendence degree of the Anderson generating functions of arbitrary arguments by Kummer theory at the prime $T$, over finitely generated fields, and pass from functions to numbers by the Frobenius incidence formula. With the same method and the open image theorem of Pink we prove a modular Schanuel inequality and a modular Lindemann--Weierstrass theorem for the Drinfeld modular function $j$ and its Hasse derivatives at several points.  Version 1 (14 December 2026).

## Contents

| Folder | What | Licence |
|---|---|---|
| `paper/` | the posted LaTeX source and PDF, identical to the Zenodo record | CC BY 4.0 |
| `lean/` | the Lean 4 / Mathlib formalization, added as it compiles | Apache-2.0 |

## Formalization status

Honest status, updated as work lands. "Stated" means the statement compiles with `sorry`; "proved" means kernel-checked on the standard axioms; "audited" means the statement has passed an independent blind read-back and statement audit.

| Results in the paper | Stated in Lean | Proved | Audited |
|---|---|---|---|
| all numbered results | in progress | in progress | not yet |

The paper itself makes no claim of formalization; Version 1 is a preprint and has not been peer reviewed.

## Citation

Cite the paper by its DOI, 10.5281/zenodo.25220329. See `CITATION.cff`.

Copyright (c) 2026 Willamette Lab under Supercompensation.
