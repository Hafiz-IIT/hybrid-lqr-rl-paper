# Experiment protocol — scalar LQR and fixed-residual comparison

## Research question
Does the fixed bounded cubic residual improve finite-horizon cost or state behavior over a matched scalar discrete-time LQR rollout on the declared synthetic parameter grid?

## Implemented methods
1. Scalar discrete-time LQR gain from iterative Riccati solution.
2. Fixed bounded cubic residual hybrid controller.
3. Matched rollout comparator with identical plant, initial state, disturbance, horizon, actuator saturation and quadratic cost weights.

The residual is not trained. The saturated unconstrained LQR rollout is not the constrained-optimal solution.

## Executed evaluation
The companion runner `run_lqr_sweep.py` completed 576 deterministic grid conditions in CI with zero numerical failures. The grid varies plant coefficients, initial states, constant disturbances and positive quadratic cost weights. All matched conditions are retained.

Results:
- Hybrid lower-cost conditions: 154/576 (26.74%).
- Mean hybrid cost: 2.4834588915.
- Mean LQR cost: 2.4367598308.
- Mean paired cost difference (hybrid − LQR): +0.0466990607.
- Median paired difference: +0.0102403475.
- Minimum/maximum paired difference: −0.1034129280 / +0.5507182965.

The fixed residual is worse on average in this grid. This is a negative result for this residual design, not evidence against learned residual controllers generally.

## Metrics and limitations
The runner records cumulative cost, terminal error, peak state, saturation fraction and solver diagnostics. Grid-point win rate is descriptive, not a population estimate. The plant is scalar and synthetic; no stochastic disturbance distribution, hardware, physical system identification, learned policy or formal stability certificate is included.
