# vae-numpy

[Repository](https://github.com/midya8/vae-numpy)

A variational autoencoder written from scratch in NumPy. The encoder and
decoder are small MLPs and every gradient is hand-written, including the
reparameterization path and the KL term. The likelihood is Bernoulli over
16x16 binary images: rings, squares and crosses drawn at random positions
and sizes, deterministic under a seed. A KL annealing hook exposes beta
as an argument rather than hiding it, which turns posterior collapse into
a measured quantity.

```text
3,000 train / 600 test images, 12,000 steps, batch 64, Adam 2e-3, latent 8:
  test recon BCE per pixel   VAE 0.0251, VAE annealed 0.0224, AE 0.0205
  active units (KL > 0.005)  plain 6 of 8, annealed 8 of 8
  linear probe               VAE latent 0.797, AE code 0.888, raw pixels 0.998
10 pytest tests, analytic KL checked against a 2M-sample Monte Carlo
```

## What the numbers say

The comparison that matters is the one people usually skip: an
autoencoder with identical layer sizes reconstructs better (0.0205 vs
0.0224 annealed) and its code probes better for shape class (0.888 vs
0.797). That is the standard trade, stated plainly instead of hidden
behind a single headline number. What the VAE buys is a prior-aligned
latent space: interpolations between class pairs stay on plausible
shapes, and the per-unit KL makes collapse visible. Without annealing,
4 of 8 units collapse (per-unit KL between 0.0015 and 0.0076); ramping
beta over the first 3,000 steps lifts every unit above 0.4 nats and also
improves reconstruction.

At latent 2 the posterior means of rings and squares overlap heavily
while crosses occupy a tight central region, so the 2D map is honest
about what 2 dimensions cannot hold. Mid-range interpolation frames
between a ring and a square pass through broken cross-like shapes
rather than a clean hybrid; the square-to-cross path stays clean.

## Checks

Layer backward passes and the full ELBO gradient are compared against
central finite differences at nine weight entries plus one bias. The
analytic KL is held against a 2-million-sample Monte Carlo estimate.
Dataset tests pin determinism, binary pixels, balanced classes and ink
bounds. Training tests require the objective to fall and evaluations to
be deterministic, and reconstructions are bounded in [0, 1].
