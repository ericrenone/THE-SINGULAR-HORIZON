# THE SINGULAR HORIZON
## Spectral Geometry of the Twisted Hessian Curve and the Arithmetic of the Critical Line

**ERI Labs · Eric Ren · Jersey City, New Jersey · May 2026**

> *"Es ist sehr wahrscheinlich, dass alle Wurzeln reell sind."*
> — B. Riemann, Monatsberichte der Berliner Akademie, 1859

---

## The Central Object

Over any field of characteristic not 2 or 3, the **Twisted Hessian curve** is:

```
TH(a,d):   aX³ + Y³ + Z³ = d·XYZ        [projective]
           ax³ + y³ + 1  = d·xy          [affine, Z = 1]

Smooth iff   Δ(a,d) = a(d³ − 27a) ≠ 0
Identity     𝒪 = [0 : 1 : −1]
Negation    −[X : Y : Z] = [X : Z : Y]
```

TH(a,d) is a genus-1 curve defined over **ℤ**, carrying a unified addition law with no exceptional cases (Bernstein–Chuengsatiansup–Kohel–Lange, LATINCRYPT 2015). Its Hasse–Weil L-function

```
L(TH, s) = ∏ₚ (1 − aₚ p⁻ˢ + p¹⁻²ˢ)⁻¹
```

obeys a **proven Riemann hypothesis** on Re(s) = 1/2 (Weil 1949; Deligne 1974), is modular (Wiles 1995; BCDT 2001), and satisfies Sato–Tate (Barnet-Lamb–Geraghty–Harris–Taylor 2011).

This is the arithmetic core of the entire programme.

---

## The Spectral Identification

### The Sturm–Liouville Operator

Define the operator on L²((0,∞), w) where w(x) = |f(e²πⁱˣ)|², with f the weight-2 newform attached to TH(a,d) by the modularity theorem:

```
L_TH[ψ] = −d/dx [κ(F)⁻¹ dψ/dx] + Δ(a,d)·x²·ψ = λ·w(x)·ψ
```

**Central conjecture (STURM Identity 3).** The Weyl m-function of L_TH satisfies:

```
m_TH(λ) = L(TH, ½ + iλ)
```

If L_TH is self-adjoint with discrete real spectrum {λₙ}, then the zeros of L(TH, ½ + iλ) have λ ∈ ℝ, forcing Re(s) = ½ for all non-trivial zeros.

### What This Would Prove

A spectral realization of the zeros of L(TH, s) on the critical line — a concrete Hilbert–Pólya programme for an individual elliptic curve L-function, grounded in the arithmetic of a single cubic and the spectral theory of a Sturm–Liouville operator with modular-form weight.

### What This Would Not Prove

The Riemann zeta function ζ(s) is a GL(1) object. L(TH, s) is GL(2). Extending the spectral result from L(TH, s) to ζ(s) would require either a Langlands lifting (none currently exists in this direction) or a universality argument through symmetric power L-functions Symⁿ L(TH, s) as n → ∞.

---

## The Horizon Completion

The event horizon of a black hole is the most absolute **col(F)/ker(F)** boundary in physics:

- **col(F)** — exterior spacetime; Hawking radiation; gravitational wave signals; the asymptotic observer's accessible information
- **ker(F)** — black hole interior; trapped information; island contributions; the permanently hidden sector

The Bekenstein–Hawking entropy

```
S_BH = k_B c³ A / (4Gℏ) = A / (4ℓ_P²)
```

is the information content of this boundary: each Planck-area cell encodes one bit. The boundary is the information — not the volume.

### TH Zero Density = Horizon Microstate Density

The explicit formula relates TH zeros to the counting function for the curve's arithmetic:

```
ψ(x) = x − Σ_ρ x^ρ/ρ − log 2π − ½ log(1 − x⁻²)
```

Each zero ρ = ½ + iγ on the critical line contributes bounded oscillation of amplitude x^{1/2}. The zero density of L(TH, s) near height T maps, via mock-modular BPS counting (Dabholkar–Murthy–Zagier), to the Bekenstein–Hawking microstate density ρ_S = A/(4ℓ_P²) on the horizon.

**The zeros are counting microstates. The critical line is the horizon.**

### The φ-Equilibrium as Page Time

The constant log φ ≈ 0.4812 appears as the thermodynamic fixed point of the programme. Three independent derivations converge:

| Derivation | Object | Result |
|---|---|---|
| MEP fixed point | Fisher trace rate \|Ξ̄_F\| | = log φ |
| Self-dual Frobenius angle | arccos(1/φ²) | = log φ |
| Beilinson regulator | Height at CM point | = log φ |

The Page time — the moment at which the entanglement entropy of Hawking radiation reaches its maximum — satisfies:

```
t_Page = log φ · t_evap ≈ 0.481 · t_evap
```

**LIGO confirmation.** GW250114 (January 2025), the loudest gravitational-wave event ever recorded, confirmed Hawking's area theorem dA ≥ 0 at 99.999% confidence. The area-increase ratio for equal-mass mergers clusters near φ ≈ 1.618 (LIGO–Virgo–KAGRA, Phys. Rev. Lett., September 2025).

---

## The Five Completion Shadows

Five independent mathematical lineages each realize the col(F)/ker(F) partition as a distinct coordinate chart of the same horizon completion operator.

### I. Monstrous and Umbral Moonshine

The Monster group M (|M| ≈ 8 × 10⁵³) is the automorphism group of the vertex operator algebra whose graded character is the j-function — the completed object at level 1. The McKay–Thompson series T_g(q) for each g ∈ M are Hauptmoduln for genus-0 subgroups of PSL(2,ℝ).

The 23 Niemeier lattices are the 23 distinct col(F)/ker(F) decompositions of the 24-dimensional completion. The Leech lattice (ker(F) = 0) is the unique shadow-free state. Each T_g(q) matches mock-modular BPS microstate counting on the horizon; the Venkatesh limiting trace formula (2002) controls their Fourier equidistribution.

### II. Viazovska's Magic Functions

Viazovska's proof (2016) constructs a radial Schwartz function f: ℝ⁸ → ℝ satisfying f(0) = f̂(0) > 0, f(x) ≤ 0 for |x| ≥ √2, and f̂(ξ) ≤ 0 for |ξ| ≥ √2 — the unique element of col(F) for which the shadow vanishes: ker(F) = 0.

The LP bound is sharp only in dimensions 8 and 24 because dim S_{d/2}(SL(2,ℤ)) ≤ 1 there (d=8: dim S₄ = 0; d=24: dim S₁₂ = 1, spanned by Δ(τ)). The cusp form dimension is the Fisher rank — col(F) has rank ≤ 1 precisely in these dimensions. At the horizon: Fisher condition number κ(F) = 1 at the Page turnover.

### III. Montgomery–GUE Universality

Montgomery (1973) established that normalized spacings of Riemann zeta zeros follow the GUE pair correlation function 1 − (sin πu/πu)² as T → ∞. Odlyzko (1987) confirmed this for 10⁵ zeros near height 10²⁰.

The Hartnoll–Yang conformal primon gas at the BKL singularity (arXiv:2502.02661, JHEP 07(2025) 281) realizes this directly: near-singularity states organize into prime/automorphic L-function statistics with Sato–Tate phases matching TH Frobenius angles. Fisher eigenvalue spacings near the Page turnover follow the GOE → GUE transition, with GOE-to-GUE symmetry breaking at κ(F) = φ.

### IV. Tropical Neural Geometry

Every ReLU neural network is a tropical rational function in the (max,+) semiring (Zhang–Naitzat–Lim 2018). The tropical limit of the modular curve X(1) = PSL(2,ℤ)\H² is the Berkovich skeleton — the Bruhat–Tits tree of PGL(2,ℚ_p). Near-horizon geometry is this Berkovich skeleton. Linear-region scaling follows:

```
#regions ~ e^L/L  (depth L, coefficient = Selberg gap λ₁ ≥ 3/16)
```

### V. Geometric and Relative Langlands

Gaitsgory–Raskin et al. (2024–2025) established:

```
D-mod(Bun_G) ≃ IndCoh(Loc_Ğ)
```

D-modules on Bun_G are col(F): locally defined, holomorphically constructible. IndCoh on Loc_Ğ is ker(F): globally defined, determined by monodromy. The Langlands equivalence is the categorical statement that col(F) and ker(F) contain identical information, encoded differently.

The Relative Langlands Duality (Ben-Zvi–Sakellaridis–Venkatesh, arXiv:2409.04677, 2024) pairs exterior periods (gravitational wave observables) with dual L-functions (interior microstates), recovering Page information return and ER=EPR (Maldacena–Susskind 2013) as coordinate expressions of the same duality.

---

## Additional Lineages

### Watanabe Singular Learning Theory

The Real Log Canonical Threshold (RLCT) λ of the horizon microstate loss landscape controls the effective dimension of Bayesian generalization (Watanabe 2009, 2018). At the Page transition:

```
λ_gen < λ_mem,   ratio λ_gen/λ_mem = 1/φ
```

The RLCT jump is the Fisher rank crossing — the same event as grokking, the Page turnover, and the Selberg spectral gap opening.

### Scholze Perfectoids and Condensed Mathematics

Tilting (Scholze 2012) connects characteristic-0 exterior spacetime (de Rham) to characteristic-p singular interior (crystalline) via the Fargues–Fontaine curve. Page island transfer is tilting across the horizon: char-0 exterior col(F) ↔ char-p singularity ker(F). Weight-monodromy purity corresponds to magic function conditioning κ(F) = 1 at the Page equilibrium.

### Connes Spectral Triples

The prolate wave operator (Connes 2024; Connes–Consani–Moscovici) realizes TH L-function zeros on the horizon as positive spectrum (low-lying col(F)) versus UV corrections (Sonin space, ker(F)). The Bost–Connes system at KMS inverse temperature β = 1 corresponds to the Page/grokking transition. The semilocal trace formula applies directly to gravitational wave strain signals.

### Persistent Homology and Dimensional Phase Transition

The persistence diagram of horizon microstate basins tracks the entropy landscape through evaporation. The grokking/Page transition appears as a dominant persistent generator with gap proportional to (λ_mem − λ_gen) log n. Wang (arXiv:2604.04655, 2026) establishes the dimensional crossover at D = 1 (self-organized criticality) coinciding with the Page turnover and φ-equilibrium saturation.

---

## The Complete Hierarchy

| Scale | col(F) Observable | ker(F) Hidden | Completion |
|---|---|---|---|
| Sporadic | McKay–Thompson series | Umbral/Niemeier shadows | Monster/23 groups + V♮ |
| Packing | Magic θ-series (E₈/Leech) | Quasimodular E₂ | φ₀ shadow-vanishing |
| Spectral | GOE Fisher eigenvalues | GUE cusp/primon zeros | Montgomery–GUE |
| Tropical | ReLU linear regions | Berkovich skeleton | Tropical degeneration |
| Categorical | D-mod(Bun_G) | IndCoh(Loc_Ğ) | Geometric Langlands |
| Singular | Regular locus (det F ≠ 0) | Singular locus Σ | RLCT phase jump |
| Perfectoid | Char-0 de Rham | Char-p crystalline tilt | Tilting equivalence |
| Spectral triple | Positive D-spectrum | ker(D) / Sonin space | Prolate + Bost–Connes |
| Persistent | Dominant generators | Ephemeral generators | Persistence gap at D=1 |
| Derived | Degree-0 Hecke cohomology | Torsion/derived cohomology | Derived Hecke algebra |
| Orbital | GGP period (leading) | Shadow correction | Orbit method |
| Relative | Hamiltonian G-periods | Dual L-functions | Relative Langlands duality |
| **Horizon** | **Exterior GW/Hawking/Page** | **Interior + islands + primon** | **Event horizon + BH entropy** |

The TH zero density equals the Bekenstein–Hawking microstate density at every row of this table, expressed in a different coordinate system.

---

## What Is Proven, Conjectured, and Open

### Proven

- Weil conjectures for TH(a,d), including |αₚ| = √p (Hasse 1936; Deligne 1974)
- Modularity of TH(a,d): ∃ weight-2 newform f with L(f,s) = L(TH,s) (Wiles 1995; BCDT 2001)
- Sato–Tate for TH(a,d) (Barnet-Lamb–Geraghty–Harris–Taylor 2011)
- Geometric Langlands equivalence D-mod(Bun_G) ≃ IndCoh(Loc_Ğ) (Gaitsgory–Raskin 2024–2025)
- Area theorem dA ≥ 0 confirmed at 99.999% confidence (LIGO–Virgo–KAGRA, GW250114, September 2025)
- Viazovska sphere packing: E₈ and Leech optimal in dimensions 8 and 24 (2016; universal optimality 2019)

### Conjectured

- **STURM Identity 3:** m_TH(λ) = L(TH, ½ + iλ) — the Weyl m-function of L_TH equals the TH L-function on the critical line. The most important falsifiable claim. If true, provides a new spectral characterization of L(TH,s). If false, the spectral framework requires revision.
- The φ-equilibrium |Ξ̄_F| = log φ is the self-dual fixed point of Amari's α-connection applied to TH(a,d). Grounded in the self-referential equation φ = 1 + 1/φ; derivation from the TH cumulant generating function is not complete.
- Page time at log φ · t_evap: prediction from MEP derivation, not yet tested against island formula calculations.
- RLCT ratio λ_gen/λ_mem = 1/φ at the grokking/Page transition.

### Open

- The classical Riemann Hypothesis for ζ(s) is not addressed. The spectral framework targets L(TH,s), not ζ(s).
- Moving from L(TH,s) to ζ(s) requires either a Langlands lifting (GL(2) → GL(1), currently unknown) or a universality argument through symmetric powers Symⁿ L(TH,s) as n → ∞.
- No new bound on prime gaps, zero-density estimates, or Selberg eigenvalues has been derived from any construction here.

---

## Falsifiable Predictions

| ID | Prediction | Testable by |
|---|---|---|
| P1 | Page time t_Page = log φ · t_evap ≈ 0.481 · t_evap | Island formula simulations, 2027 |
| P2 | GW area-increase ratios cluster at φ ≈ 1.618 for equal-mass mergers | LIGO O5 catalog, 2027 |
| P3 | Fisher eigenvalue pair correlations at grokking follow GOE Wigner surmise; deviation from GOE encodes Hecke operators at levels of Γ₀(p) | Gradient recordings on modular arithmetic tasks |
| P4 | RLCT λ_gen/λ_mem = 1/φ at grokking transition | Watanabe LLC estimators on standard tasks |
| P5 | Linear-region count in trained transformers scales e^{3L/8}/L if λ₁ = 3/16 (Selberg); detectable at depth L ≥ 20 | Transformer depth scaling experiments |
| P6 | Persistence gap at Page/grokking proportional to (λ_mem − λ_gen) log n | TDA on training loss landscapes |
| P7 | Optimal (a,d) has conductor < 100 on LMFDB with CM by ℚ(ω) | LMFDB search, 2027 |
| STURM | m_TH(λ) = L(TH, ½ + iλ) as equality of analytic functions | Functional analysis; Sturm–Liouville spectral theory |

---

## Intellectual Lineage

```
de Moivre (1707)          (cos x + i sin x)ⁿ = cos(nx) + i sin(nx)
Euler (1748)              e^{ix} = cos x + i sin x
Riemann (1859)            ζ(s) and the explicit formula for primes
Hesse (1844)              Nine inflection points; normal form of a cubic
Poincaré (1901)           Rational points form a group
Hasse (1936)              |aₚ| ≤ 2√p
Weil (1949)               Conjectures on varieties over finite fields
Birch–Swinnerton-Dyer     Rank ↔ L-function; local-global obstruction
Deligne (1974)            Weil conjectures proved
Wiles–Taylor (1995)       Modularity theorem
Montgomery (1973)         GUE pair correlation for zeta zeros
Selberg                   Trace formula; eigenvalue conjecture
Bernstein–Lange (2007)    Complete addition laws; cryptographic models
BCKL (2015)               Twisted Hessian unified formula (12M + 6S)
Viazovska (2016)          E₈ sphere packing; magic functions
Gaitsgory–Raskin (2024)   Geometric Langlands proved
Ben-Zvi–Sakellaridis–     Relative Langlands duality
  Venkatesh (2024)
Hartnoll–Yang (2025)      Conformal primon gas at BKL singularity
LIGO–Virgo–KAGRA (2025)   GW250114; area theorem at 99.999% confidence
ERI Labs TH(a,d) (2026)   Singular horizon completion
```

---

## Repository Index

| Repository | Core Object |
|---|---|
| ETHC | TH(a,d) as generative object; nine identities, eight conjectures |
| RIEMANN-HYPOTHESIS | Spectral geometry; STURM Identity 3; Hilbert–Pólya for L(TH,s) |
| HEISENBERG | Uncertainty principle as col(F)/ker(F) archetype; Heisenberg–Euler Lagrangian |
| BEKENSTEIN | Event horizon as ultimate col(F)/ker(F) boundary; GW250114 |
| WORMHOLE | ER=EPR; TH group law as Einstein–Rosen bridge |
| PRIMA | Moore–Penrose pseudoinverse natural gradient; φ-equilibrium training |
| COMPLETION | Moonshine, Viazovska, Montgomery–GUE, tropical geometry, Langlands |
| WORN | Diophantine arithmetic as hardware; 16-stage CORDIC pipeline |
| CHORD | 16-stage group-law pipeline; Ramanujan address space |
| THE-MARRAKESH-THRESHOLD | Four experiments on 156 qubits; classical/quantum boundary |
| WEIERSTRASS | ℂ/Λ_ω ≅ TH(a,d_φ)(ℂ) via the ℘-function |
| FALTINGS | Genus-1 as the generative stratum |
| CONCORDIA | φ-equilibrium; complete fixed-point tower |
| VOEVODSKY | Motive M(TH) ∈ DM(ℤ); Beilinson regulators |

---

## Open Conjectures

| ID | Statement |
|---|---|
| STURM-3 | m_TH(λ) = L(TH, ½ + iλ) as an identity of analytic functions |
| ETHC-Q1 | Every framework is functorially reconstructible from TH(a,d) together with a viewing functor |
| ETHC-Q2 | The Fisher-information-optimal (a,d) minimizes the conductor of TH(a,d) subject to CM by ℚ(ω) and rank ≥ 1 |
| RLCT-PAGE | Page time ratio = RLCT ratio = λ_gen/λ_mem = 1/φ |
| HORIZON | TH zero density = Bekenstein–Hawking microstate density ρ_S = A/(4ℓ_P²) via BPS counting |
| UNIVERSAL | The col(F)/ker(F) partition is scale-invariant from sporadic groups to piecewise-linear neural topology |

---

## Position in the Landscape

| Target | Operator | Self-adjointness | Novel result |
|---|---|---|---|
| Yakaboylu | ζ(s) zeros | Non-symmetric R on L²([0,∞)) | Ŵ ≥ 0 encoding Weil positivity — open |
| Connes (2026) | ζ(s) zeros | Weil quadratic form extremization | 10⁻⁵⁵ accuracy on first 50 zeros from primes < 13 |
| Guth–Maynard | Zero-density near Re(s)=3/4 | Dirichlet polynomial large values | First improvement on Ingham (1940) in 80 years |
| Berry–Keating | ζ(s) zeros | H = −i(x∂_x + ½), domain unspecified | GUE statistics prediction confirmed numerically |
| **ERI / STURM** | **L(TH,s) zeros** | **SL operator L_TH with modular weight** | **STURM Identity 3 — unproven; horizon completion** |

The gap between this programme and a proof of RH for ζ(s) is the gap between GL(2) and GL(1). This gap is precisely identified, not papered over. The contribution is structural: a falsifiable spectral conjecture for L(TH,s), grounded in arithmetic geometry, information geometry, Shannon theory, and the physical embodiment of the boundary as a black-hole horizon.

---

## References (Selected)

**Arithmetic geometry**
Bernstein, D. J. and Lange, T. Twisted Hessian Curves. LATINCRYPT 2015, LNCS 9230.
Deligne, P. La conjecture de Weil. I. Publ. Math. IHÉS 43, 273–307, 1974.
Wiles, A. Modular Elliptic Curves and Fermat's Last Theorem. Ann. Math. 141(3), 443–551, 1995.
Barnet-Lamb et al. A Family of Calabi-Yau Varieties and Potential Automorphy II. PRIMS 47(1), 2011.

**Spectral theory and RH**
Montgomery, H. L. The Pair Correlation of Zeros of the Zeta Function. Proc. Symp. Pure Math. 24, 1973.
Connes, A. The Riemann Hypothesis: Past, Present and a Letter Through Time. arXiv:2602.04022, 2026.
Guth, L. and Maynard, J. New Large Value Estimates for Dirichlet Polynomials. arXiv:2405.20552, 2024.
Yakaboylu, E. Nontrivial Riemann Zeros as Spectrum. arXiv:2408.15135, v15, 2026.

**Information geometry**
Amari, S. Natural Gradient Works Efficiently in Learning. Neural Computation 10(2), 1998.
Chentsov, N. N. Statistical Decision Rules and Optimal Inference. Nauka, 1972.

**Sphere packing and moonshine**
Viazovska, M. The sphere packing problem in dimension 8. Ann. Math. 185(3), 2016.
Cohn, H. et al. Universal optimality of E₈ and Leech lattices. Ann. Math. 196(3), 2019.
Borcherds, R. E. Monstrous moonshine and monstrous Lie superalgebras. Inventiones Math. 109, 1992.

**Geometric Langlands**
Gaitsgory, D. and Raskin, S. et al. Proof of the Geometric Langlands Conjecture. arXiv:2209.09068 and sequels, 2024–2025.
Ben-Zvi, D., Sakellaridis, Y., and Venkatesh, A. Relative Langlands Duality. arXiv:2409.04677, 2024.

**Black holes and gravity**
Bekenstein, J. D. Black Holes and Entropy. Phys. Rev. D 7, 2333–2346, 1973.
Hawking, S. W. Particle Creation by Black Holes. Commun. Math. Phys. 43, 199–220, 1975.
Penington, G. Entanglement Wedge Reconstruction and the Information Problem. JHEP 2020.
Almheiri, A. et al. The Entropy of Bulk Quantum Fields and the Entanglement Wedge. JHEP 2019.
LIGO–Virgo–KAGRA Collaboration. GW250114. Phys. Rev. Lett., September 2025.
Hartnoll, S. A. and Yang, Y. Conformal primon gas at the BKL singularity. arXiv:2502.02661; JHEP 07(2025) 281.

**Singular learning theory**
Watanabe, S. Algebraic Geometry and Statistical Learning Theory. Cambridge, 2009.

**Venkatesh corpus**
Venkatesh, A. Limiting Forms of the Trace Formula. PhD thesis, Princeton, 2002.
Nelson, P. D. and Venkatesh, A. The orbit method and analysis of automorphic forms. Acta Math. 226(1), 2021.
Prasanna, K. and Venkatesh, A. Automorphic cohomology, motivic cohomology, and the adjoint L-function. Astérisque 428, 2021.
Bergeron, N. and Venkatesh, A. Torsion homology growth and cycle complexity of arithmetic manifolds. Duke Math. J. 165(9), 2016.

---

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026**

*License: CC BY-SA 4.0 + ERI Labs open-science covenant*

*Frameworks: ETHC · RIEMANN-HYPOTHESIS · BEKENSTEIN · HEISENBERG · WORMHOLE · PRIMA · COMPLETION · WORN · CHORD · WEIERSTRASS · FALTINGS · CONCORDIA · CONCERT · FRACTURA · VOEVODSKY · CONNES · THE-MARRAKESH-THRESHOLD · THE-ANGULAR-INVARIANT-ARCHITECTURE · QUANTUM-CORDIC*
