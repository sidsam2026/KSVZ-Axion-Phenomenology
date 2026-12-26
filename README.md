# KSVZ Axion Phenomenology

From Lagrangian to decay widths and cross sections in the KSVZ axion model, computed symbolically in **Mathematica** (FeynRules, FeynCalc) and independently in **Python** (SymPy, NumPy, SciPy). The two implementations agree to machine precision.

![Saxion branching ratios](figures/py_saxion_branching_ratios.png)

## The model

The KSVZ (Kim–Shifman–Vainshtein–Zakharov) model adds a complex PQ-charged scalar Φ and a heavy vector-like quark Q to the Standard Model:

```
L ⊃ |∂Φ|² − λ(|Φ|² − v²/2)² + Q̄ iD̸ Q − (y Φ Q̄_L Q_R + h.c.),     Φ = (v + s + i a)/√2
```

When Φ gets its vacuum expectation value, U(1)_PQ breaks. That gives the saxion s (m_s = √(2λ) v), the axion a (massless Goldstone), and the heavy-quark mass m_Q = y v/√2. Loops of Q generate the anomalous coupling (α_s/8π)(a/f_a) G G̃.

## Feynman rules and diagrams

Both notebooks start from the Lagrangian. They cover the strong CP problem, the PQ symmetry and its anomaly, spontaneous symmetry breaking, and the polar vs linear parametrisations, then expand around the vacuum to derive the Feynman rules:

![Feynman rules](figures/diagrams/feynman_rules.png)

![Loop-induced decays](figures/diagrams/loop_decays.png)

![gg to QQbar](figures/diagrams/gg_to_QQbar.png)

## What is computed

| | Result | Tools |
|---|---|---|
| Model | FeynRules implementation, hermiticity / normalisation / mass checks, Feynman rules, FeynArts export | FeynRules |
| Tree level | Γ(s → aa) = m_s³/(32π f_a²), Γ(s → QQ̄) = 3 m_Q² m_s β³/(8π f_a²) | Mathematica, SymPy |
| One loop | s → gg and a → gg through the heavy-quark triangle: Passarino–Veltman reduction, loop functions A_S(τ), A_P(τ) | FeynCalc |
| Anomaly | heavy-quark limit reproduces the effective coupling (α_s/8π)(a/f_a) G G̃ (non-decoupling) | FeynCalc, NumPy |
| Cross section | g g → QQ̄ from three diagrams with physical polarisation sums, matched exactly to the textbook result; total σ̂ by numerical integration | FeynCalc, SciPy |
| Checks | C₀ verified by direct Feynman-parameter integration; all widths, loop functions and cross sections compared between Mathematica and Python | — |

## Repository layout

```
model/KSVZ.fr                  FeynRules model file (extends SM.fr)
mathematica/KSVZ_Axion.nb      symbolic calculation (FeynRules + FeynCalc), with outputs
pdf/KSVZ_Axion.pdf             PDF export of the Mathematica notebook
python/KSVZ_Axion.ipynb        independent numerical implementation, with outputs
results/                       benchmark numbers exported from Mathematica
figures/                       plots (mma_* from Mathematica, py_* from Python)
figures/diagrams/              Feynman diagrams
```

## Running it

**Mathematica** (tested with Mathematica 15 and FeynCalc 10.2): open `mathematica/KSVZ_Axion.nb`.
- Part I needs [FeynRules](https://feynrules.irmp.ucl.ac.be/); set `$FeynRulesPath` in the first cell.
- Parts II–V need [FeynCalc](https://feyncalc.github.io/). FeynRules and FeynCalc cannot share a kernel, so Part I ends with `Quit[]`.

**Python**:
```bash
pip install -r requirements.txt
cd python && jupyter lab KSVZ_Axion.ipynb
```
The optional proton–proton cross section also needs `parton` and an LHAPDF grid in `data/`.

## Figures

| | |
|---|---|
| ![](figures/py_loop_functions.png) | ![](figures/py_anomaly_limit.png) |
| ![](figures/py_sigma_gg_QQbar.png) | ![](figures/mma_saxion_branching_ratios.png) |

## References

- J. E. Kim, *Phys. Rev. Lett.* **43** (1979) 103
- M. A. Shifman, A. I. Vainshtein, V. I. Zakharov, *Nucl. Phys.* **B166** (1980) 493
- B. L. Combridge, *Nucl. Phys.* **B151** (1979) 429
- R. K. Ellis, W. J. Stirling, B. R. Webber, *QCD and Collider Physics* (CUP, 1996)
- A. Alloul et al., *FeynRules 2.0*, *Comput. Phys. Commun.* **185** (2014) 2250
- V. Shtabovenko, R. Mertig, F. Orellana, *FeynCalc 10*, *Comput. Phys. Commun.* (2024)

*Sidhartha Samtani, University of Oklahoma*
