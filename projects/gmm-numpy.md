# gmm-numpy

Gaussian mixture models in NumPy: EM fitting with full covariances, k-means++ initialization, restarts whose spread you can inspect, and BIC model selection.

## What it is

Log-space responsibilities via per-component Cholesky factors with a jitter fallback, EM updates for weights, means and covariances with a small ridge so a starving component cannot divide by zero, k-means++ seeding plus Lloyd iterations as the default start, and a restart wrapper that returns every start's log-likelihood, not just the winner. Fourteen tests compare against closed-form references: single-component EM against the sample MLE to 1e-6, manual log-density evaluation, sampling moments, EM monotonicity across seeds, and recovery of well-separated two- and three-cluster truths.

## What the experiments show

Recovery is clean down to moderate overlap. On a 3-component truth at equilateral separations of 1.5 and up, aligned max-abs parameter error stays between 0.017 and 0.032 over 8 restarts, and the restarts agree; only at separation 0.7 does the spread open (0.08 to 0.14).

The interesting number is the initialization. Twenty plain random starts (means at random data points) land within 1 nat of the best fit only 6 times out of 20 at separation 1.0, and 5 of 20 at 0.7. Twenty k-means++ starts: 20 of 20 at both. Random-restart EM is a fine strategy if you run enough of them and actually look at the spread; k-means++ mostly removes the need.

BIC picks the right model. On 4000 samples from the 3-component truth, BIC over k=1..6 bottoms at k=3 (19537.6), ahead of k=2 (20316.3) and k=4 (19573.6).

Two honest edges got measured rather than smoothed over. On 60 points on a line in 8-D, the unregularized fit does not crash: the tiny measurement noise keeps the scatter invertible with a minimum eigenvalue of 1.9e-7, and it buys 66 nats of training likelihood by squeezing flat directions into the covariances. The 1e-6 ridge gives that up for a floor of 1.3e-6. And fitting 3 components to data that is really one Gaussian kills nothing: the components share the mass at about a third each and the likelihood lands within 0.002 nats per sample of the single-Gaussian MLE. Overfitted mixtures are near-degenerate, which is the concrete reason the likelihood alone cannot choose k.

## Files

- `gmm/model.py`: GaussianMixture, k-means++, fit, fit_restarts, bic, parameter alignment
- `gmm/logmath.py`: logsumexp
- `tests/`: fourteen tests against closed-form and brute-force references
- `experiments/run_experiments.py`: recovery vs separation, init comparison, BIC sweep, singular-covariance case; writes `assets/results.json` and `assets/results.png`
