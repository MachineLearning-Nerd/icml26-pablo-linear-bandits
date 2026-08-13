# Output boundary

`verdict.json` and `verify_run.log` are compact pointers from the final local
run. Their `12/12` value is an internal claim-coverage rubric: it records that
all six paper anchors have producers and terminal evidence, not that all paper
claims pass.

For the claim-level interpretation, read:

- [`STATUS.md`](../STATUS.md) for the current verdicts;
- [`AUDIT_REPORT.md`](../AUDIT_REPORT.md) for the reasoning and limitations;
- [`publication_gate.json`](../publication_gate.json) for machine-readable status;
- [`reports/pablo_reproduction/report.md`](../reports/pablo_reproduction/report.md)
  for figures and detailed evidence.

The fixed command is:

```bash
uv run --no-cache --with numpy==2.1.3 python repro/src/verify_pablo.py
```
