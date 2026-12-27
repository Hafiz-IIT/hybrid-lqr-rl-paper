# Status

A matched synthetic scalar comparison between a discrete-time LQR baseline and a fixed bounded cubic residual has been executed in the companion repository.

- 576 frozen conditions; zero numerical failures.
- Hybrid residual lower-cost in 154/576 conditions (26.74%).
- Mean hybrid cost 2.48346; mean LQR cost 2.43676.
- Mean paired difference (hybrid − LQR): +0.04670, favoring LQR.

The result is negative for this hand-designed residual on this declared grid. No learned RL residual, formal stability result, physical/robotic validation, submission, or publication is claimed. The saturated unconstrained LQR rollout is not the constrained-optimal solution.
