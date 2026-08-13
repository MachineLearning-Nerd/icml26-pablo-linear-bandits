# Source and provenance manifest

## Paper

- Title: *A Perturbation Approach to Unconstrained Linear Bandits*
- Authors: Andrew Jacobsen, Dorian Baudry, Shinji Ito, and Nicolò Cesa-Bianchi
- Audited source: [arXiv 2603.28201v2](https://arxiv.org/abs/2603.28201v2), revised 29 May 2026 and marked ICML 2026
- Audited HTML: [arXiv HTML v2](https://arxiv.org/html/2603.28201v2)
- Current source: [arXiv 2603.28201v3](https://arxiv.org/abs/2603.28201), revised 2 August 2026
- Current HTML: [arXiv HTML v3](https://arxiv.org/html/2603.28201)
- OpenReview: [XSpBSHzJAg](https://openreview.net/forum?id=XSpBSHzJAg)

The verifier and report were written against the ICML v2 numbering. In v3,
the high-probability result is renumbered from Theorem 4.2 to Theorem 4.3.
The Appendix F small-action scaling issue discussed by this repository is
visible in both HTML versions. Version differences are called out wherever
they affect interpretation.

## Local implementation

- `repro/src/pablo.py` implements the PABLO estimator and the OLO learners used by the audit.
- `repro/src/verify_pablo.py` produces the claim-level checks and compact scorecard.
- `reports/pablo_reproduction/report.md` explains the evidence and limitations.
- `notebooks/pablo_reproduction.py` presents the evidence without requiring a rerun.

This is an independent audit implementation. It is not presented as an
official author code release.

## Evidence run

- Fixed command: `uv run --no-cache --with numpy==2.1.3 python repro/src/verify_pablo.py`
- Compute: local CPU; no GPU or remote job
- Fixed seed: `260328201`
- Formal run recorded in `outputs/verify_run.log`: `1b951540-2bf2-433c-88f2-a7b5285cb21d`
- Evidence commit recorded in the log: `0f82a5a0625b8ba99058ed15568feb6a9ee2764a`
- Compact output: `outputs/verdict.json`

The vector losses used for regret measurement are not supplied to the PABLO
learner; they are verifier-side data used to check identities and certificates.

## Scope boundary

The experiments use finite dimensions, horizons, seeded loss families, and an
explicit representative logarithmic envelope for `\widetilde O` notation.
They support the listed finite contracts and expose counterexamples to the
listed literal statements. They do not replace universal mathematical proofs.
