# word2vec-numpy

[Repository](https://github.com/midya8/word2vec-numpy)

Skip-gram with negative sampling from scratch in NumPy. The gradients for
both the input and the output matrix are worked out by hand and checked
against central finite differences to about 1e-9. A count-based PPMI
baseline sits next to it, trained and scored on the same corpora, so the
comparison answers a specific question: what does prediction buy that
counting does not?

```text
synthetic corpus, 60k sentences, dim 32, 12 epochs, one core
              topic purity (top-5)   analogy accuracy
  skip-gram        0.600                0.928
  PPMI             0.600                0.583
text8 (first 5 MB), dim 100, 4 epochs, ~3.5 min:
  king     -> pope, philip, henry, prince, thomas, iv
  france   -> spain, portugal, italy, belgium, japan, invaded
  computer -> video, recognition, hardware, electronic, portable
```

## The corpus that makes the question measurable

Real text makes evaluation slow and fuzzy, so the package ships a generator
with known structure: 12 animal nouns in 3 habitats, each with a plural.
Singular nouns take verb s-forms ("the fox chases a rabbit"), plurals take
base forms ("the owls sleep"), and habitat partners co-occur more often.
Two things can then be measured directly: whether nearest neighbours
recover the habitat, and whether the vectors carry the singular/plural
offset well enough to finish `fox : foxes :: owl : ?`.

Neighbours are a tie: both methods see direct co-occurrence, and PPMI is
literally built from it. The analogy task is where they split. The offset
between singular and plural only exists in the vectors that were trained
to predict their contexts; projecting all 24 forms onto the learned
direction puts every singular on one end and every plural on the other.

![Training loss and the learned singular/plural direction](https://raw.githubusercontent.com/midya8/word2vec-numpy/main/assets/synth_pca.png)

## Two bugs worth writing down

The first trainer averaged each word's gradient over a whole batch of
about a thousand pairs. Loss barely moved for thousands of steps:
averaging collapses the update into the batch expectation, so every word
effectively takes one full-batch step per chunk and the slow saddle
escape at zero output vectors dominates. Small chunks with summed
updates, close to the original per-pair SGD, fixed it.

Subsampling with the standard t = 1e-3 nearly erased the singular/plural
contrast on the synthetic corpus, because the verbs that carry it are
mid-frequency and got thinned along with the function words. Raising t to
1e-2 on small corpora fixed it. The general lesson: subsampling strength
has to scale with how much of the signal lives in mid-frequency words.

## Tests

18 pytest tests, no network needed: pair generation against a reference
window loop, negative-sampling exclusions and the unigram^0.75
distribution, a hand-computed loss value, finite-difference gradient
checks on both tables (positive-context and negative rows both), and the
eval metrics on constructed inputs.
