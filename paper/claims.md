# Claims Ledger

| Claim | Status | Boundary |
|---|---|---|
| Scalar discrete Riccati iteration is implemented | Demonstrated in code | Selected scalar synthetic plant and weights |
| Unconstrained scalar LQR gain is computed | Demonstrated in code | Does not solve actuator-constrained optimal control |
| Matched LQR/fixed-residual rollout comparison is implemented | Demonstrated in code | Same plant, disturbance, horizon, saturation and cost weights |
| Fixed bounded cubic residual is implemented | Demonstrated in code | Hand-designed deterministic residual |
| Learned RL residual is implemented | No | No trained policy in this repository |
| Fixed cubic residual improves cost across the declared 576-condition grid | Not supported | Lower cost in 26.74% of conditions; mean cost worse than LQR |
| Scalar Riccati/LQR comparator is exercised over a 576-condition synthetic grid | Demonstrated in CI | Grid-specific finite-horizon result only |
| Formal stability or safety guarantee | Not claimed | Finite-horizon simulation only |
| Physical or robotic validation | Not established | Synthetic scalar plant only |
| Peer-reviewed publication or arXiv submission | No | Manuscript in preparation |
| A post-hoc common cost J_common = sum(x_t^2 + 0.1*u_t^2) is reported on all 576 conditions | Demonstrated in CI | Shared metric formula with residual-RL study; different plant/condition grids and action limits; not a direct comparison |
