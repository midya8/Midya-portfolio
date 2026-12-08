# gbdt-lite

Gradient boosting from scratch on NumPy: a CART regression tree with
weighted leaves, squared-loss boosting for regression and logistic-loss
boosting with Newton leaf steps for classification. The leaf update is the
same one XGBoost uses, sum(g) / sum(h), arrived at through the weighted-mean
leaf of the shared tree.

On a Friedman-style target (10 features, noise 1.0, 20 seeds, n = 1000) it
reaches 1.49 test RMSE against 2.94 for a single depth-5 tree and 4.98 for
the mean. Depth 3 is the sweet spot and the learning rate matters less than
expected between 0.05 and 0.2. Two moons: 98.4% accuracy with 100 rounds.

Code: https://github.com/midya8/gbdt-lite
