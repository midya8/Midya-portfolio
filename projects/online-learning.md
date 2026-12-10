# online-learning

Hedge, online gradient descent and EXP3, written from scratch in NumPy, with
regret experiments that check the theory's shape rather than just the
algorithms running.

On the adversarial rotation sequence, Hedge's regret fits 0.23 sqrt(T) from
T=250 to 4000 (theory ceiling: sqrt(2 T ln N)) and grows like sqrt(ln N) as
the expert pool widens. On the leader-pays sequence, follow-the-leader
finishes with regret exactly T/2 while Hedge finishes at 26. On a two-armed
bandit whose better arm pays nothing for its first 20 rounds, EXP3 (eta 0.05,
gamma 0.05) recovers and finishes at 94 regret against the best fixed arm,
where greedy locks onto the decoy at 523 and uniform sampling pays 286.

Code: https://github.com/midya8/online-learning
