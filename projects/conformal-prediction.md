# conformal-prediction

Split conformal prediction in NumPy: finite-sample regression intervals, APS prediction sets, and the two standard repairs for the cases where the guarantee breaks, adaptive conformal inference under drift and weighted conformal under covariate shift.

## What it is

Split conformal scores a held-out calibration split and takes the quantile at level 1-alpha with the (n+1)-based rank, k = ceil((n+1)(1-alpha)). Under exchangeability the interval or set covers with probability at least 1-alpha in finite samples, with no distributional assumptions. What it does not buy is conditional coverage, and the experiments are built around measuring exactly where that gap shows up. Ten tests check the quantile rule against hand-worked order statistics, the marginal guarantee over 1500 resamples, APS set-size monotonicity, the ACI update direction, and the weighted quantile's behaviour as weights change.

## What the experiments show

Heteroscedastic regression, alpha = 0.1, noise growing with |x|: marginal coverage lands at 0.897 while conditional coverage slides from 0.919 at the center to 0.868 at the edge, with the interval width stuck at 2.29 against oracle widths of 1.33 to 2.80. The flat width is the whole failure mode: split conformal cannot follow local noise even when it knows it exists in aggregate.

APS on a five-class problem: coverage 0.937 against the 0.9 target with mean set size 2.19, split 1.73 labels where the classifier is confident and 3.03 where it is unsure. The sets absorb uncertainty instead of hiding it.

Noise drift, sd 0.3 jumping to 1.2 at t = 1500: a fixed band calibrated on the early regime ends at 0.30 coverage post-shift. ACI with gamma 0.02 and a 250-step window holds 0.90 post-shift, on the nominal 0.90. The controller works as advertised: every miss pushes the working level down and widens the band, and the recovery after the jump takes a few hundred steps.

Covariate shift, calibration from N(0,1), test from N(1.5,1), density ratio known in closed form: the unweighted quantile covers 0.853, the weighted quantile 0.909. The price shows up in the widths: 1.67 unweighted against 3.52 weighted, because the ratio concentrates its mass on a handful of calibration points. Weighted conformal buys back coverage with effective sample size.

## Files

- `conformal/split.py`: the quantile rule, regression intervals, APS sets
- `conformal/adaptive.py`: ACI and the weighted quantile
- `conformal/models.py`: ridge and softmax baselines
- `tests/`: ten tests
- `experiments/`: the four experiments, `assets/results.json`, one three-panel figure
