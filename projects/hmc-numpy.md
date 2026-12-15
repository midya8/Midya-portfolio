# hmc-numpy

[Repository](https://github.com/midya8/hmc-numpy)

Hamiltonian Monte Carlo in pure NumPy: hand-written gradients for every target, a leapfrog integrator, Hoffman-Gelman dual averaging for the step size, a diagonal mass matrix estimated in a two-phase warmup, and jittered trajectory lengths. A tuned random-walk Metropolis runs alongside as the baseline on every comparison.

## Targets and checks

Three targets carry the runs: a correlated Gaussian (rho 0.9), a banana-shaped density, and a Bayesian logistic regression posterior on synthetic data whose exact Hessian gives the Laplace approximation. Every gradient is checked against central finite differences in the tests. Other tests cover momentum-flip reversibility of the integrator, the quadratic growth of its energy error at fixed trajectory time, effective-sample-size sanity (an iid chain and a strongly autocorrelated chain bracket the estimator), and posterior recovery on all three targets. Nine tests, a few seconds.

## Measured findings

- Acceptance against step size, 15-step trajectories on the correlated Gaussian: mean acceptance falls smoothly from 0.999 at step 0.05 to 0.80 at 0.6, then falls off a cliff. At step 0.8 the trajectories diverge and nothing is accepted. The smooth part is the integrator's quadratic energy error, checked directly by a fixed-trajectory-time test.
- Fixed trajectory lengths on the logistic posterior walk in circles: the 15-step trajectory overshoots the half period of the preconditioned Gaussian and endpoints land back near the start. Effective sample sizes collapse to 271 to 378 out of 4000 draws. Jittering the number of leapfrog steps over 1 to 15 at the same gradient budget gives 2766 to 3505, about eight times the effective samples for one extra random draw per iteration.
- At a matched 90,000 gradient evaluations per sampler per target, scored by ESS per 1,000 evaluations on the worst coordinate: on the strongly correlated Gaussian HMC with an adapted mass matrix reaches 50 against 20 for tuned Metropolis; on the banana and the logistic posterior the tuned random walk keeps pace or edges ahead.

The honest read of that last row: at two or three dimensions with cheap gradients, a well-tuned Metropolis is a strong baseline, and HMC's advantage shows where correlation structure is strong and where each gradient evaluation costs real compute. The repo scores effective samples per evaluation, not wall clock, and says so. The comparison table also carries a unit-mass HMC column, since the preconditioning is part of what makes the sampler work.

## Scope

Sampling quality only: no NUTS, no parallel chains, no divergence diagnostics beyond the acceptance curve. The mass adaptation comes from warmup sample variances and is not claimed to generalize beyond targets like these.
