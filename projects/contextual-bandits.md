# contextual-bandits

Contextual bandits in NumPy: LinUCB and linear Thompson sampling, measured in cumulative regret against greedy and context-free baselines, plus a drift experiment that shows what a stale posterior costs.

## What it is

Four agents share one interface: epsilon-greedy (ridge regression per arm), UCB1, disjoint LinUCB (Li et al. 2010) and linear Thompson sampling in the Agrawal-Goyal form, which samples one theta tilde per arm from N(mu, v^2 A^-1) and acts greedily on it. Environments are a linear bandit, a context-free Gaussian bandit and a drifting variant whose arm weights rotate halfway through. Eight tests cover the UCB1 bonus, the LinUCB variance shrink along an observed direction, Thompson's posterior converging to the true weights, and per-step regret ordering.

## What the experiments show

Eight arms, five features, unit noise, 20 seeds at T = 5000: LinUCB 224 cumulative regret, Thompson 265, epsilon-greedy 899, and UCB1 7178. The last row is the point of the repo: UCB1 is a fine algorithm that never sees the context, so it cannot follow the per-round best arm and loses almost linearly. Context-blindness costs 30 times what imperfect exploration costs.

The LinUCB bonus sweep comes out shallower than textbooks suggest: alpha 0.05 gives 241, the best value (0.5) gives 220, alpha 2.0 gives 228. When arm gaps are large relative to noise, most of the regret is spent in the first few hundred rounds, and the bonus size stops mattering much after that.

Drift, weights rotating at t = 2500, Thompson with v 0.5: keeping the stale posterior costs 2453 regret after the switch against 238 for an agent that restarts. The posterior is not wrong, it is just about the old world; a fresh one re-learns in a few hundred rounds.

## Files

- `bandits/agents.py`: the four agents
- `bandits/envs.py`: linear, context-free and drifting environments
- `tests/`: eight tests
- `experiments/`: the three experiments, `assets/results.json`, one three-panel figure
