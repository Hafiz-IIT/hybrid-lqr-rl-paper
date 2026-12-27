# Reproducibility

Canonical code: https://github.com/Hafiz-IIT/hybrid-lqr-rl-control

From a clone of the companion repository:

```bash
python -m unittest discover -s tests -v
python demo.py
python run_lqr_sweep.py
```

The CI workflow runs all tests, the demo and the 576-condition matched sweep. The archived output is attached to [workflow run 51772814479](https://github.com/Hafiz-IIT/hybrid-lqr-rl-control/actions/runs/51772814479) as `hybrid-lqr-matched-sweep`.

The sweep compares the fixed bounded cubic residual with scalar LQR under identical plant, initial state, constant disturbance, horizon, actuator saturation and quadratic cost weights. It completed 576 conditions without numerical failures. The result is synthetic scalar finite-horizon evidence only. Saturating the unconstrained LQR policy does not make it constrained-optimal.
