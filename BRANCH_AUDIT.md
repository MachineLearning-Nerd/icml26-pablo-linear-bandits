# Branch audit and rename map

The original repository had `main`, `master`, and thirteen `orx/*` branches.
The final remote keeps the same history as fifteen descriptive branches:
`main` plus fourteen supporting refs. Legacy names are recorded here for
provenance and removed from the published remote.

## Legacy-to-final map

| Legacy ref | Final ref | Purpose |
|---|---|---|
| `main` | `main` | Integrated publication surface and current evidence snapshot |
| `master` | `baseline/original-6-6` | Original 6/6 verifier baseline |
| `orx/baseline-existing-6-6-verifier` | `baseline/existing-6-6` | Existing-environment baseline, same original tip |
| `orx/baseline-pre-existing-verifier-no-cache` | `baseline/no-cache` | No-cache baseline control, same original tip |
| `orx/baseline-pre-existing-verifier-valid-environment` | `baseline/valid-environment` | Valid-environment baseline, same original tip |
| `orx/dimension-gap-mechanism` | `research/dimension-gap` | Measures the expected-moment versus support dimension gap |
| `orx/exact-pablo-estimator-and-reduction-checks` | `research/exact-estimator-reduction` | Exact estimator identities and Proposition 2.3 reduction |
| `orx/faithful-high-probability-pablo-audit` | `audit/high-probability` | Faithful high-probability learner audit |
| `orx/faithful-pfmd-dynamic-and-lower-bound-audits` | `audit/pfmd-dynamic-lower-bound` | PFMD, dynamic, and lower-bound audit foundation |
| `orx/full-scale-reduction-and-theorem-stress-suite` | `research/full-scale-theorem-stress` | Enlarged reduction, PFMD, dynamic, and high-probability stress suite |
| `orx/held-out-high-probability-scale-validation` | `audit/held-out-high-probability` | Held-out high-probability scale validation and negative control |
| `orx/independent-reduction-and-appendix-f-counterexam` | `audit/appendix-f-counterexample` | Independent reduction and Appendix F proof-step counterexample |
| `orx/non-toy-theorem-and-conjecture-boundary-audit` | `audit/conjecture-boundary` | Theorem-scale audit and Conjecture 5.3 boundary |
| `orx/perturbation-scale-negative-control` | `audit/perturbation-negative-control` | Perturbation-scale out-of-domain control |
| `orx/theorem-consistent-high-probability-envelope-aud` | `research/theorem-consistent-envelope` | Explicit-envelope high-probability audit |

The three original baseline branches share one tip, and the final branches
intentionally preserve them as separate provenance labels. No new `orx/*`
branch should be added.

## Naming rules

- `main` is the only default/publication branch.
- `baseline/*` is for frozen historical controls.
- `research/*` is for implementations, scale experiments, and integrated evidence.
- `audit/*` is for validation, negative controls, and proof/boundary audits.

## Identity requirement

Every reachable commit on every final branch must use:

```text
MachineLearning-Nerd <MachineLearning-Nerd@users.noreply.github.com>
```

## Publication checks

After cleanup, verify:

- repository name `icml26-pablo-linear-bandits`;
- default branch `main`;
- exactly the fifteen final branches listed above;
- no remote `master` or `orx/*` refs;
- all reader-facing audit files are reachable from `main`;
- every reachable author and committer uses the required identity;
- local `main` tracks `origin/main` with a clean worktree.

## Live verification

Verified on 2026-08-14 after publication cleanup:

- Repository: `MachineLearning-Nerd/icml26-pablo-linear-bandits`.
- Homepage: `https://arxiv.org/abs/2603.28201`.
- Default branch: `main`.
- GitHub exposes exactly the fifteen final branches listed above.
- The remote has no `master` branch and no `orx/*` branch.
- All reachable local and published history uses
  `MachineLearning-Nerd <MachineLearning-Nerd@users.noreply.github.com>` for
  both author and committer.
- The README, gate, status, source manifest, audit report, publication JSON,
  output boundary, and branch audit are reachable from `main`.
- The local `main` branch tracks `origin/main` and the worktree is clean.
