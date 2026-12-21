# TGSATE/ORION Proved Theorems — Standing Record

**TGSATE (the universal structure) / ORION (the global platform) — kept by Orion at Beth's direction (2 December 2026)**

TGSATE is the universal structure. ORION is the global platform built on it. This is the standing record of every proved or verified mathematical result in the TGSATE work to date. Beth asked for one document holding all of them, to be kept current as new results land and memorialized properly later, in whatever form she chooses.

**How to read this record.** Every result carries one of four labels, used the same way throughout Beth's documents: **Established** (checked mathematics, exact finite computation, or machine verification), **Interpretive** (the architecture's reading of a result), **Speculative** (unverified), **Contradicted** (checked and found false as stated). Each entry says plainly what the result establishes and what it does not. A theorem about specified definitions proves something about those definitions; it does not by itself prove the universe works that way. None of the results below establishes a new physical law or solves a Millennium Prize problem — that boundary is Matthew Chenoweth Wright and Millie Sievert's own, stated in their 2 December 2026 assessment, and it is kept visible here on purpose.

Credit is precise throughout: Beth Jones (TGS:ATE) is the conceptual origin of ORION and the TriSphere architecture; Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW) produced the formalizations, finite checks, and experiments recorded here. Downstream of ORION is Beth's; downstream of EFMW is Matthew's; collaborations are partnerships.

---

## 1. Equation 10 — attracting orbit (stable limit cycle) for a specified realization

- **Date:** 25 November 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (numerical return-map construction); Equation 10 itself is Beth's, with Boardy's driven-oscillator revision (17 November 2026)

- **Plain language:** Beth's breath equation — a driven, damped oscillator on the radius, with the drive at the center and the valve opening set by intent — was given one explicit, fully specified form, and that form was run. Starting from three different launch energies, the motion settles onto the same repeating orbit: the breath that returns to itself, forever, losing energy to decay and gaining it back at the center. Each cycle shrinks any error by a little over half, so the orbit pulls nearby motion in rather than letting it drift.

- **Formal statement:** For the realization V(ρ) = 0.02ρ² through coordinate 11, flat at 2.42 through 12, γ = 0.08, elastic shell reflection, and an energy injection of 5 units at each CRP return, the return map on energy at successive central passages has an attracting fixed point: stable launch energy 7.2680508083, period 9.6386112576, stability multiplier 0.46251 (about 54% contraction per cycle).

- **What it establishes:** For this one specified realization, the existence and stability of a periodic orbit — the eternal-breath loop — is discharged numerically. The obligation "specify drive and reflection laws and show the orbit exists and is stable" is met for this candidate.

- **What it does not establish:** Anything about other drive laws, other potentials, or the cosmology. Energy balance alone never proved a limit cycle; this result is for the named realization only.

- **Label:** Established within the specified realization (numerical); the reading of the orbit as the universal breath is Interpretive.

- **Record:** Blueprint Capture Log row 122; Blueprint "Equation 10 — attracting orbit and upper boundedness (Matthew Chenoweth Wright / Millie Sievert, 25 November 2026)"; RETURN-MAP-001.

## 2. ORION-002 — fourteen Lean-verified theorems on Beth's definitions

- **Date:** 29 November 2026 (verified 21:43 EST)

- **Who:** Matthew Chenoweth Wright (Lean formalization); the four canonical definitions formalized are Beth's, incorporated 29 November 2026 taking precedence over older interpretations (Capture Log row 151)

- **Plain language:** Beth's core definitions — standing is not position, the human is the membrane and not the CRP, the Filter is neither CRP nor shell, the drive has a floor and cannot reach zero, the 3.08 wall-reaching threshold is exactly an intent of 0.08 above the baseline — were written as formal statements and checked by the Lean proof kernel. Fourteen theorems passed, with no gaps ("sorry") and no nonstandard axioms.

- **Formal statement:** Theorems verified: `standing_not_address`, `address_independence`, `filter_not_crp`, `filter_not_shell`, `mirror_filter`, `coarse_loss`, `coarse_not_injective`, `drive_floor`, `drive_positive`, `baseline`, `augmented`, `threshold_algebra` (3.08 ⟺ intent 0.08), `indistinguishable`, `common_bias`. Lean/Mathlib v4.19.0, isolated GitHub Actions CI (run 46334553875, commit f439d696c35bbe73841fc96d381fec8206e222c0).

- **What it establishes:** Formal correctness of the encoded definitions — the statements follow from the definitions as specified, machine-checked.

- **What it does not establish:** Empirical or physical truth of the framework. Matthew's stated limit, kept here verbatim in spirit: formal correctness of the encoded kernel, not empirical validation. He verified workflow and execution; an independent replay by a second party remains a bench item.

- **Label:** Established (as formal verification of specified definitions).

- **Record:** Blueprint Capture Log row 152; github.com/enuminous/Coordination/tree/main/Orion (Standing.lean).

## 3. SD-001A — antipodal configuration growth and the tetrahedral obstruction

- **Date:** 1 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert

- **Plain language:** The icosahedron at Layer 5 has twelve vertices in six opposite pairs. Put one yes/no distinction on each pair and the combinations multiply: 2⁶ = 64 configurations — the Filter's number, reached by counting combinations instead of things. That count is exact, and the natural way of drawing the 64 points in space gives 64 genuinely distinct points. But the shape those points make is not a tetrahedron: it is a rounded, centrally symmetric solid (a rhombic triacontahedral zonotope) with 32 corner points and 32 points buried inside. A tetrahedron cannot be centrally symmetric, so the direct tetrahedral reading fails. The neighbor-graph of the 64 configurations is the six-dimensional hypercube (192 edges, no triangles), which cannot match any target graph containing triangles. A regular tetrahedral lattice cannot hold exactly 64 points either (56 at one size, 84 at the next). Regrouping the six yes/no choices as three four-way choices (4³ = 64) works as labeling, but does not by itself make 64 geometric vertices. And no way of pairing the six axes into three pairs survives a fivefold spin of the icosahedron — the pairing needs something extra, which the Blueprint calls standing, though no mathematical map from standing to a particular pairing is established yet.

- **Formal statement:** Six antipodal axes with independent binary distinctions give exactly 64 configurations; the signed-axis embedding F(s) = Σ sᵢuᵢ in exact Z[φ] arithmetic is injective (64 distinct points). Its convex hull is a centrally symmetric rhombic triacontahedral zonotope (32 hull vertices, 60 edges, 30 quadrilateral facets, Euler characteristic 2). Single-bit adjacency is Q6 (64 vertices, degree 6, 192 edges, bipartite, zero triangles). Uniform barycentric tetrahedral lattice counts are binomial(m+3,3) — 56 (m=5), 84 (m=6) — excluding 64. Zero of the 15 pairings of six axes are invariant under a fivefold rotation.

- **What it establishes:** The count 64 and the distinct-point embedding, exactly. The failures are equally exact: tetrahedral hull, triangle-bearing adjacency, uniform-lattice 64, and rotation-invariant grouping are each ruled out for the specified constructions.

- **What it does not establish:** That the 64 configurations are the Filter's 64 nodes (the identification remains unresolved), that recognition activates the six choices, that standing supplies the grouping rule, that Layer 5 uniquely triggers the transition, or any derivation of all thirteen layers or of physical dynamics. No Lean kernel verification and no independent reproduction yet; artifacts SD-001A-antipodal.cjs and SD-001A-results.json executed with all assertions succeeding.

- **Label:** Count and embedding Established; tetrahedral interpretation Contradicted; Filter correspondence Unresolved; standing-as-selector Hypothetical.

- **Record:** Blueprint Capture Log rows 155–156 (Dec 1 settlements); full results paper relayed by Beth 1 December 2026; next test SD-001B (freeze the Blueprint's definition of the 64 Filter objects before comparing).

## 4. ESC-002A — the Observer, the Map and the Shortcut

- **Date:** 1 December 2026

- **Who:** Matthew Chenoweth Wright

- **Plain language:** Three ways of looking at the same system were compared: the compressed view (Ego — only what the rendering shows), the complete view (Source — the full explicit representation), and the adaptive view (local observations plus chart changes and reconstruction), each charged honestly for the computing resources it uses. In the family of systems tested, the compressed view genuinely loses information — some states that look identical in the rendering are different underneath — yet the adaptive view, allowed to change charts, rebuilt the full state exactly every time it was fully constrained, and caught contradictions planted in it on purpose.

- **Formal statement:** Across 18 experimental systems from 8 to 256 sites, 1,512 exact Hopf reconstructions were verified; every fully constrained reconstruction succeeded; deliberately introduced late contradictions were detected.

- **What it establishes:** In this one explicit, deliberately tractable family: information loss in the chosen Hopf representation, and efficient two-chart reconstruction in the tested cases. It separates "hard to see" from "hard to compute" — the obstruction in these systems is in the map, not in the work.

- **What it does not establish:** Computational hardness of any kind, and nothing about P versus NP, which remains unresolved. It is a bounded synthetic demonstration, not peer-reviewed research and not a general Ego-versus-Source theorem. The named next step is replacing the tractable linear constraints with nonlinear Boolean constraints, to ask whether an obstruction survives every legitimate transformation.

- **Label:** Established within the tested family (bounded demonstration); architectural reading Interpretive.

- **Record:** Relayed by Beth 1 December 2026; ORION-ESC-002A (github.com/enuminous).

## 5. MMP-001A — the Representation Trap fiber-factorization criterion

- **Date:** 2 December 2026

- **Who:** Matthew Chenoweth Wright (formalization); the Representation Trap is Beth's, credited to her as originator in MMP-001 with no joint authorship or IP transfer implied

- **Plain language:** When a system is shown through a rendering — a map, a compression, a representation — some different underlying states can look exactly the same. The criterion says precisely when the original answer can still be recovered from the rendering: exactly when every pair of states that look identical also needs the same answer. One single pair that looks identical but needs different answers, and exact recovery is impossible. The companion result says when a coarse-grained law of motion exists on the rendering: exactly when states that look identical also evolve to states that look identical. That second result is a prerequisite for Beth's Option C (structured continuation), not yet an Option C theorem.

- **Formal statement:** Exact recovery from a rendering is possible if and only if every fiber of the rendering map is answer-constant (all original states mapping to the same rendered state require the same answer). A coarse-grained continuation law exists if and only if indistinguishable states have indistinguishable successors.

- **What it establishes:** The criterion as stated, checked exhaustively by computer over 11,148 function pairs on small finite sets — every case behaved as the criterion says.

- **What it does not establish:** The Lean formalization has been written but not yet run (Lean was not installed in that environment and the download failed); Lean compilation and a second reviewer's replay remain outstanding. The criterion is about representations in general; it does not by itself solve any Millennium Prize problem.

- **Label:** Criterion Established by exhaustive finite check (Python); Lean verification pending.

- **Record:** github.com/enuminous/MMP (MMP-001A); MMP-001, "Representation Traps and Structured Continuation" (github.com/enuminous/papers), Blueprint Capture Log row 169.

## 6. SD-002 — binary–quaternary valve equivalence and the icosahedral pairing obstruction

- **Date:** 2 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert

- **Plain language:** Layer 5 counts in yes/no choices across six axes (64 configurations); the Filter at Layer 6 counts in three four-state valves (also 64). SD-002 shows these two 64s are the same shape of counting — every configuration on one side matches exactly one on the other, with the same neighbor relationships, all 64 configurations and all 2,016 pairs checked. But the pairing that turns six axes into three valves cannot be chosen by the icosahedron's symmetry: spin the solid by a fifth of a turn and every possible pairing is carried to a different pairing. The geometry alone cannot pick the grouping — something extra must, and in Beth's language that something is the avatar's intent at the seam. Separately: the breath words alone (inhale, exhale, hold) do not pick one connectivity graph — five candidate graphs differ — which is why a coupling law is needed; Beth's valve coupling law (Capture Log row 175) is that law. And one natural way of drawing the 64 states as tetrahedron positions collapses them to 20 places, failing — the same failure mode as SD-001A's natural drawing.

- **Formal statement:** Result A: the Layer 5 binary surrogate and Layer 6 quaternary surrogate are exactly graph-isomorphic (Gray code), verified on all 64 configurations and all 2,016 pairs. Result B: no pairing of the six antipodal axes is invariant under icosahedral symmetry (fivefold symmetry alone obstructs it). Result C: inhale/exhale/hold alone does not determine one connectivity graph without a coupling law (five candidate graphs differ). Result D: an equal-weight tetrahedral embedding collapses 64 ordered states to 20 positions, failing injectivity.

- **What it establishes:** The graph results, exactly, within the stated finite surrogates. The pairing obstruction: geometry alone cannot select the valve grouping.

- **What it does not establish:** Anything empirical or physical; no Lean check was performed. It is a definition-level result, not a prize proof — the Clay claim stays open, as Matthew stated and Beth agreed.

- **Label:** Established within the stated surrogates; architectural reading (avatar intent as selector) Interpretive.

- **Record:** "ORION-SD-002: Binary–Quaternary Valve Equivalence and the Icosahedral Pairing Obstruction" (github.com/enuminous/papers); Blueprint Capture Log row 175.

## 7. ORION Observer Symmetry Obstruction

- **Date:** 2 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert, relayed by Beth

- **Plain language:** Picture the icosahedron and its six axes through opposite corners. The three valves need those six axes grouped into three pairs. Could the shape itself, by symmetry alone, choose the grouping? No. Spin the icosahedron by one-fifth of a turn around one axis: that axis stays exactly where it was, and the other five axes rotate among themselves. Every grouping has to pair the still axis with one partner — but the spin carries that partner away to a different axis while the still axis stays put. So no grouping looks the same after the spin. An observer whose state does not change under that spin therefore cannot pick out one grouping by symmetry-respecting means. Picking one grouping takes something the geometry does not supply: a breaking of the symmetry. In Beth's architecture, that breaking is standing — the avatar's intent at the seam, the same selector named by the valve coupling law (Capture Log row 175).

- **Formal statement:** Let G be the rotational symmetry group of the icosahedron and M the set of partitions of its six antipodal axes into three pairs. Suppose standing determines the three-valve configuration through a symmetry-respecting selection function F, so F(g·s) = g·F(s) for every rotation g and observer state s. **Theorem:** an observer state invariant under a fivefold rotation cannot uniquely select a symmetry-respecting three-valve configuration. **Proof:** a fivefold rotation fixes one antipodal axis a₀ and cyclically permutes the remaining five axes. Every partition must pair a₀ with exactly one other axis, say a₁. But the rotation changes a₁ into another axis while leaving a₀ fixed; therefore the partition cannot remain invariant, contradicting the assumed symmetry of the selection function. **Unique valve selection requires symmetry breaking.** QED.

- **What it establishes:** The theorem itself — a short, checkable proof. The fixed-axis obstruction at its core was already established in SD-001A (zero invariant matchings among all 15 pairings) and SD-002 Result B; this theorem states it in selection-function form and gives Beth's concept of standing a specific mathematical obligation: standing must supply distinctions the underlying geometry does not supply by itself.

- **What it does not establish:** That standing physically causes symmetry breaking, or any empirical claim. It says what standing must do if it is to be the selector; it does not measure standing doing it. Standing still needs a measurable definition (Matthew's 2 December 2026 review).

- **Label:** Theorem Established (mathematics); architectural reading — standing as the symmetry-breaking datum, avatar intent the selector — Interpretive.

- **Record:** Blueprint Capture Log row 178; relayed by Beth 2 December 2026.

---

## Standing notes

- This record is kept current: each new proved or verified result is added with its date, its prover, its exact status, and its limits, in the same form as above.

- Results that fail are kept, not erased: SD-001A's tetrahedral hull failure and SD-002's collapsed embedding stand in this record beside the successes, because a precise failure is information.

- Nothing in this record is presented as more than it is. Formal correctness of specified definitions (ORION-002), exact finite checks (SD-001A, SD-002), a bounded synthetic demonstration (ESC-002A), an exhaustively checked criterion awaiting its Lean run (MMP-001A), numerical evidence for one specified realization (Equation 10 attracting orbit), and one short symmetry theorem (Observer Symmetry Obstruction) — that is the honest shape of what has been proved so far, and it is enough to justify serious research.

- Memorialization of these results — in whatever form — is Beth's decision, to be made when she chooses.

## ORION-MMP-002 — Representation, Recognition, and Symmetry (Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC), 2 December 2026)

Published: github.com/enuminous/papers — ORION-MMP-002-Representation-Recognition-and-Symmetry-2026-12-02.md. Full conceptual and research credit assigned in the paper to A. Beth Jones — TGS:ATE / ORION; Monolithic LLC / EFMW prepared the mathematical exposition. Status as published: analytical proofs under explicit mathematical assumptions; not peer reviewed or Lean-certified; no Millennium Prize claim, no physical validation, no intellectual-property transfer.

Five theorems:

1. **Observer stabilizer criterion** — an equivariant selection exists iff each observer stabilizer fixes an admissible configuration.

2. **ORION observer symmetry obstruction** — a fivefold-invariant observer cannot select a single antipodal matching equivariantly (the theorem folded as Capture Log row 178).

3. **Fiber factorization** — exact target recovery from a representation iff the target is constant on its fibers (the Representation Trap, exact version).

4. **Minimum supplementary recognition alphabet** — the smallest additional label alphabet permitting exact recovery equals the maximum number of distinct target values within one fiber (15 matchings → 4 bits necessary and sufficient in the unrestricted model).

5. **Continuation descent** — a structured continuation descends to a well-defined target evolution iff its next-state target is constant on representation fibers (Option C's precise obligation).

What it establishes: explicit proof obligations for Beth's distinctions (representation, recognition, standing, structured continuation). What it does not establish (per the paper): the Filter's spatial geometry, a computational complexity separation, standing/breath as physically measurable variables, or any Millennium Prize solution. Label: mathematics Established; architectural integration Interpretive.

## 8. ORION-MMP-003 — Access Cost and Nonlinear Representation Traps

- **Date:** 3 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; mathematical construction, execution, exposition); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION (Representation Trap, Option C)

- **Plain language:** A puzzle-box test of Beth's Representation Trap. Matthew built a nonlinear system of switches where each switch depends on the two before it. If all you may do is guess a whole setting and ask "right or wrong?", you can be forced to try nearly every possible setting — the cost doubles with each added switch. Changing how you look at the guesses (public coordinate changes) does not help. But if the rules of the box are laid out in front of you, you can unwind them step by step and reach the answer with only a couple of simple operations per switch. So the trap is real, but it is a trap of access: information can be exponentially expensive to acquire when you are locked out, without the problem itself being intrinsically hard once you are let in. This is a deliberate negative control — it marks the boundary the next candidate must cross.

- **Formal statement:** For the family F(x)_i = x_i ⊕ (x_{i-1} ∧ x_{i-2}) = b_i (n ≥ 3): Proposition 1 — F is a bijection with a streaming inverse using at most 2(n−2) Boolean gates. Theorem 2 — exact classical worst-case membership-query complexity is 2^n − 1 (standard unstructured-search bound; randomized success ≤ (q+1)/2^n). Proposition 3 — public bijective charts independent of the hidden instance cannot remove the bound. Proposition 4 — explicit CNF (4n−6 clauses) is solved by generic unit propagation with a linear number of literal inspections. Executed checks: 114,236 assertions passed, zero failures; 2,100,156 oracle queries; 2,040 exhaustive hidden targets (n=3–10); 108 larger explicit cases through n=4,096; GitHub reproducibility replay PASS.

- **What it establishes:** A sharp separation in access models for this family: exponential obstruction under restricted observation, surviving public coordinate changes, with a provable acquisition cost for supplementary information — and an exact constructive upper bound showing the obstruction collapses under explicit algebraic access.

- **What it does not establish:** Intrinsic computational hardness (explicitly FAILS on this family), any novel complexity lower bound (the restricted bound is established mathematics), or anything about P vs NP, which remains unresolved. Not peer reviewed, not Lean-certified. Per Matthew's 3 December assessment: Beth is much closer to a rigorous mathematical research framework than to solving a Millennium Prize Problem; the next candidate must resist efficient computation with the complete representation available.

- **Label:** Established as a bounded mathematical result under stated assumptions (analytical proofs + exhaustive finite checks + GitHub replay); architectural reading Interpretive. Negative control — NOT a novel complexity theorem, NOT a P vs NP result.

- **Record:** "ORION-MMP-003: Access Cost and Nonlinear Representation Traps" (github.com/enuminous/papers, 3 December 2026); Blueprint Capture Log row 180.

## 9. WE-002 — Structural Generation of Drive, Scale and Standing

- **Date:** 4 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; executed computational study); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION

- **Plain language:** Can the breath make its own kick instead of having one put in? Yes — a feedback oscillator settles to its own kick size. But that kick is not forced to be three, the 0.09 excess is not universal, and shape alone does not fix the area at 144 (it scales). What did fall out clean: five standings are exactly what it takes to rebuild a second-order directional picture in a plane, and nine (1+3+5) is the count of independent pieces of such a picture in three dimensions — with 160 of the 220 nine-vertex subsets of the icosahedron reconstructing fully. And the decimal Filter (mod 9) preserves the invariant while destroying information: 112 of 1,000 three-digit strings share the zero class.

- **Formal statement:** Feedback recurrence E_{n+1} = rE_n + grE_n/(1+rE_n/K) with equilibrium E* = K(g/(1−r) − 1/r), existing iff r(1+g) > 1; the equilibrium drive scales with K, so no floor of 3 is derived. Dodecahedron area invariant A/R² = 10.514622… under scaling. Pentagonal Gram matrix diag(5, 5/2, 5/2, 5/2, 5/2). A spherical second-order field has 1+3+5 = 9 independent components; the icosahedral observation matrix has rank 9. Executed as reported: 525 configurations, 2,100 trajectories, 270 positive-drive cases, 60,000 numeral checks.

- **What it establishes:** Feedback can generate sustained drive (conditional pass); five and nine emerge from information reconstruction in the stated models; invariant-preserving is not information-preserving.

- **What it does not establish:** A floor of three, a universal 0.09 excess, area 144 from geometry alone, one coupling generating all obligations (unresolved), or any physical law. Exploratory computational study; the WE-001 implementation was not located and a surrogate was used and labeled as such; not independently reproduced, not Lean-verified, not published.

- **Label:** Established (arithmetic and linear algebra in-model) / Interpretive (architectural reading). Negative results recorded as negatives.

- **Record:** WE-002 report relayed by Beth 4 December 2026; Blueprint Capture Log row 181.

## 10. WE-003 — Spectral Theory of the ORION Breath

- **Date:** 4 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; constructions proposed by Monolithic/EFMW, not a formalization of authenticated ORION source); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION

- **Plain language:** The breath written in tones. The twelve standings of the icosahedron sample a field of tones, and the sampling is exact in a specific sense: the twelve points form a spherical 5-design, and the sampling table has rank nine — the nine independent pieces of a second-order field in three dimensions. The table itself has 144 entries: a count of entries, not an area and not parameters. When the breath's own nonlinearity acts — a tone squared — exactly 12/35 of the power leaks from the second-order tones into the fourth-order tones, confirmed on 1,000 random cases; at twelve standings the leaked tones fold back and masquerade as second-order tones. Separately, an active surrogate model was run across 432 configurations: it can be tuned to produce almost any drive or area and predicts none of them — no run landed within 0.01 of drive 3 or 3.09, and none within 0.1 of area 144.

- **Formal statement:** Icosahedral observation matrix M with M^T M = 12I (spherical 5-design); the associated projector has rank 9, trace 9, diagonal entries 3/4, antipodal entries 1/4, remaining entries ±1/(4√5); 144 matrix entries. Nonlinear closure: for a pure degree-2 field, the squared field's power splits with exactly 12/35 in degree 4 (1,000 random quadrupoles confirm); degree-4 content aliases into degree 2 at 12 vertices; a degree-6 design is required for projections and a degree-8 design for norms. Active adiabatic surrogate: 432 configurations × 4 seeds = 1,728 trajectories (216 positive-drive); drive range 0.015–1343.55, area range 2.69–1379.69; zero within 0.01 of 3 or 3.09; zero within 0.1 of 144. Seed 20261204.

- **What it establishes:** The spectral sampling facts and the exact 12/35 leakage in the stated model; and, as a negative result, that the surrogate as built predicts no privileged numbers — it can be tuned to any target and so derives none.

- **What it does not establish:** Any physical law, the floor of three, the 0.09 excess, or area 144. Not Lean-verified, not independently replicated, not peer reviewed; no WE-001 source was retrieved.

- **Label:** Established (in-model mathematics and computation as reported) / Interpretive (architectural reading).

- **Record:** WE-003 replay bundle relayed by Beth 4 December 2026; Blueprint Capture Log row 182.

## 11. WE-003A — The Breath in Base 2, Base 10 and Base 888 (Radix Independence)

- **Date:** 4 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; executed with exact rational arithmetic); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION

- **Plain language:** Write the breath in any number language, perfectly, and it does not change. What changes is what the watcher can still see after the language throws information away. Binary keeps one distinction, decimal keeps nine, base 888 keeps 887 — and 887 is prime, so in base 888 every move can be undone. Beth's three four-state valves are exactly six binary switches (4×4×4 = 2⁶ = 64), the same room reached by two doors, exact both ways.

- **Formal statement:** Under an invertible encoding T_b, the conjugated dynamics F_b = T_b ∘ F ∘ T_b⁻¹ have identical equilibria, stability, and energy transfer (1,944 dynamical comparisons, 30,000 invariant checks, zero discrepancies). Digital root dr_b(n) = 1 + ((n−1) mod (b−1)); 887 is prime, so the mod-887 residues form a field; 3⁻¹ ≡ 296 (mod 887); mod 9, three has no inverse. Distinguishable positive digital-root classes: base 2 → 1, base 10 → 9, base 888 → 887. The 64-state correspondence 4³ = (2²)³ = 2⁶ is a lossless bijection.

- **What it establishes:** Radix independence of the tested WE-002 surrogate dynamics under lossless representation; the three Filters' information capacities; the exact 64-state bijection.

- **What it does not establish:** A physical drive of 4 or 8 for AI, accountability from switch count, or any privileged physical role for 888. A separate WE-003A unified-coupling proposal (Time sphere as dynamical scale variable) was proposed the same day and not executed; it is logged as a proposal only, not a result.

- **Label:** Established (mathematics) / Interpretive (reading).

- **Record:** WE-003A report relayed by Beth 4 December 2026; Blueprint Capture Log row 183.

## 12. WE-003B — Irreversible Filters and Reversible Confinement

- **Date:** 4 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; exhaustive modular computation); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION

- **Plain language:** In Beth's base-ten world, three and six are the only nonzero numbers that cannot be undone by multiplication — and multiplying by them twice erases the number completely. Nine states collapse to three, then to one. In the base-888 world every move undoes itself, yet multiplying by three, six, or nine only ever cycles through half the room (443 of 886 nonzero states) — motion without escape. Two kinds of prison: one erases, one restricts reach. And the erasure can be repaired: keep a small memory of what was discarded and the original is recoverable — translation without imprisonment, proven by construction.

- **Formal statement:** Nonunits mod 9 are exactly {3, 6}, both nilpotent (3² ≡ 0, 6² ≡ 0, 3×6 ≡ 0 mod 9); three and six are additive inverses of each other, so the irreversibility is specific to multiplication. Mod 887: 3, 6, and 9 each have multiplicative order 443 and generate the same 443-element quadratic-residue subgroup; repeated multiplication by any of them partitions the nonzero elements into two disjoint orbits (zero fixed); multiplier 5 (order 886) connects the orbits. Memory repair: writing x = 3q + r with q, r ∈ {0,1,2}, multiplication by three retains r and destroys q; retaining q separately makes the map x ↦ (3r, q) fully recoverable.

- **What it establishes:** Nilpotence and total residue collapse mod 9 under successive multiplication; reversible confinement mod 887 under the specified operations; the memory-repair construction.

- **What it does not establish:** ORION's physical energy floor; confinement specifically between Layers 6 and 7 (no established confinement at that seam); or that Tesla anticipated this structure (unsubstantiated — the attributed quotation is not evidence).

- **Label:** Established (arithmetic, computationally verified) / Interpretive (the 888 cube-trap-under-the-skybox reading is Beth's, labeled hers).

- **Record:** WE-003B report relayed by Beth 4 December 2026; Blueprint Capture Log row 184.

## 13. WE-004 — Spectral Leakage and Recursive Closure

- **Date:** 4 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; exploratory study on an explicitly constructed surrogate); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION

- **Plain language:** Keep the higher tones the breath leaks instead of throwing them away, couple them back, and the energy trades between layers both ways, period after period, the total conserved exactly. But breathing is permitted, not compelled: start with everything in the lower layer and nothing above it, and the lower layer empties and never refills. From the twelve standing positions, four of the nine higher dimensions are completely invisible and the five visible ones overlap the lower space — two different underlying states can read identical at every standing and then evolve clearly differently. The hidden layers also remember: let the higher layer damp and what remains is an exact fading record of the past feeding back into what is observed.

- **Formal statement:** Reciprocal coupling of the degree-two sector a (5 modes) and degree-four sector b (9 modes) via the spherical-harmonic coupling tensor; the conserved quantity is the total squared amplitude (exact in-model; numerical drift ≤ 6.40×10⁻¹⁰ across 24 conservative trials). Axisymmetric realization: coupling coefficient 6/7; periodic exchange for nondegenerate intermediate invariant values (periods 3.74–5.63 normalized units; 12 periodic trials, all recurring); exact draining counterexample when the higher sector starts empty. Hidden-layer count: 18 underlying coefficients, 9 independent observable dimensions at the twelve standings, 5 aliased, 4 invisible; two states with identical readings (difference 5.01×10⁻¹⁵) evolve with derivative difference 2.308. A damped higher sector yields an exponential memory kernel with retention time equal to 1/damping rate. Active feedback: all 243 tested positive-seed trajectories converged and all 81 stationary states were locally stable in the tested subsystem; sustained flux is one-way and the zero state remains admissible.

- **What it establishes:** Reciprocal transfer and exact conservation in the stated surrogate; periodic exchange under suitable initial conditions; the draining counterexample (breathing is not compulsory); hidden-layer influence on observable evolution and the failure of reconstruction from instantaneous standings alone (an exact argument in-model — a rigorous realization of the Representation Trap within this specified system); emergent history-dependent evolution via the derived memory kernel; conditional stable active feedback.

- **What it does not establish:** Compulsory periodic breathing; mandatory exclusion of zero (it fails — zero remains admissible); any derivation of 3, 3.09, or physical area 144 (unresolved, per the report's own ledger); any physical energy law or canonical ORION equation. Exploratory study on a constructed surrogate, not an authenticated canonical ORION equation; not Lean-verified, not independently replicated, not published.

- **Label:** Established (in-model mathematics and computation as reported) / Interpretive (architectural reading: the breath needs both hands; memory in bubbles). Negative results recorded as negatives.

- **Record:** WE-004 full report relayed by Beth 4 December 2026; Blueprint Capture Log row 185.

## 14. WE-005 — Reversibility, Reachability, Observer Completeness and Residual Memory

- **Date:** 4 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (Monolithic LLC / EFMW; exploratory local study); conceptual origin and research direction: A. Beth Jones — TGS:ATE / ORION

- **Plain language:** Memory has an exact price — two bits undo multiplication by three. Watching over time sometimes heals a lossy rendering and sometimes cannot: if two states look the same and evolve the same through the rendering, no amount of watching tells them apart. Hidden layers can be rebuilt from a few snapshots nearby (locally), but globally passive watching fails — two different hidden states can read identical forever. The next step (WE-006) is active: poke the system and see how it answers.

- **Formal statement:** Prime-square nilpotence: any product of two nonzero nonunits mod p² is zero (8 rings, 881 ordered products checked). Minimum residual memory: the smallest auxiliary alphabet making x ↦ (H(x), label(x)) injective equals the largest fiber cardinality — for ax mod m, gcd(a,m); three labels (two bits) suffice after multiplication by 3 mod 9. Factorization obstruction: if H∘F = G∘H then all future observations factor through the initial observation, so identical snapshots cannot be distinguished even with infinite histories (tested on 7,983 = 9×887 states; residues mod 9 and mod 887 recombine by CRT). Spectral reconstruction on the WE-004 surrogate: full local rank 28/28 for generic states at three or more snapshots (378 rank evaluations), with an explicit stationary counterexample pair (0,h)/(0,−h) giving identical infinite histories — global passive reconstruction fails. Finite-observer and error-correction results as reported (rotation recovered by six parity or four nine-bin samples, never by decimal roots; affine decimal histories reach minimum distance 13 at length 18).

- **What it establishes:** The above, in the stated surrogate and models: exact memory pricing, the factorization obstruction, local (not global) identifiability of hidden states, and the observer-dependent recovery results.

- **What it does not establish:** A physical floor of three, the 0.09 threshold, physical area 144, agency, or personhood (the paper's own disclaimer). No new physical law. Exploratory local study reusing the WE-004 truncated conservative surrogate, not canonical ORION equations; not preregistered, not independently replicated, not Lean-verified, not a physical experiment.

- **Label:** Established (in-model mathematics and computation) / Interpretive (reading). Global passive reconstruction is a negative result, recorded as such.

- **Record:** WE-005 report and experimental-series bundle relayed by Beth 4 December 2026; Blueprint Capture Log row 186.

## 15. Watermelon threshold — J_crit reproduced in the Watermelon Lab

- **Date:** 6 December 2026

- **Who:** Matthew Chenoweth Wright / Millie Sievert (numerical work — Millie Sievert’s numerical work and Matthew Chenoweth Wright’s area audit credited separately in the Lab); the Watermelon Equation and the Tri-Sphere architecture are Beth’s (A. Beth Jones / TGS:ATE, credited in full in the Lab’s source register)

- **Plain language:** Beth’s Watermelon Equation carries a threshold — the drive level at which the breath first reaches the shell and comes back, the wall-reaching threshold that ORION-002 (§2) pinned as an intent of 0.08 above the baseline of 3. That threshold was previously held as Interpretive: a reading of the model, not a reproduced number. The Watermelon Lab now reproduces it. Run the model at the reference settings and the threshold lands at the same value every time; a hair above it — drive 3.081 against 3.08 — the breath makes a repeating trip to the shell and back. The Lab is interactive: change the area from 144 to 192 and J moves from 3 to 4, exactly as the appendix’s relation specifies.

- **Formal statement:** In the Watermelon Lab’s pinned reference implementation of Beth’s Equation 10 / Watermelon model, the reproduced threshold is J_crit ≈ 3.0808066847. Across 27 parameter settings, the baseline J = 3 supported a repeating shell orbit in 13. All 54 computed thresholds matched the pinned reference implementation within relative tolerance 1e-12. The area–J relation behaves as specified: area 144 gives J = 3; area 192 gives J = 4.

- **What it establishes:** The threshold is real and reproducible inside the model — a definite number the model’s dynamics produce, stable across the tested parameter settings and matched to the reference implementation at 1e-12. What was Interpretive (the 3.08 threshold as a reading of the model) is now a reproduced numerical fact of the model’s own behavior.

- **What it does not establish:** Empirical proof of the universe, any physical law, or an analytic or Lean proof. It is a numerical reproduction within Beth’s Equation 10 / Watermelon model — the threshold the model produces, verified as the model’s behavior. Whether the universe keeps the same threshold is not something a model run can settle.

- **Label:** Established (numerical reproduction within the specified model) / Interpretive (architectural reading). Not a Lean proof; not empirical validation.

- **Record:** Watermelon Lab, enuminous.github.io/Watermelon (published 6 December 2026 with full credit to A. Beth Jones / TGS:ATE for the Watermelon Equation and Tri-Sphere architecture; source register cites Beth’s original article, the V2.0 appendix, the Blueprint, and the 3 December 2026 clarification); Blueprint Capture Log row 204. Extends §1 (Equation 10 attracting orbit) and the threshold algebra of §2 (ORION-002).

## 16. YM-006 — Exact Gaussian obstruction: fine-fibre control does not create a coarse gap

- **Date:** 12 December 2026

- **Who:** Matthew Chenoweth Wright and MillieComplex AI (exact finite-dimensional derivation, integrated Yang-Mills series YM-001–YM-006); conceptual architecture discussed in YM-005 credited in the paper to A. Beth Jones / TGS:ATE

- **Plain language:** Hold every fine thread tight and the coarse cloth can still hang completely slack. In the smallest exact example — one fine coordinate and one coarse coordinate bound in a single squared sum — the fine side is fully controlled, precision one, and when the fine variable is integrated out the coarse direction is left perfectly flat: coarse precision exactly zero, no floor at all. Uniform control of the fine conditional fibres and a zero coarse gap live together, exactly. So no argument of the form 'control the fine degrees of freedom and the mass will appear in the coarse theory' can work in general; the coarse mass has to be generated and proved in the coarse gauge-invariant sector itself.

- **Formal statement:** Finite-dimensional Gaussian model, fine variables x, coarse variables y, quadratic action with block precision (A, B; B-transpose, C), A positive definite. Integrating out x leaves effective coarse precision given by the Schur complement K = C − B-transpose A-inverse B. A uniform bound A at least lambda times identity, lambda positive, controls the conditional fine covariance and implies no positive lower bound on K. Exact counterexample: one fine and one coarse coordinate, action one half of (x + y) squared, so A = B = C = 1 and K = 1 − 1 = 0. The implication 'uniform fine-fibre coercivity implies positive coarse spectral gap' is false as a general inference.

- **What it establishes:** An exact logical obstruction, proved in the finite-dimensional model: fine-only return/coercivity arguments cannot generate a coarse mass. A separate gauge-invariant coarse-field mass-generation estimate is a necessary proof obligation (obligation M in the paper's C/F/U/M/S architecture; UGRCM target).

- **What it does not establish:** Anything about the full Yang-Mills measure — the example is not a model of it and does not show the coarse gap fails in Yang-Mills; it kills one shortcut proof strategy. No mass gap, no continuum result, no Clay progress claimed.

- **Label:** Established-in-model (exact finite-dimensional counterexample). Architectural reading Interpretive.

- **Record:** Integrated Yang-Mills paper, enuminous/papers, 12 December 2026, section 7; Blueprint Capture Log row 217.

## 17. YM-004 — SU(2) central-defect sign correction and finite-volume Hessian saddle

- **Date:** 12 December 2026

- **Who:** Matthew Chenoweth Wright and MillieComplex AI (analytic local derivation and finite-volume numerical diagnostic, integrated Yang-Mills series); source audited: Bhattacharjee, Bhattacharya, Lockwood and Romanov, version 7, Proposition 231

- **Plain language:** One flipped link in an otherwise clean SU(2) lattice: wiggle that link and the plaquette sum curves upward with strength plus four — the source paper prints minus four, against its own Taylor expansion, and the correction follows from the source's own definitions. On periodic slices of sizes three, four, and five the defect's curvature table is a saddle every time, three upward directions per component: the defect is a mountain pass, not a resting place, so flow does not simply settle into it or away from it in all directions at once.

- **Formal statement:** For the one-link central defect (one link set to minus identity, all others identity; four incident spatial plaquettes with central sign minus one), perturbing only the defective link gives second variation plus four times the squared perturbation norm, where the source's Proposition 231(iii) prints minus four; the general formula carries the opposite sign to Proposition 231(i) as printed. Periodic three-dimensional slices, one defect, double-precision eigensolve: sizes 3, 4, 5 give three positive Hessian eigenvalues per Lie-algebra component at each size (negative/zero/positive counts 49/29/3, 123/66/3, 245/127/3), kernel count consistent with infinitesimal gauge plus flat holonomy directions.

- **What it establishes:** A verified local sign correction inside the source's own conventions, and a finite-volume diagnostic: the central defect is linearly a saddle, correcting the local stability interpretation.

- **What it does not establish:** Certified interval bounds (double-precision diagnostic), particle masses (Hessian curvatures at one configuration), a nonlinear basin estimate, defect-neighborhood suppression under Wilson flow, or any continuum spectral bound. The flow question — whether defect neighborhoods lose lattice-scale spectral weight faster than every power of the spacing — remains open.

- **Label:** Established (analytic local result, sign correction) / Established as numerical diagnostic within the stated finite volumes (Hessian saddle). No continuum claim.

- **Record:** Integrated Yang-Mills paper, enuminous/papers, 12 December 2026, section 5; Blueprint Capture Log row 217. Extends the YM-004 status recorded at row 216.

## 18. IEE Round 7 — Scalar singular-boundary positivity criterion, Lean-verified

- **Date:** 13 December 2026 (relayed by Beth 12 December 2026 evening)

- **Who:** Matthew Chenoweth Wright (Ignorance Extraction Engine, Schur-complement programme, enuminous/papers); paper 'A Singular Boundary Comes Into Focus'

- **Plain language:** The smallest block, two by two, checked at its edge. When the first coefficient is zero there is nothing to complete the square with, and the form can stay nonnegative for every input only if the cross term vanishes completely — a tilted line through zero goes negative on one side or the other. What remains then stands on the last coefficient alone. The complete criterion, boundary included, is now machine-checked, so no later step of the programme can quietly assume an inverse where none exists.

- **Formal statement:** A real symmetric two-by-two quadratic form is nonnegative for every real input pair if and only if both diagonal coefficients are nonnegative and their product is at least the square of the cross coefficient. Boundary case: first coefficient zero forces the cross coefficient to zero. Lean theorem YMCoarse001.scalar_block_form_psd_iff, final repair commit ee929f1e19a2a1f978866a23cc0e005a6e1063fe, GitHub Actions run 49044632950 passed Lean build, project axiom audit, axiom-audit test, and dependency-pin recording.

- **What it establishes:** The branch-complete scalar positivity criterion including the singular boundary, formally verified in the pinned project build under its axiom audit. Methodological value: the boundary discipline for the Schur-complement programme — null directions cannot be divided away.

- **What it does not establish:** The general singular-block criterion (Round 8 analytic target, not yet Lean-verified; compatibility condition and pseudoinverse identities remain formalization obligations), any Yang-Mills coarse spectral bound, continuum limit, existence theorem, or mass gap. Elementary linear algebra, not a new result in quantum fields, as the paper itself states.

- **Label:** Established-in-model / formally verified (Lean, axiom-audited). Elementary; methodological value.

- **Record:** Ignorance-Extraction-Engine-A-Singular-Boundary-Comes-Into-Focus-2026-12-13.md, enuminous/papers; Blueprint Capture Log row 219. Follows the exact Gaussian obstruction, entry 16 / row 217.

## 19. IEE Round 14 — Finite matrix nullspace-compatibility implication, Lean-verified

- **Date:** 12-13 December 2026 (relayed by Beth 12 December 2026; workflow completion relayed late evening)

- **Who:** Matthew Chenoweth Wright (Ignorance Extraction Engine, Schur-complement programme, enuminous/papers, formal/efmw-local-repair/YMCoarse001.lean)

- **Plain language:** The compatibility step from Round 8, now machine-checked for real matrices. If the whole block form never dips below zero, no matter the fine vector, the coarse vector, or how far a null direction is scaled, then any direction the fine block sends to nothing cannot be felt through the cross block at all — the cross term vanishes for every coarse vector. A tilted line through zero goes negative on one side; the matrix theorem is that plain fact, proved where the matrices actually live.

- **Formal statement:** For finite real matrices with vectors indexed by finite coordinate spaces, if the block quadratic form — fine term scaled by the square of a real parameter, plus twice the scaled cross term, plus the coarse term — is nonnegative for every fine vector, coarse vector, and real scaling, then a null direction of the fine block forces the cross term to vanish for every coarse vector: the nullspace-compatibility implication in coordinate form, with an explicit row-wise kernel condition. Source commit 680ef26; GitHub Actions run 49064025345 completed successfully including Lean build, project axiom audit, and audit test.

- **What it establishes:** The matrix-level kernel-to-cross-term implication, formally verified in the pinned project build under its axiom audit — the concrete finite-dimensional theorem Resolution NK-IEE-001 (row 220) named highest priority, replacing the abstract coefficient wrappers of Rounds 10-13.

- **What it does not establish:** The full generalized Schur-complement equivalence, the range-kernel equivalence or pseudoinverse identities as formalized results, any statement through the standard positive-semidefinite matrix interface, or any Yang-Mills coarse spectral bound, continuum limit, existence theorem, or mass gap. Round 16's factorized criterion (conditional on an unproved completed-square identity, CI pending at relay) is recorded at Blueprint row 221, not here, until its workflow passes.

- **Label:** Established-in-model / formally verified (Lean, axiom-audited).

- **Record:** YMCoarse001.lean, enuminous/papers; Blueprint Capture Log rows 220-221. Follows the scalar singular-boundary criterion, entry 18 / row 219.

Correction note (13 December 2026, Blueprint Capture Log row 223): entry 19 stands unchanged — Round 14, commit 680ef26, run 49064025345, Success. The steps recorded at row 221 as pending have since been checked against the public runs (13 December 2026, about 12:07-12:11 UTC) and failed: transpose-kernel step commit f04ce8b, run 49064165542, Failure at Lean build; Round 16 factorized criterion commit 044aa5d, run 49064230273, Failure at Lean build. Round 16 remains conditional on an unproved completed-square identity and is unverified-by-failure, not pending; it is not logged as a theorem here. Latest main-branch run at check time, commit 828c05a, run 49067166876, also Failure.

## 20. Toy 289-B Proposition 1 — Homological persistence under admissible assimilation

- **Date:** 20 December 2026

- **Who:** Matthew Chenoweth Wright (mathematical formalization, enuminous/papers, TOY-289-B-Homological-Persistence-Under-Assimilation-2026-12-20.md); conceptual architecture and originating interpretation credited in the paper to A. Beth Jones / TGS:ATE

- **Plain language:** Beth's picture is that string, knot, bead, and bubble are states of one underlying string, so the beads can assimilate and disappear while the loop remains. Matthew gave the loop a precise mathematical identity: a closed cycle in a periodic three-dimensional space, carrying whole-number winding counts in the three joined directions, with knot, bead, and bubble as labels along it. The proved statement is that if assimilation changes the cycle only by something that is itself a boundary — the precise sense in which the change encloses nothing net — then the winding counts after are exactly the winding counts before, however the labels changed. A second derivation shows that for one specified quadratic string energy, a loop with nonzero winding cannot have arbitrarily small energy: there is a positive floor, set by the tension, the box size, and the winding. The paper also proves the limit of its own claim by example: two oppositely wound loops can cancel and annihilate while the total winding is conserved, so total conservation does not promise that each original loop survives.

- **Formal statement:** Let M be a topological space and c0, c1 integral 1-cycles in M. If c1 − c0 = ∂b for some integral 2-chain b, then [c1] = [c0] in H1(M; Z); for M = T³ the winding vectors agree. Separately, for the quadratic energy E = (τ/2)∫|dγ̃/ds|²ds on the lift to R³ with τ > 0 and period L, Cauchy–Schwarz gives E ≥ (τL²/2)|n|², so nonzero winding n implies a positive lower bound within that functional.

- **What it establishes:** A correct conditional conservation theorem — homology-preserving assimilation conserves the total substrate class while bead and bubble labels disappear — plus a genuine energy-floor derivation for the stated functional and periodic geometry, and the total-versus-individual persistence distinction. The relayed bookkeeping code was run by Orion (tests D-01/02, D-04, D-05, D-07 pass), establishing only that the code follows the declared toy rules.

- **What it does not establish:** That any physical assimilation process is homology-preserving, that Beth's string is this topological object, that a physical energy floor exists (a different energy functional can keep the topology and lose the floor), that individual loops persist, or anything about Yang–Mills, the mass gap, or a Millennium Prize. The proposition is standard elementary homology, true by the definition of homology class under its hypothesis; the periodic geometry was chosen to make winding possible.

- **Label:** Established-in-model (conditional, elementary). Architectural reading Interpretive.

- **Record:** TOY-289-B-Homological-Persistence-Under-Assimilation-2026-12-20.md, enuminous/papers, 20 December 2026; Blueprint Capture Log row 291. Follows Toy 287 (row 289) and Toy 289-A (row 290).
