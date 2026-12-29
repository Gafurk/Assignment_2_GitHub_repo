# Assignment 2 — MDP and Dynamic Programming for a Stochastic Warehouse Robot

GOOP 3210 Reinforcement Learning for Big Data · Gafur Khussanbayev, ID 242018, group BDA2402

The notebook formulates the warehouse task as a finite MDP, builds its transition model `P[s][a]` in the Gymnasium format and implements iterative policy evaluation, policy iteration and value iteration from scratch with NumPy. It then studies the effect of the discount factor, verifies V*(start) by Monte Carlo simulation and runs the same functions unchanged on FrozenLake 8×8.

Individual configuration: N = 7, N_OBST = 11, N_HAZ = 2, SLIP = 0.1, GAMMA = 0.9, HAZARD_REWARD = −30.

## Files

| File | Content |
|---|---|
| `Assignment_2_Khussanbayev_242018.ipynb` | executable notebook with all code, tables and figures |
| `Assignment_2_Report_Khussanbayev_242018.pdf` | PDF report |
| `figures/` | figures used in the report |

## Run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute Assignment_2_Khussanbayev_242018.ipynb
```

The full notebook runs in under a minute on a laptop. All results are reproducible: every random generator is seeded from the Student ID.

## Main results

| | Value |
|---|---|
| V*(start), γ = 0.9 | 5.383 (policy iteration and value iteration agree to 4e-12) |
| Value iteration | 41 sweeps |
| Policy iteration | 6 iterations, 596 evaluation sweeps |
| Monte Carlo, 5 × 1,000 episodes | mean return 5.401, 95 % CI [5.303, 5.498] |
| FrozenLake 8×8, γ = 0.99 | V*(start) = 0.4146, success 62.6 % vs 0.2 % random |

## Declaration of AI use

This work was prepared with the assistance of Claude (Anthropic), an AI assistant, which was used to write the code and run the experiments.
