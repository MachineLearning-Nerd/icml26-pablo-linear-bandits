# Current status

## Scientific outcome

`MIXED_RESULTS`

| Claim | Status | Short interpretation |
|---|---|---|
| C1 | `VERIFIED_SCOPED` | The estimator identities and finite OGD reduction agree on the declared grids. |
| C2 | `VERIFIED_SCOPED` | Faithful finite PFMD certificates pass; this is not a replacement for the theorem proof. |
| C3 | `VERIFIED_SCOPED` | Faithful finite dynamic Algorithms 5–6 certificates pass; universal path-sequence coverage is not claimed. |
| C4 | `VERIFIED_SCOPED_WITH_ENVELOPE` | The finite high-probability audit passes under one explicit factor for suppressed `\widetilde O` terms. |
| C5 | `FALSIFIED_PROOF_STEP` | Appendix F’s small-action inequality is dimensionally inconsistent as written; Theorem 5.2 itself is not declared false. |
| C6 | `FALSIFIED_LITERAL_UNQUALIFIED_FORM` | The displayed Conjecture 5.3 scale cannot hold uniformly when `d/T` is unbounded; its intended regime remains open. |

## Evidence gates

`EVIDENCE_RELEASE_GATE = PASSED` because every claim has a named producer,
recorded output, explicit scope, and a terminal interpretation.

`STRICT_PAPER_CLAIM_GATE = NOT_READY` because C5 contains a proof-step
counterexample and C6 fails as a literal dimension-uniform statement. The
finite positive results for C1–C4 do not prove the corresponding universal
theorems.

The historical official result is `5/12`; external rejudgment of this revision
is pending and no new score is claimed.

## Reproduction

```bash
uv run --no-cache --with numpy==2.1.3 python repro/src/verify_pablo.py
```

The fixed run uses local CPU and no GPU or remote execution. The root output is
a compact coverage scorecard; read [`AUDIT_REPORT.md`](AUDIT_REPORT.md) and
[`publication_gate.json`](publication_gate.json) for the claim-level meaning.
