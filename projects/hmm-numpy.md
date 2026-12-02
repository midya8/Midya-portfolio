# hmm-numpy

Hidden Markov models in NumPy: log-space forward-backward, Viterbi decoding and Baum-Welch fitting, each recursion cross-checked against brute-force enumeration on small models.

## What it is

A 3-state, 4-symbol-alphabet HMM implemented the plain way: log-space alpha and beta recursions for likelihood, filtering and smoothing; Viterbi for the most likely path; Baum-Welch (EM) for fitting A, B and pi, with tiny pseudocounts so a starved state cannot divide by zero. Nine tests compare every output against exact enumeration on tiny models, which is how several real bugs got caught before shipping: posteriors that underflowed outside log space, a log-xi axis mix-up, a one-dimensional sequence taking a broadcast path, and a sample() reading an uninitialized state.

## What the experiments show

The interesting result is the honest one. On 8000 training samples and 5000 held out, the fitted model scores 6747.81 nats against 6743.80 for the generating model: the likelihood is fully recovered. The parameters are not. Across 8 random restarts the best fitted model stays 0.17 to 0.48 away from the truth in max-abs terms, and the spread at 8000 samples is as wide as at 2000, because the likelihood surface is nearly flat near the top: restart log-likelihoods at 2000 samples span 2648.1 to 2649.9, so EM lands wherever its init drops it and different landing spots give the same predictive distribution. That is unidentifiability, not a bug, and the README says so plainly rather than dressing up a single lucky restart.

Also measured: Viterbi versus a persistence baseline that predicts each next state as the previous one. Viterbi wins when mixing is real (0.75 vs 0.55 at stay 0.55) and loses when states barely change (0.92 vs 0.97 at stay 0.97), which is the result you would expect once you think about it and exactly what the plot shows.

## Files

- `hmm/model.py`: HMM with forward-backward, Viterbi, sampling; `baum_welch` as a module function
- `hmm/logmath.py`: logsumexp
- `tests/`: nine tests against brute-force enumeration
- `experiments/run_experiments.py`: recovery vs data size, restart spread, Viterbi vs stickiness; writes `assets/results.json` and `assets/results.png`
