# glasso-numpy

Graphical lasso for sparse precision matrices, from scratch in NumPy: FISTA proximal gradient on the Gaussian log-likelihood, a nodewise lasso baseline, and BIC/eBIC selection over a lambda path.

## What it is

The graphical lasso minimizes -logdet(Theta) + tr(S Theta) + lam * ||Theta||_1 over the off-diagonal entries, keeping the diagonal free so Theta stays positive definite. The smooth part is the Gaussian log-likelihood with gradient (S - Theta^{-1}); the proximal operator soft-thresholds the off-diagonal. Each step costs one matrix inverse, so a sweep is O(p^3). Nine tests cover the proximal operator, the KKT stationarity condition at the optimum, monotone descent, recovery of a known chain structure, and the huge-lambda limit where Theta = diag(S)^{-1} exactly.

## What the experiments show

Chain-plus-hub graphs, 28 true edges, p = 30, partial correlations 0.4, four seeds per n. Edge F1 against the true graph: 0.18 at n = 60 rising to 0.63 at n = 480 for the BIC-selected lambda, with the oracle lambda reaching 0.88. The interesting gap is between the estimator and the selection rule: at every n the oracle path beats BIC selection by a wide margin, so most of the missing recovery is lambda choice, not the solver.

Two specific failures showed up and stayed. First, BIC is conservative at small n and picks nearly empty graphs, which costs recall before it wins precision. Second, the degree-3 hub vertices come back much later than ordinary chain edges: at n = 240 the BIC path recovers on average 2.0 of the hub's 4 edges while eBIC recovers none, even though overall F1 is already 0.51. eBIC's extra penalty for many parameters pushes it even sparser than BIC everywhere in this range.

The nodewise lasso baseline (regress each variable on the rest, symmetrize by the AND rule) matches plain glasso at n = 120 and does better in the dense regime: higher true positive rate at a similar false positive rate, ending at F1 0.62 at n = 480. The optimization story had two real debugging phases worth recording: a first blockwise coordinate descent version failed 6 of 9 tests, and the FISTA rewrite needed the proximal step rescaled by the step size (threshold lam/L, not lam) before the objective decreased at all, plus a fallback to plain gradient steps whenever the momentum iterate stopped improving.

Runtime is honest: p = 40 with an 8-value lambda path takes about 0.1 s on one core.

## Files

- `glasso/model.py`: glasso (FISTA with backtracking line search), nodewise lasso, BIC/eBIC selection, KKT check
- `tests/`: nine tests, all against hand-worked references
- `experiments/run_experiments.py`: recovery curves over n, lambda paths, hub degrees; writes `assets/results.json`
- `experiments/make_figure.py`: edge F1 and hub degree versus n
