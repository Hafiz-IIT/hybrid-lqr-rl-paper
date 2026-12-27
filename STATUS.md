# Status

A matched synthetic scalar comparison between a discrete-time LQR baseline and a fixed bounded cubic residual has been executed in the companion repository.

- 576 frozen conditions; zero numerical failures.
- Hybrid residual lower-cost in 154/576 conditions (26.74%).
- Mean hybrid cost 2.48346; mean LQR cost 2.43676.
- Mean paired difference (hybrid − LQR): +0.04670, favoring LQR.

The result is negative for this hand-designed residual on this declared grid. No learned RL residual, formal stability result, physical/robotic validation, submission, or publication is claimed. The saturated unconstrained LQR rollout is not the constrained-optimal solution.


A post-hoc common external cost J_common = sum(x_t^2 + 0.1*u_t^2) was computed on all 576 conditions. Mean hybrid cost was 1.72742, mean LQR cost 1.70367, and mean paired difference +0.02375 (positive favors LQR). This formula is shared with the companion residual-RL study, but the plant/condition grids and action limits differ; no direct head-to-head claim is made. [CI run 52159719208](https://github.com/Hafiz-IIT/hybrid-lqr-rl-control/actions/runs/52159719208).
