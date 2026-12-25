# Limitations

The plant is scalar and synthetic. The residual is a fixed hand-designed cubic function, not a learned RL policy. The LQR gain is derived for the unconstrained quadratic problem; applying actuator saturation to its rollout does not make it optimal for the constrained problem. The current comparator does not establish robust stability across plant families, stochastic disturbance performance, or physical-system validity.

A frozen multi-condition experiment matrix, uncertainty analysis and independent reproduction remain outstanding. Bounded residual magnitude and low finite-horizon cost are not formal stability or safety guarantees.
