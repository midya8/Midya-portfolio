# hopfield-numpy

Classic and modern Hopfield networks from scratch in NumPy, measured on
retrieval capacity: how many patterns a fixed-size network stores and
still retrieves from a corrupted cue.

## What the code does

- The classic network builds Hebbian weights `W = sum mu mu'/d` with a
  zero diagonal and updates asynchronously one bit at a time, in a
  fixed order so runs are reproducible.
- The modern network stores patterns as rows of a matrix P and
  retrieves with `xi <- P' softmax(beta P xi)`, one step of descent on
  a logsumexp energy. With the patterns as both keys and values this
  is exactly the attention kernel, which is the connection that made
  these networks interesting again.
- The softmax uses the log-sum-exp shift, so beta = 50 with scores in
  the thousands stays finite.

## What the results show

- Classic capacity: dim 100, 15%-corrupted cues, 30 trials per load.
  Success is 1.00 up to alpha = 0.08, 0.73 at 0.14, 0.10 at 0.20, and
  0.00 at 0.25. The knee sits at the textbook 0.138 load. Every
  failure converged to a spurious mixed state, never to a different
  stored pattern: past capacity the network invents rather than
  misfiles.
- Modern capacity: the same protocol, perfect retrieval at M = 100,
  1000 and 10000 (alpha = 1, 10, 100) at every beta in {2, 5, 10},
  converging in a mean of 2 iterations. With 15% corruption the true
  pattern still outscores its 9,999 random rivals by about d - 2*15
  points, so the softmax picks it in one step.
- The fine print: the modern win is bought with memory and compute.
  Classic retrieval costs a 100x100 product; modern at M = 10,000
  costs a 10,000x100 product, about 100 times more per retrieval,
  while storing M d numbers instead of d^2 weights.

## Limits

Random bipolar patterns only: nearly orthogonal, which is precisely
the regime where the modern update is unbeatable. Correlated patterns
would shrink the score gap and are untested here. The capacity sweep
stops at alpha = 100; the exponential-capacity claim is not probed
past the point where our protocol stops distinguishing. The classic
asynchronous update cycles on some inputs, capped at 100 sweeps.
