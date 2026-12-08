# HW7 submission — Blackjack

## AI-use declaration
ChatGPT was used to draft the analytical solutions, implement Python algorithms and diagnostic simulator, run checks and experiments, and draft the explanations. The student must review the code and calculations, add their own genuine paper work, and follow the professor's AI-use policy. This declaration must be updated to reflect any additional tools used. No student handwriting, prior commit, public fork or official Gymnasium run is claimed.

## Setup and reproduction
Install pinned dependencies with `python -m pip install -r requirements.txt` in a virtual environment. Run `python main.py replay`, `python main.py simulate`, `python report.py`. See [README](README.md). Gamma=1, alpha=0.1. Environment reset seeds are 11, 22, 33; action RNG uses seed+100000. Evaluation uses fresh environments with seeds 1011, 1022, 1033, and a separately seeded tie-breaking RNG. Training: 50,000 games per seed and epsilon; evaluation: 10,000 per policy and seed. Safety limit: 100 actions.

**Status:** Gymnasium installation failed in the current execution environment because external package downloads were unavailable. The official code path exists but has not been executed. The actual diagnostic run used Python 3.13.5, NumPy 2.3.5, pandas 2.2.3 and matplotlib 3.10.8; see [versions](outputs/offline/versions.json). Its results below are provisional and must not be called Gymnasium results.

## Part A — Count states and actions
[Full analytical answers and comparison table](paper/Part_A.md). The counts distinguish encodings, observations, game state components and legal actions.

## Part B — Paper calculations
[Typed worked calculations](paper/Part_B.md) contain the formulas, substitutions, two model sweeps, all returns and 16 updates each for TD and Q-learning. Actual handwritten scans and proof of commit before implementation are **not provided**; the student must handle that requirement truthfully. There are no claimed handwritten originals or corrections.

## Part C — Reproduce the calculations
[Replay output](outputs/paper-replay/replay.txt) and [full 77-row comparison](outputs/paper-replay/comparison.csv). All 77 checks match within 1e-12. Full precision is retained in CSVs; differences are numerical rounding only. Example:

| Method | State / action | Sweep / pass / update | Paper result | Program result | Difference | Explanation |
|---|---|---|---:|---:|---:|---|
| Model | A | Sweep 2 | -0.3333333333333333 | -0.3333333333333333 | 0 | Match |
| MC | A | Pass 1 | -0.3333333333333333 | -0.3333333333333333 | 0 | Match |
| TD | A | Pass 2 final | -0.14003 | -0.14003 | ~0 | Floating point only |
| Q | A / hit | Pass 2 final | -0.13922 | -0.13922 | ~0 | Floating point only |

## Part D — Simulated games (offline diagnostic only)

### Fixed-policy value estimates
[Actual diagnostic results and checkpoint discussion](outputs/offline/RESULTS.md), [convergence](outputs/offline/prediction/convergence.csv), [selected states](outputs/offline/prediction/selected_states.csv). Shared compressed logs: [11](outputs/offline/prediction/seed_11/shared_games.csv.gz), [22](outputs/offline/prediction/seed_22/shared_games.csv.gz), [33](outputs/offline/prediction/seed_33/shared_games.csv.gz). Each seed folder contains three checkpoint value tables, separate usable/no-usable-ace grids, and empirical model probabilities/rewards. All nine model evaluations converged in 6–11 sweeps. Each 10,000-game run had 280 visited observations out of the 360-entry rectangular display; 80 entries are impossible soft sums below 12. No cut-offs occurred. Unobserved model pairs and missing state values are labeled; if successors are missing, zero is only an explicit boundary assumption and upstream states are flagged. No such affected states occurred in this diagnostic run.

### Q-learning and baseline evaluation

| Training seed | Policy / epsilon | Evaluation seed | Wins | Losses | Draws | Cut-offs | Mean reward |
|---|---|---|---:|---:|---:|---:|---:|
| 11 | baseline | 1011 | 2927 | 6499 | 574 | 0 | -0.3572 |
| 11 | Q-learning / 0.2 | 1011 | 4218 | 4898 | 884 | 0 | -0.0680 |
| 11 | Q-learning / 0 | 1011 | 4276 | 4816 | 908 | 0 | -0.0540 |
| 22 | baseline | 1022 | 2951 | 6440 | 609 | 0 | -0.3489 |
| 22 | Q-learning / 0.2 | 1022 | 4147 | 4983 | 870 | 0 | -0.0836 |
| 22 | Q-learning / 0 | 1022 | 4168 | 4812 | 1020 | 0 | -0.0644 |
| 33 | baseline | 1033 | 2959 | 6442 | 599 | 0 | -0.3483 |
| 33 | Q-learning / 0.2 | 1033 | 4254 | 4892 | 854 | 0 | -0.0638 |
| 33 | Q-learning / 0 | 1033 | 4229 | 4881 | 890 | 0 | -0.0652 |

### Plots and learned policies
[Training curves](outputs/offline/control/training_curves.png), [frozen-policy evaluation plot](outputs/offline/control/evaluation.png), [training CSV](outputs/offline/control/training_curves.csv), [evaluation CSV](outputs/offline/control/evaluation.csv). The six per-run control folders contain Q-values, greedy hit/stick/tie tables, and visit counts split by usable ace. See [coverage and full results](outputs/offline/RESULTS.md).

### Explain your results
Model-based learning estimates P and R then evaluates the fixed policy synchronously. Every-visit MC averages complete returns, and TD(0) incrementally estimates V using the observed reward and successor estimate. These three are prediction methods, whereas Q-learning is control: it estimates action values and selects greedy or exploratory actions. Terminal transitions have zero continuation, so the target is the immediate reward. A usable ace allows the total to drop by ten on some hits, changing the risk of busting. An unvisited action's initial zero is not evidence; epsilon=0.2 generally improves action coverage. In this diagnostic run, it covered both actions in 279–280 states, versus 260–265 for epsilon=0. All six trained policies improved on their paired baseline, but all mean rewards were negative. Epsilon=0 produced higher evaluation rewards for seeds 11 and 22, while epsilon=0.2 did better for seed 33. Seed variation and constant-step-size noise prevent any guarantee of improvement or optimality. No exact reference is supplied. These observations apply only to the offline run; the official Gymnasium results must be generated and analyzed separately.
