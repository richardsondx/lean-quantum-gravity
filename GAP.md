# GAP, lean-quantum-gravity

One line per unproved hypothesis. Each line names a paper and a theorem, or the word open.

- G1: Five-region holographic entropy inequalities for time-dependent bulks. Source: open. Status: stated in Lean as a recorded schema form, HolographicEntropyStatement, with `EntropyClass` as a parameter, not proved. Commons id: PC-000038.
- G2: New facets of the seven-party holographic entropy cone, as a bench proof class. Source: open. Status: stated in Lean as a recorded schema form, HolographicEntropyConeStatement, with `ConeClass` as a parameter, not proved. Bench id: hec-7party.
- G3: Graph realizations of three six-party mystery entropy rays, as a bench proof class. Source: open. Status: stated in Lean as a recorded schema form, EntropyRayStatement, with `RayClass` as a parameter, not proved. Bench id: rep-p3-holographic-6party-v2.
- G4: The black hole information paradox. Source: open. Status: stated in Lean as a recorded schema form, BlackHoleInformationStatement, with `InfoClass` as a parameter, not proved. Commons id: PC-000005.
- G5: The firewall paradox for an old evaporating black hole, and holographic duals for de Sitter and asymptotically flat gravity. Source: open. Status: not built here. Commons ids: PC-000006, PC-000010.
- G6: Canonical quantum gravity dynamics: how physical evolution emerges, and Hamiltonian dynamics and physical states in canonical loop quantum gravity. Source: open. Status: not built here. Commons ids: PC-000012, PC-000041.
- G7: The link from the recorded algebra of this file to the gravity layer: spacetime metrics and horizons as geometric objects, and the entropy functionals of regions. Source: open in Lean. The geometry and PDE floor of this program and its Kerr library hold the recorded geometry and Kerr layers and are named as background. The recorded class is proved in this file. The gravity layer is not built here.

## Non-claims

- This library proves recorded algebra in the problem-level class: entropy bound positivity, doubling, and additivity in the energy, horizon area scale nonnegativity, its value at radius 2, and its factor 4 growth, entropy density positivity and doubling, and Page fraction positivity and its value at the Page time.
- It states the holographic entropy inequality class, the holographic entropy cone class, the entropy ray realization class, and the black hole information class as recorded schema forms. It does not prove them.
- It does not build an entropy inequality, a cone facet, a ray realization, or an information result.
- It does not rebuild any Physlib field. Physlib holds no quantum gravity file. It does not rebuild the floor or Kerr libraries of this program, which hold the geometry layers.
