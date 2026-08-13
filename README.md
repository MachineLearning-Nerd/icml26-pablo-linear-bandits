# ICML 2026 reproduction: PABLO linear bandits

This repository is an independent audit of **A Perturbation Approach to
Unconstrained Linear Bandits** by Andrew Jacobsen, Dorian Baudry, Shinji Ito,
and Nicolò Cesa-Bianchi.

- Paper: [arXiv 2603.28201v2](https://arxiv.org/abs/2603.28201v2), the ICML 2026 version audited here
- Current paper record: [arXiv 2603.28201](https://arxiv.org/abs/2603.28201)
- Paper HTML: [audited v2 HTML](https://arxiv.org/html/2603.28201v2) · [current v3 HTML](https://arxiv.org/html/2603.28201)
- OpenReview: [XSpBSHzJAg](https://openreview.net/forum?id=XSpBSHzJAg)
- Final repository: `MachineLearning-Nerd/icml26-pablo-linear-bandits`
- Previous repository: `MachineLearning-Nerd/icml26-repro-XSpBSHzJAg-pablo-linear-bandits`

The local verifier follows the v2 theorem numbering, where the high-probability
result is Theorem 4.2. The latest arXiv v3 source renumbers that result as
Theorem 4.3; this version difference is recorded rather than silently mixed.

## Result at a glance

The scientific result is **MIXED_RESULTS**. The internal 12/12 score is an
evidence-coverage rubric, not an external score and not a proof that finite
experiments establish universal theorems.

| Paper claim | Status | What the repository supports |
|---|---|---|
| C1 — PABLO estimator and reduction | `VERIFIED_SCOPED` | Exact finite estimator identities and a seeded OGD reduction agree through the declared scales. |
| C2 — Theorem 3.1 static PFMD | `VERIFIED_SCOPED` | The cited PFMD learner has zero direct certificate violations on the declared finite grid. |
| C3 — Theorem 3.3 dynamic regret | `VERIFIED_SCOPED` | The paper’s dynamic Algorithms 5–6 have zero direct certificate violations on the declared path grid. |
| C4 — v2 Theorem 4.2 / v3 Theorem 4.3 | `VERIFIED_SCOPED_WITH_ENVELOPE` | `27/27` finite settings cover under one explicit logarithmic factor for the paper’s `\widetilde O` term; the coefficient-one rate is retained as a negative control and diverges. |
| C5 — Theorem 5.2 / Appendix F | `FALSIFIED_PROOF_STEP` | A legal zero-action policy violates the small-action inequality as written in `5/5` regimes because the paragraph omits `Δ√d`. The theorem statement remains unresolved. |
| C6 — Conjecture 5.3 | `FALSIFIED_LITERAL_UNQUALIFIED_FORM` | The zero-action cap contradicts the displayed unqualified scale when `d/T` is unbounded; the intended `d ≤ T`-type regime remains open. |

The last official judgment recorded by this project is **5/12**. The new
evidence remains pending external rejudgment; this repository does not claim a
new official score.

## What the paper does

PABLO turns one scalar bandit observation into a vector loss estimate for an
online linear optimization (OLO) learner. Given an OLO center `w`, a positive
definite matrix `H`, a signed eigenvector `s`, and loss vector `ell`, it plays

```text
w_tilde = w + H^(-1/2) s
ell_tilde = d H^(1/2) s <ell, w_tilde>
```

The paper combines this reduction with comparator-adaptive OLO learners for
static regret, a refined dynamic learner for path-length regret, and an
optimistic composite learner for high-probability bounds. It also studies a
unit-ball lower bound and conjectures a minimax rate for unconstrained linear
bandits.

## Claim-to-evidence map

| Claim | Evidence producer | Decisive evidence | Main limitation |
|---|---|---|---|
| C1 | `repro/src/verify_pablo.py::check_proposition_21`, `check_corollary_22`, `check_proposition_23` | Exact support enumeration through `d=128`; maximum bias `4.68e-14`; maximum second-moment relative error `5.93e-15`; OGD certificate exceeds regret on the final finite grid. | Exact/seeded finite checks do not prove the universal reduction theorem. |
| C2 | `check_dimension_gap_mechanism`, `check_theorem_31_pfmd` | Faithful Jacobsen–Cutkosky PFMD instantiations through `d=32,T=2048`; zero direct violations; 95% margin lower bound `669.874`. | Finite certificates do not replace the theorem’s asymptotic proof. |
| C3 | `check_theorem_33_dynamic` | Paper Algorithms 5–6 at `d=16,T=8192`, with 8, 32, and 128 switches; zero direct violations; 95% margin lower bound `1466.334`. | The grid tests the executable subroutine, not every comparator sequence. |
| C4 | `check_theorem_42_high_probability` | 27 settings across three horizons, three bounded loss families, and three deltas; empirical coverage `1.0`, Wilson lower bound `0.9630`; maximum tight-proxy multiplier `2.108`. | The envelope uses one explicit logarithm to represent suppressed `\widetilde O` factors; it is not a universal probability proof or hidden-constant identification. |
| C5 | `check_theorem_52_lower_bound` | The zero-action policy fails the paper’s displayed small-action step in `5/5` regimes and satisfies the corrected `Δ√d`-scaled step in `5/5`; construction checks pass on 12 grid points. | This targets a load-bearing proof step, not the truth of Theorem 5.2. |
| C6 | `check_conjecture_53_boundary` | For bounded losses, zero action has `R_T(u) ≤ G‖u‖T`; the tested cap-to-displayed-scale ratio reaches `1/16` at `d/T=256`. | The boundary audit does not resolve the intended regime where dimension is controlled relative to horizon. |

The authoritative compact metrics are in [`outputs/verdict.json`](outputs/verdict.json).
The illustrated analysis explains the calculations in
[`reports/pablo_reproduction/report.md`](reports/pablo_reproduction/report.md).

## Reproduce the evidence

All recorded experiments used local CPU, NumPy 2.1.3, fixed seed `260328201`,
and this command:

```bash
uv run --no-cache --with numpy==2.1.3 python repro/src/verify_pablo.py
```

The implementation receives scalar feedback inside PABLO. Full loss vectors
remain available only to the verifier for regret measurement and conditional
identity diagnostics. No GPU or remote compute was used. The formal run,
command, and evidence pointers are preserved in
[`outputs/verify_run.log`](outputs/verify_run.log).

## Branch and experiment history

`main` is the reader-facing publication surface. Supporting branches preserve
the original baseline, exact reduction checks, theorem-scale experiments,
negative controls, and proof audits. The complete legacy-to-final map is in
[`BRANCH_AUDIT.md`](BRANCH_AUDIT.md).

The final branch vocabulary is:

- `main`: integrated publication surface.
- `baseline/*`: frozen original verifier and baseline environments.
- `research/*`: theorem implementations, scale experiments, and envelope audits.
- `audit/*`: proof, boundary, and negative-control audits.

Legacy `master` and `orx/*` names are retained only in the audit map as
historical provenance and are removed from the published remote.

## Repository layout

- `repro/src/pablo.py` — PABLO estimator, PFMD, dynamic, and high-probability learners.
- `repro/src/verify_pablo.py` — claim-by-claim verifier and JSON scorecard.
- `reports/pablo_reproduction/` — illustrated technical report and figures.
- `notebooks/pablo_reproduction.py` — self-contained marimo tutorial.
- `outputs/verdict.json` and `outputs/verify_run.log` — compact evidence pointers.
- `GATE_READY.md` — publication/evidence gate status.
- `STATUS.md` — current claim statuses and limitations.
- `SOURCE_MANIFEST.md` — paper-version, code, environment, and run provenance.
- `AUDIT_REPORT.md` — detailed interpretation of each claim.
- `BRANCH_AUDIT.md` — branch purpose and cleanup map.

## Citation

```bibtex
@inproceedings{jacobsen2026perturbation,
  title        = {A Perturbation Approach to Unconstrained Linear Bandits},
  author       = {Jacobsen, Andrew and Baudry, Dorian and Ito, Shinji and Cesa-Bianchi, Nicolò},
  booktitle    = {Proceedings of the 43rd International Conference on Machine Learning},
  year         = {2026},
  eprint       = {2603.28201},
  archivePrefix = {arXiv},
  primaryClass = {cs.LG},
  doi          = {10.48550/arXiv.2603.28201}
}
```

## Thank you

Thank you to Andrew Jacobsen, Dorian Baudry, Shinji Ito, and Nicolò Cesa-Bianchi
for developing PABLO, making the mathematical argument available, and clearly
exposing the reduction, regret constructions, and open lower-bound question.
This repository is an independent reproduction audit by `MachineLearning-Nerd`,
not an official implementation or statement from the authors. Divergent
evidence and unresolved scope are recorded so the work can be checked and
extended fairly.
