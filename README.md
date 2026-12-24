# An area inequality for two static horizons with matter, near the Schwarzschild-de Sitter and Nariai solutions

**Arhan Canli** (Quantavane). Preprint, version 1.2, 24 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

## The question
For the Schwarzschild-de Sitter solution the areas of the black hole horizon and of the cosmological horizon satisfy A_b + A_c + √(A_b A_c) = 12π/Λ. With matter one would expect

(A) A_b + A_c + √(A_b A_c) ≤ 12π/Λ.

For time symmetric initial data this is false, [also without further minimal surfaces](https://github.com/arhancanli/quantavane-horizon-area-counterexample). In those examples nothing holds the matter in place. What is left of (A) in equilibrium?

## The result
**Theorem 1.** (A) holds for every static state on S² × [0,1] that is close (in C⁸) to one of the static states with equality that we know, if the matter obeys the null energy condition and the energy density is nonnegative on the larger horizon. These models are
- (a) the Schwarzschild-de Sitter solutions of every mass,
- (b) the Nariai slice,
- (c) the products S² × [0,ℓ] with a lapse V(s), V'' + ΛV ≥ 0 and not identically zero.

No symmetry is assumed, and the energy density may be negative between the horizons. If Λ A_c > 4π, equality holds only for Schwarzschild-de Sitter. Static states are defined here by smoothness across the axis of the Euclidean metric V²dθ² + g. This is narrower than in [the paper on area bounds](https://github.com/arhancanli/quantavane-horizon-area-bound).

**Proposition 2.** Under the same two conditions on the matter, close to a model or not, (A) holds if Λ ∫V ≥ κ_c A_c · 2(1+q+q²)/(2+q), q = √(A_b/A_c). This is sufficient, not necessary. All Schwarzschild-de Sitter states have equality in it.

**Proposition 3.** The de Sitter C-metric with one black hole held by a string satisfies (A) strictly, with an explicit margin. The string obeys the energy condition only as a measure, so this state is outside the smooth class of Theorem 1.

## What was known
- First order, for nonnegative density: the first law of event horizons (G. W. Gibbons, S. W. Hawking, Phys. Rev. D 15 (1977) 2738).
- Vacuum, near (a): in substance P. Hintz ([arXiv:1702.05239](https://arxiv.org/abs/1702.05239), Theorem 1.1 and page 4).
- The linear perturbations: H. Kodama ([arXiv:hep-th/0403239](https://arxiv.org/abs/hep-th/0403239), Theorem 1); with fixed surface gravities and axial symmetry S. McCormick ([arXiv:2612.13691](https://arxiv.org/abs/2612.13691), Theorem 4.2). For the round S² × S²: N. Koiso, and Besse's book, Chapter 12.
- The areas of the C-metric with a string: O. Dias, J. Lemos ([arXiv:hep-th/0310068](https://arxiv.org/abs/hep-th/0310068), (80), (84) and (88)).
- Spherical symmetry: R. A. Mittermeier ([Zenodo 24971805](https://doi.org/10.5281/zenodo.24971805), Theorem 1.1).
- Negative cosmological constant, small perturbations: L. Ambrozio ([arXiv:1402.4317](https://arxiv.org/abs/1402.4317)).

What is added: the sign from the null energy condition alone, the control of the second order terms by the matter, and the Nariai limit.

## What is not shown
- States far from the models, under the conditions of this paper: open. We know of no static counterexample. If the matter obeys the dominant energy condition, which is stronger, (A) holds for all static states on S² × [0,1], near a model or not: this is Theorem 1 of the later paper [quantavane-horizon-area-law-matter](https://github.com/arhancanli/quantavane-horizon-area-law-matter).
- Very small black holes, uniformly in the mass.
- Concentrated matter near (a) and (b): shells, strings, small bodies.
- More than two horizons, rotating states, degenerate horizons, data that are not in equilibrium.

## Programs
Python 3.9 or newer with numpy and sympy. Each program ends with one RESULT line and contains controls: wrong formulas that it has to reject.

| Program | What it tests |
|---|---|
| `algebra.py` | exact: the positive field of Lemma 5, surface gravities, Proposition 2, the C-metric and its margin, the first variation for Reissner-Nordström-de Sitter |
| `identities.py` | exact, at random rational points: div S = ½ V dR and the evolution formulas behind Lemma 9 |
| `lemma_f.py` | floating point: the identity of Lemma 9 on a foliation without spherical symmetry |
| `modes.py` | exact: derivation of the perturbation equations of Lemma 7 (a few minutes) |
| `static_modes.py` | exact, at one point, l = 2 and 3: the same equations by another route |

    cd programs && ./run_and_check.sh python3 algebra.py

Apart from the derivation of the equations in Lemma 7, whose content is Kodama's theorem, no proof depends on a program. The paper compiles with any LaTeX: `pdflatex main.tex` twice.

## Versions
- 1.1 (24 December 2026): pointer to [quantavane-horizon-area-law-matter](https://github.com/arhancanli/quantavane-horizon-area-law-matter), where (A) is proved under the dominant energy condition. No result has changed.
- 1.2 (24 December 2026): credit to G. W. Gibbons ([arXiv:hep-th/9809167](https://arxiv.org/abs/hep-th/9809167), (44)) for the inequality on time symmetric slices, if an inverse mean curvature flow exists; overlooked before.
- 1.0 (24 December 2026).

## Status
Not peer reviewed, and nobody outside the project has checked it. The proofs have not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proof, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
