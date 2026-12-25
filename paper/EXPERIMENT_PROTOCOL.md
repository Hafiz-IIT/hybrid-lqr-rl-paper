# Experiment protocol — scalar LQR and fixed-residual comparison

## Claim under test
A fixed bounded nonlinear residual may improve finite-horizon cost or state behavior over a matched scalar discrete-time LQR reference under selected model mismatch conditions. This is a hypothesis, not a result.

## Implemented methods
1. Scalar discrete-time LQR gain from iterative Riccati solution.
2. Fixed bounded cubic residual hybrid controller.
3. Matched rollout comparator with identical plant, initial state, disturbance, horizon, actuator saturation and quadratic cost weights.

The residual is not trained. The saturated LQR rollout is not the constrained-optimal solution.

## Required evaluation
Freeze a grid of plant coefficients, initial states, disturbance values, horizons and positive quadratic cost weights. Retain all cases, including Riccati non-convergence, divergent rollouts and unfavorable hybrid outcomes. Do not tune on held-out grid points.

## Metrics
Cumulative cost, terminal absolute state, peak absolute state, saturation fraction, Riccati residual, iteration count and divergence/failure count.

## Statistical reporting
Use a preregistered multi-condition sweep. Report per-condition results and aggregate uncertainty across independently defined conditions. Do not treat repeated time steps within one trajectory as independent samples.

## Current evidence
The scalar Riccati solver and matched rollout comparison are implemented. A broad frozen sweep and independent reproduction have not been completed. No learned RL, physical validation or formal stability claim is made.
