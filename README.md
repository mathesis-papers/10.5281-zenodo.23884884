# Refuting the trace-distance case of axiom (T4) of Denis, Lacaille, Martin and Serrano-Ensástiga

**Authors:** Haobo Ma, Wenlin Zhang

We refute the trace-distance case of axiom (T4) of Denis, Lacaille, Martin and Serrano-Ensástiga (arXiv:2605.29436v1, Section III.A.2, Eq. (22) with p=1; (T4) in Section II.B, Eqs. (7)–(8)), where “a proof is left open.” An explicit SU(2)-covariant channel decreases the order-seven anticoherence of a mixed spin-four state by exactly 95/90552, disproving the universal validity suggested by their reported numerical evidence. The channel is a normalized sum of quadrupole Kraus operations; its covariance and trace preservation follow from Cartesian tensor identities. Both reduced states are diagonal, so the strict inequality reduces to rational arithmetic. We reconstruct an existing spin-four witness and give a self-contained exact counterexample within the full mixed-state domain of the proposed axiom.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.23884885](https://doi.org/10.5281/zenodo.23884885)
- Concept DOI: [https://doi.org/10.5281/zenodo.23884884](https://doi.org/10.5281/zenodo.23884884)
- License: CC-BY-4.0
- Version: 4
- Mathesis record: [denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance](https://mathesis-omega-research.apps.chrono-ai.fun/papers/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance?version=4)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Refuting the trace-distance case of axiom (T4) of Denis, Lacaille, Martin and Serrano-Ensástiga. Mathesis, version 4. https://doi.org/10.5281/zenodo.23884885

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d1876cfbbef8c13023311126691b180eefa69569/D5/S3/Quantum/Measurement/AnticoherenceTraceDistanceRefutation.lean) | No public receipt |
| Lemma (s2) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d1876cfbbef8c13023311126691b180eefa69569/D5/S3/Quantum/Measurement/AnticoherenceTraceDistanceRefutation.lean) | No public receipt |
| Proposition (s3) | needs_attention | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d1876cfbbef8c13023311126691b180eefa69569/D5/S3/Quantum/Measurement/AnticoherenceTraceDistanceRefutation.lean) | No public receipt |

## Contributions

Original authors are listed above. Formalization contributors and attribution are retained in `formalization/nodes.json`; repository pull requests do not confer verification or credit. Submit formalization attempts through the Mathesis attempt path described in [CONTRIBUTING.md](CONTRIBUTING.md).

<!-- Mathesis generated repository guide; refresh with paper.py front. -->

## Reading and materials

[Paper site](https://papers.trureturing.org/10.5281-zenodo.23884884/) · [Frozen PDF](paper.pdf) · [Citation](CITATION.cff)

[中文阅读](https://papers.trureturing.org/10.5281-zenodo.23884884/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/zh/) · [Read in English](https://papers.trureturing.org/10.5281-zenodo.23884884/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/en/)

[Proof contributions · 证明贡献](docs/layer-mathesis/CONTRIBUTE.md) · [Mathesis task pool · 总任务榜](https://mathesis-omega-research.apps.chrono-ai.fun/formalizations?view=list)

[Slides](https://papers.trureturing.org/10.5281-zenodo.23884884/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/slides/) ([sources](books/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/slides/)) · [Videos](https://papers.trureturing.org/10.5281-zenodo.23884884/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/films/) ([sources](books/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/films/))

These are publication routes; available built materials are inventoried in [mathesis-materials.json](https://papers.trureturing.org/10.5281-zenodo.23884884/mathesis-materials.json).

## Book and formalization

Catalog formalization status above is separate from the statement comparisons below. A nearby declaration does not verify the complete written result.

| Book result | Comparison with formal base | Compared declaration |
|---|---|---|
| `universal-refutation` | same | `D5/S3/Quantum/Measurement/AnticoherenceTraceDistanceRefutation.result` |
| `exact-decrease` | variant | `D5/S3/Quantum/Measurement/AnticoherenceTraceDistanceRefutation.result` |
| `quadrupole-normalization` | none | — |
| `sibling-orders` | none | — |

Book stage: **complete**; 0 pending claims. [Statement comparisons](.mathesis/review.json).

## Repository map

| Zone | Location |
|---|---|
| Paper record | `paper.json`, `CITATION.cff`, `paper.pdf`, `manuscript/`, `formalization/nodes.json`, `LICENSES/`, `.mathesis/` |
| Content | `books/denis-lacaille-martin-serrano-ensastiga-2026-anticoherence-trace-distance/`: Chinese/English text, figures, visualizations, videos, slides, assets |
| Machinery | Upstream and layer managed paths; update with `tbook template update` |
| Repository front | This README, changelog, contribution guide, licence, project/site/pin configuration, `template.d/` |

See [the enforced layout](docs/layer-mathesis/LAYOUT.md). Preparation run records and built outputs stay outside the committed tree.
