# lean-quantum-gravity

[![Lean](https://github.com/richardsondx/lean-quantum-gravity/actions/workflows/lean.yml/badge.svg)](https://github.com/richardsondx/lean-quantum-gravity/actions/workflows/lean.yml)
[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue)](https://github.com/leanprover/lean4/releases/tag/v4.36.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


Quantum gravity and holography in Lean. The library builds the recorded problem-level layer of quantum gravity: the holographic entropy bound value is recorded as 2 * e * r, the horizon area scale as r^2, the entropy density as s / a, and the Page fraction as t / tp. It proves entropy bound positivity, doubling, and additivity in the energy, horizon area scale nonnegativity, its value at radius 2, and its factor 4 growth, entropy density positivity and doubling, and Page fraction positivity and its value at the Page time. It states the holographic entropy inequality class, the holographic entropy cone class, the entropy ray realization class, and the black hole information class as recorded schema forms with named parameters. No entropy inequality, cone facet, ray realization, or information result of that layer is proved. Lean checks every theorem.

## Part of Physics in Lean

This project is part of [Physics in Lean](https://github.com/richardsondx/physics-in-lean). Physics in Lean builds the Lean libraries that physics needs. Lean checks every definition in the program.

## Where it sits

| **UPSTREAM** · [Mathlib](https://github.com/leanprover-community/mathlib4) ↑ |
| --- |
| Mathlib gives the base: manifolds, analysis, and algebra. This project builds on that base. |
| **THIS PROJECT** |
| A Tier 1 pilot. It builds on Mathlib v4.36.0. It states its problems at the level of the recorded problem-level class: entropy bound algebra, area scale algebra, and Page fraction algebra, with the quantum gravity layer as recorded schema forms. Physlib holds zero files on holography, quantum gravity, entropy cones, and black hole information. This pilot builds the missing problem-level layer only. The geometry and PDE floor of this program and its Kerr library are named as background: they hold the recorded geometry and Kerr layers, on which this layer sits. |
| **ADJACENT** · [Physlib](https://github.com/leanprover-community/physlib) → · [CSLib](https://github.com/leanprover/cslib) → |
| Physlib is the community physics library in Lean. CSLib is the community computer science library in Lean. This project is separate from both. Physlib holds no holography, no quantum gravity, no entropy cone, and no black hole information content. This library builds the recorded quantum gravity layer, which no Physlib folder holds. The floor and Kerr libraries of this program hold the geometry layers beneath it. The layers are separate. |

## Status

Pilot done. Tier 1, 2 Dec 2026, independent checker verdict v01.

Audit, 2 Dec 2026: holography 0 files in Physlib, 0 in Mathlib. Holographic 0 and 0. Quantum gravity 0 and 0. Entropy cone 0 and 0. Black hole information 0 and 0. Bekenstein 0 and 0. Loop quantum 0 and 0. AdS/CFT 0 and 0. No Physlib or Mathlib file holds a holographic entropy bound, an entropy cone, or a Page fraction.

## What Lean has checked

Ten named theorems, all inside the axiom allowlist. Each one depends on exactly these axioms: propext, Classical.choice, Quot.sound.

- `entropyBound_pos` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the entropy bound value is positive at positive data. The positivity of e and of r are hypotheses of the theorem.
- `entropyBound_double_e` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): doubling the energy doubles the entropy bound value.
- `entropyBound_add_e` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the entropy bound value is additive in the energy.
- `areaScale_nonneg` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the horizon area scale is nonnegative at all data.
- `areaScale_two` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the horizon area scale at radius 2 is 4.
- `areaScale_double` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): doubling the radius multiplies the horizon area scale by 4.
- `entropyDensity_pos` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the entropy density is positive at positive data. The positivity of s and of a are hypotheses of the theorem.
- `entropyDensity_double_s` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): doubling the entropy doubles the entropy density. The area is nonzero, a hypothesis of the theorem.
- `pageFraction_pos` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the Page fraction is positive at positive data. The positivity of t and of tp are hypotheses of the theorem.
- `pageFraction_self` in [lean/QuantumGravity.lean](lean/QuantumGravity.lean): the Page fraction at the Page time is 1. The Page time is nonzero, a hypothesis of the theorem.

Four statements sit in the same file, stated and not proved:

- `HolographicEntropyStatement`: a recorded schema form of the holographic entropy inequality class, Commons PC-000038. `EntropyClass` is a parameter that marks a value as a five-region holographic entropy combination value for a time-dependent bulk in the recorded class. The schema says a positive value exists in the recorded class.
- `HolographicEntropyConeStatement`: a recorded schema form of the holographic entropy cone class, bench task hec-7party. `ConeClass` is a parameter that marks a value as a facet value of the seven-party holographic entropy cone in the recorded class. The schema says a positive value exists in the recorded class.
- `EntropyRayStatement`: a recorded schema form of the entropy ray realization class, bench task rep-p3-holographic-6party-v2. `RayClass` is a parameter that marks a value as a graph realization value of a six-party entropy ray in the recorded class. The schema says a positive value exists in the recorded class.
- `BlackHoleInformationStatement`: a recorded schema form of the black hole information class, Commons PC-000005. `InfoClass` is a parameter that marks a value as an information value of an evaporating black hole in the recorded class. The schema says a positive value exists in the recorded class.

Lean exits 0, no sorry, no admit.

## What this project covers

- The recorded entropy bound class: bound positivity, doubling, and additivity in the energy.
- The recorded area class: horizon area scale nonnegativity, its value at radius 2, and its factor 4 growth.
- The recorded entropy density and Page class: density positivity and doubling, Page fraction positivity and its value at the Page time.
- Recorded schema forms, in Lean, of the holographic entropy inequality class, the holographic entropy cone class, the entropy ray realization class, and the black hole information class.

## What this project does not claim

- It does not prove a holographic entropy inequality and it does not build an entropy cone facet.
- It does not realize an entropy ray and it does not settle the black hole information paradox.
- It does not build a spacetime metric, a horizon, or an entropy functional.
- It does not rebuild the floor or Kerr libraries of this program. Those libraries hold the geometry layers.

Those items stay open. See [GAP.md](GAP.md).

## How to build and check it

Baseline: Lean v4.36.0, Mathlib v4.36.0.

```bash
lake build QuantumGravity
```

Exit 0, no sorry. The check script in the expansion kit compiles lean/QuantumGravity.lean against the pinned Mathlib and prints the axioms.

Every file must pass with exit 0. Every file must have no sorry. Every file may use only three axioms: propext, Classical.choice, and Quot.sound.

## The rules

- Every item needs Lean exit 0, no sorry, and only three axioms: propext, Classical.choice, and Quot.sound.
- A definition with no theorem is a definition. We label a theorem about algebra as algebra.
- We claim no proof unless Lean checks it. Each gap file lists every hypothesis with no Lean proof. For each one, it names the paper and theorem that prove it in mathematics. If no paper proves it, the file says `open`.
- AI tools draft the Lean code. Lean checks every claim. An independent judge pass checks each claim against the files. A human approves each push.

## Prior work

Physlib holds no holography, quantum gravity, entropy cone, or black hole information content. Mathlib holds none of these topics. The floor and Kerr libraries of this program hold the geometry layers beneath this one. This project builds the recorded problem-level class and proves its first theorems. The audit is in the expansion run workspace, file evidence/audit-t4.txt.

## Citing the project

To cite this library, use:

```bibtex
@misc{lean-quantum-gravity,
  author = {Dackam, Richardson and the Physics in Lean community},
  title = {lean-quantum-gravity: Quantum gravity and holography in Lean},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/richardsondx/lean-quantum-gravity}},
}
```

Cite the hub for the program as a whole. Cite this repo for this library only.

## Author

Richardson Dackam, independent researcher, Toronto, Canada.
LinkedIn: https://linkedin.com/in/richardsondx
X: https://x.com/RichardsonDx

## License

MIT. See LICENSE.
