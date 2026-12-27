# Matched Scalar LQR and Fixed-Residual Control

**Status: research manuscript in preparation; not submitted or published.**

This repository contains the manuscript and executed synthetic benchmark for a matched comparison between a scalar discrete-time LQR baseline and a fixed bounded cubic residual.

## Files
- `paper/main.tex` — manuscript source
- `paper/EXPERIMENT_PROTOCOL.md` — executed 576-condition protocol and limitations
- `paper/claims.md` — claim ledger
- `paper/reproducibility.md` — companion commands and artifact
- `results/manifest.json` — experiment metadata

## Executed result

The companion code completed 576 synthetic conditions without numerical failures. The fixed residual achieved lower cost in 154/576 cases (26.74%). Mean hybrid cost was 2.48346 versus 2.43676 for LQR; the mean paired difference was +0.04670, favoring LQR. This is a negative result for the chosen hand-designed residual. See [CI run 51772814479](https://github.com/Hafiz-IIT/hybrid-lqr-rl-control/actions/runs/51772814479).

## Build

Requires LaTeX with geometry, AMS math, booktabs and hyperref packages.

    make pdf
    make clean

## Evidence boundary

Scalar synthetic finite-horizon comparison only. The residual is fixed, not learned. The saturated unconstrained LQR rollout is not constrained-optimal. No formal stability, physical-system or robotics claim is made.

Companion code: https://github.com/Hafiz-IIT/hybrid-lqr-rl-control


## Shared external cost metric

The 576-condition sweep also reports the post-hoc common metric J_common = sum(x_t^2 + 0.1*u_t^2). Mean hybrid common cost was 1.72742; mean LQR common cost was 1.70367; paired difference was +0.02375 (positive favors LQR). The same formula appears in the companion residual-RL study, but the plant/condition grids and total-action limits differ; this is not a direct controller comparison. [CI run 52159719208](https://github.com/Hafiz-IIT/hybrid-lqr-rl-control/actions/runs/52159719208).
