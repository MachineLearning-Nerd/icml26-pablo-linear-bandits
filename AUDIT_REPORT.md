# Claim audit report

This report separates the paper statement, the executable producer, the
observed evidence, and the conclusion that the evidence can support.

## Claim 1 — PABLO reduction

The source scope is Proposition 2.1, Corollary 2.2, and Proposition 2.3. The
verifier enumerates all signed eigenvector perturbations for exact estimator
identities, then runs the reduction with Euclidean OGD. The final output reports
maximum bias `4.68e-14`, maximum second-moment relative error `5.93e-15`, and
mean bandit regret `16.205` against a mean two-certificate bound of `101.546`.
The finite reduction is `VERIFIED_SCOPED`; the result is not a universal proof.

## Claim 2 — Theorem 3.1 static PFMD

The producer uses the paper-relevant Jacobsen–Cutkosky parameter-free mirror
descent update rather than a generic coin-betting proxy. Across the declared
finite scales through `d=32,T=2048`, direct certificate violations are zero and
the aggregate 95% lower margin is `669.874`. This is
`VERIFIED_SCOPED` evidence for faithful finite instantiations, not an empirical
proof of the asymptotic theorem or all comparator regimes.

## Claim 3 — Theorem 3.3 dynamic regret

The audit implements the paper’s Algorithms 5–6 without giving the learner the
future path length. At `d=16,T=8192` it tests 8, 32, and 128 switches, with path
lengths `8.485`, `33.941`, and `135.765`. All direct certificates pass and the
aggregate 95% lower margin is `1466.334`. The result is
`VERIFIED_SCOPED`; conservative certificates and finite paths limit the claim.

## Claim 4 — high-probability guarantee

The repository’s code uses v2’s Theorem 4.2 label; the current v3 paper calls
the corresponding result Theorem 4.3. The producer runs the Zhang–Cutkosky
optimistic composite learner over three horizons, three bounded loss families,
three delta values, and 64 repetitions per setting. All 27 settings cover under
one explicit `log(T/delta)` factor representing a suppressed polylogarithm; the
Wilson lower coverage is `0.9630`. The coefficient-one displayed-rate proxy is
kept as a negative control and reaches a required multiplier of `2.108`.

The conclusion is `VERIFIED_SCOPED_WITH_ENVELOPE`: the declared finite envelope
is supported, while the negative control shows that the result must not be
reported as a coefficient-one bound or a universal hidden-constant estimate.

## Claim 5 — Theorem 5.2 and Appendix F

Appendix F defines `Delta=1/(8 sqrt(T))`, a signed hypercube of parameters, and
the comparator `u_theta=-sign(theta)/sqrt(d)`. The paper first writes regret in
physical units with a `Delta` factor and later derives a normalized reward gap.
In the small-action paragraph it states that a round with `||x_t||^2 <= 2/3`
contributes at least `1/6` and concludes `R_T >= E[S_tau]/6`.

That step omits the physical factor `Delta*sqrt(d)`. For the legal policy that
always plays zero, actual expected regret is `Delta*sqrt(d)*T`, while the
unscaled displayed step demands `T/6` when `S_tau=T`. The verifier reproduces
the violation in all five declared regimes and verifies the corrected scaled
step. The later randomization-hammer branch does contain `Delta*sqrt(d)` and
the construction checks pass, so this is a load-bearing proof inconsistency,
not a disproof of the lower-bound theorem statement. The status is
`FALSIFIED_PROOF_STEP`.

## Claim 6 — Conjecture 5.3

The paper leaves open the displayed minimax rate
`Theta(||u|| sqrt(T (d vee log ||u||)))`. Under bounded losses, the legal
zero-action policy has the deterministic upper bound `R_T(u) <= G||u||T`.
When `d/T` is unbounded, this cap is asymptotically smaller than the displayed
`||u|| sqrt(Td)` scale; the tested boundary reaches a ratio of `1/16` at
`d/T=256`. This falsifies the literal unqualified dimension-uniform form.

It does not resolve the intended regime with dimension controlled relative to
horizon, and it does not prove or disprove the conjecture there.

## Overall interpretation

The internal scorecard’s `12/12` means that each of six anchors has a named
producer and a terminal evidence interpretation. It is not a paper score. The
claim-level result is four scoped finite supports, one falsified proof step,
and one falsified unqualified boundary form, with the official external score
remaining `5/12` pending rejudgment.
