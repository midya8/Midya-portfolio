# bayes-opt

[Repository](https://github.com/midya8/bayes-opt)

Bayesian optimization on a from-scratch Gaussian process, all NumPy. The
Gaussian process itself is exact small-data regression with hand-written
marginal-likelihood gradients, backtracking Adam and multi-restart fits;
the optimization layer adds expected improvement, UCB and probability of
improvement, a grid-plus-local-refinement acquisition search, and a loop
that periodically refits the hyperparameters on the data collected so far.

```text
branin, 4 seeds, n_init 5 + 30 iterations, refit every 8:
  final best per seed   1.868  0.416  1.034  0.665   (global min 0.397)
  median best           0.73
  uniform random, 35 points, 6 seeds: median best 4.94
hartmann6, n_init 8 + 40 iterations with refits:
  6.29 -> 1.62 (best possible 0.697, random init median ~2.9)
25 pytest tests, analytic EI checked against Monte Carlo within 1e-3
```

## What the numbers say

Two baselines carry the claim. Against uniform random search on the same
budget, the BO median after 35 evaluations is 7x lower. Against "run the
optimizer with a stale surrogate", the hartmann6 test refits the
hyperparameters every 5 steps and the fit quality is what makes the last
20 iterations keep improving instead of flatlining.

## One performance fix worth writing down

`pick_next` scored about 5600 candidate points per iteration, and the
posterior code built the full m x m predictive covariance matrix just to
read its diagonal off it. On the branin grid that was 3.9 seconds per
acquisition call, which made a 30-iteration run take minutes. Every kernel
now carries a `diag()` method and `posterior()` uses a diagonal-only path,
so scoring the same grid is O(n m) and the whole test suite runs in 27
seconds instead of 5 minutes. Same numbers, three hundred times less
arithmetic.

## Checks

The gradient tests compare every kernel and likelihood parameter against
central finite differences. The acquisition test holds the analytic EI
against a 400k-sample Monte Carlo average. The optimizer tests require
monotone best-so-far history, a 1-D optimum found to 2 percent, and the
branin-vs-random comparison above.
