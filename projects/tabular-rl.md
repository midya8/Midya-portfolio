# tabular-rl

Tabular reinforcement learning in NumPy: value iteration as the ground truth, then Q-learning, SARSA, expected SARSA and Double Q-learning measured on cliff walking, with the failure modes left in.

## What it is

A 4x12 cliff world, a walled grid with an optional slip probability, and exact value iteration to score learned tables against. Ten tests check the planner against hand-computed values, check all four control algorithms converge to the planner's optimal return on a small grid, and pin seeded runs to be bit-reproducible.

## What the experiments show

Cliff walking, 100 seeds, 500 episodes, alpha 0.5, eps 0.1. Through the mid and late game all four algorithms sit within about a point of each other per episode (-14.8 to -16.4), and the usual "SARSA learns the safer path" story did not show up as an online advantage: SARSA was about 1.4 worse per episode than Q-learning. Double Q-learning starts much slower (-80.9 vs -52.5 over the first 50 episodes) because each table sees half the updates and selection has to agree across two noisy tables.

The interesting number is greedy extraction. Q-learning and expected SARSA land on the optimal -13 policy in 100 of 100 seeds. SARSA lands on it in 49, and the failures are not near-misses: the greedy policy walks into the wall at the start cell and stays there until a 20,000-step cap. The bump action's estimate ends up at the top of the start state's table, and under SARSA's sampled-target updates that is almost principled: a bump's target is -1 plus the value of the state you are already standing in, while every real move carries the exploration penalty baked into on-policy values. Expected SARSA averages over next actions instead of sampling one and never fails. Double Q fails 4 of 100 with the same shape at a different wall, its two tables leapfrogging each other on self-transitions.

Step size: sweeping alpha from 0.1 to 1.0 at eps 0.1, Q-learning and expected SARSA stay within 0.3 of each other everywhere, both worst at alpha 0.1 because 300 episodes is not enough at that rate. The textbook robustness gap for expected SARSA did not appear at this exploration rate.

Overestimation: a single state whose every action self-transitions with reward N(0,1), all true values 0, so any growth is the algorithm's own doing. After 1000 eps-greedy steps (300 runs, alpha 0.1), plain Q-learning's mean max Q reaches 2.31 with two actions and 2.70 with ten; Double Q reaches 1.27 and 1.45. Its target comes from the other table, which decouples the compounding and cuts the inflation roughly in half. With the noise removed both tables hold at exactly 0.00, isolating the cause: the max operator compounding reward noise, not the environment.

## Files

- `tabular_rl/envs.py`: Gridworld and Cliff
- `tabular_rl/solvers.py`: value_iteration, q_learning, sarsa with the expected variant, double_q_learning, greedy rollout
- `tests/`: ten tests against hand-computed and planner references
- `experiments/run_experiments.py`: cliff curves, alpha sweep, overestimation; writes `assets/results.json`
- `experiments/make_figure.py`: learning curves and the inflation bars
