# maml-numpy

[Repository](https://github.com/midya8/maml-numpy)

Model-agnostic meta-learning from scratch in pure NumPy: the inner loop,
and the full second-order meta-gradient built by chaining
finite-difference Hessian-vector products through the inner SGD updates.
No PyTorch, no JAX, no automatic differentiation anywhere. Trained on
the classic sinusoid few-shot regression task, with a pretrained control
that shows what meta-learning actually buys.

```text
20,000 meta steps | meta batch 4 | 10 inner SGD steps at alpha 0.01
test MSE after adaptation, 200 held-out tasks, 5-shot:
  pretrained control   3.57 mean  (2.02 median)  adaptation does not help
  first-order MAML     0.26 mean  (0.15 median)
  second-order MAML    0.21 mean  (0.08 median)
```

## The gradient that most implementations get for free

MAML trains an initialization theta so that a few gradient steps on a
new task reach low loss. The meta-gradient is d/dtheta of the loss after
`inner_steps` updates of theta. Backpropagating through the updates
needs the Jacobian of each step, `I - alpha*H`, so the chain needs
Hessian-vector products.

Autograd frameworks hand those over for free. Here each one is a central
difference of the inner-loss gradient: `(g(theta + eps*v) - g(theta -
eps*v)) / (2*eps)`, with eps scaled per direction by the parameter norm.
The product is still exact enough that a test checks it against a second
difference of the gradient directly, and another test checks the full
meta-objective gradient against finite differences of the whole
train-eval cycle. Both agree to the tolerance you would expect from
numerical differentiation, not to machine precision, which is the honest
statement of what finite-difference HVPs buy.

## What the runs show

![Adaptation curves and per-task final MSE](https://raw.githubusercontent.com/midya8/maml-numpy/main/assets/figure.png)

Three findings, all visible in the figure:

- The control cannot adapt. A network trained on the average of the
  task distribution, given 5 points from a new task, barely moves:
  3.53 mean test MSE before adaptation, 3.57 after 10 inner steps. Its
  gradient step on new data fits the support set and forgets the family.
  The meta-trained inits start at the same place (3.09 and 3.13) and end
  two orders of magnitude lower, so the gain is the initialization, not
  extra training.
- Second order wins the median clearly (0.08 vs 0.15) and the mean
  modestly (0.21 vs 0.26). The mean gap is muted by a heavy tail: a few
  large-amplitude tasks with unlucky support points stay hard for every
  init, and they dominate the mean in all three arms.
- The cost is real. Second-order training took about 3.7 minutes of CPU
  for 20k steps against about 1 minute for first order, because each
  meta step walks ten inner steps and pays two gradient evaluations per
  Hessian-vector product. On this small a network that is affordable;
  the point of the experiment is the size of the accuracy gap, which is
  modest here, not a universal claim about the trade.

## The part that did not work first

The first version of the network used ReLU. Second-order training with
ReLU diverged badly: meta-gradient norms around 1e11, training loss
rising after a few hundred steps, and 17 of 200 random tasks producing
non-finite parameters during 10-step inner SGD.

The cause is in the finite-difference HVP, not the optimizer. A ReLU's
second derivative is zero almost everywhere and undefined on the kink,
so the central difference lands on the correct answer 0 only when both
perturbations stay on the same side of the kink. Whenever a
pre-activation sits within eps of zero, the finite difference reports a
huge curvature that does not exist, and with hundreds of units the
probability that at least one sits that close in any direction is close
to one. The chain of ten `(I - alpha*H)` factors then multiplies that
garbage through every step.

Switching to tanh made it all disappear with no other changes:
divergence over the same 200-task probe went from 8.5 percent to zero,
and meta-gradient norms settled around 1. The lesson is worth more than
the code: second-order methods through a non-smooth activation are not
just awkward, they are numerically dishonest with central differences,
and the failure mode looks exactly like a learning-rate problem.

## Verification

Eight tests cover: single-task fitting converges; the inner loop
reduces loss on sampled tasks; the second-order meta-gradient matches a
finite difference of the full objective; first-order matches its own
finite-difference check; the HVP matches a second difference of the
gradient; the eval curve is monotone down on a fitted task; meta
training beats the control on held-out adaptation; and the control
itself cannot adapt. The suite runs in about 5 seconds.

## Where the idea is from

Finn, Abbeel and Levine, "Model-Agnostic Meta-Learning for Fast
Adaptation of Deep Networks", ICML 2017. The first-order ablation
follows Finn et al.'s FOMAML. The sinusoid task distribution follows the
paper's setting.
