# ARC3-solution

Team B's work on [ARC-AGI-3](https://arcprize.org/arc-agi/3/) (ARC Prize 2026). We start
from [StochasticGoose](https://github.com/DriesSmit/ARC3-solution), an exploring agent by
Dries Smit at Tufa Labs, and ask two questions: how far can better exploration go on its
own, and does a local LLM that writes rules about a game, each checked against recorded
play, add to it?

Every number below is levels completed on the 25 public games (183 levels in all) within a
fixed budget of actions per game. The main steps were adopted or rejected by a rule written
before their confirming run.

## Results

![Levels completed on the 25 public games at each step](docs/reports/impact_levels.png)

**With the full budget** (100,000 actions a game; levels summed over 3 seeds):

| Agent | What it adds | Levels | Verdict |
|---|---|---|---|
| Goose | the baseline: a small CNN that learns which moves change the screen | 54 | baseline |
| + novelty label | learns which moves reach a screen not seen before on the level | 79 | adopted |
| Adopted Goose (`mb_gated_att`) | a return map, masked progress bars, map gating, credit within an attempt | 112 (101 when run again) | adopted |
| + Glassbox guide | rules a local LLM wrote from Goose's recordings, each replay-checked | 110, against 101 beside it | passed its rule, inside the noise |

**In the first 5,000 actions** (levels a seed, seeds 11 and 12 unless noted):

| Agent | What it adds | Levels a seed | Verdict |
|---|---|---|---|
| Goose | | 8.5 | baseline |
| Adopted Goose | | 16.0 | |
| + three upgrades (`SOT`) | a bandit over map schedules, clicks chosen by shape, more training | 22.0 | exploratory |
| + Knowledge Planner | a groupmate's planner for the levels after the first | 31.0 | passed: 62 against 44 and 47, all on ft09 and lp85 |
| + explorer and six repairs | | 33.5 (seeds 18, 19) | passed: 67 against 59 and 60, mostly lp85 |

What we found:

- **Exploration did most of the work.** Two upgrades to Goose took it from 54 to 79 to
  101-112 levels. The same adopted code made 112 levels in one sweep and 101 in another,
  which is the size of the run-to-run noise.
- **The LLM's rules did not add levels.** Glassbox passed its pre-registered confirm, 110
  levels against 101, but inside the noise, and the guide's LLM-free part did no better
  when tested alone. The rules were lost at writing, not at seeing: the seeing stage
  describes 83% of a level's changes, admitted rules predict 57% of them, and the full rule
  book gets the whole screen right on 28% (5% on held-out games).
- **A planner built for two games wins those two.** A groupmate's planner, run behind
  Goose, clears ft09 in under 800 actions and, with six repairs, wins lp85. On the other 23
  games it adds nothing.

Limits: only the 25 public games were played ("held out" is our own split); the steps after
September were tested at 5,000 actions, 5% of the earlier budget; GPU runs are not
reproducible run to run, so results are compared across seeds. The full list, the evidence
table and the costs are in [docs/reports/report-notes.md](docs/reports/report-notes.md).

## Repository layout

| Folder | What is in it |
|---|---|
| [`custom_agents/`](custom_agents/README.md) | the agents: Goose and its upgrades, Glassbox (`gb/`), the planner bridge |
| [`experiments/`](experiments/README.md) | launchers and settings for each test |
| [`tools/`](tools/README.md) | scoring, verdicts and offline drivers |
| [`docs/`](docs/README.md) | the write-ups in the order things happened, and the report's figures (`docs/reports/`) |
| [`legacy/`](legacy/README.md) | earlier LLM methods that stopped at their tests (frozen) |
| [`future/`](future/README.md) | ideas not built |
| `tests/` | the test suite |

At the top level: `run_local.py` plays one agent on one game, `benchmark.py` defines the
frozen test suites, `compute_metrics.py` and `analyze_curves.py` score runs.

## Quickstart

Needs WSL2 or Linux, an NVIDIA GPU, [`uv`](https://docs.astral.sh/uv/) and `make`.

```bash
git clone --recurse-submodules https://github.com/sauerpatchkid/ARC3-solution.git
cd ARC3-solution
make install
uv pip install arc-agi        # the local game engine
make check                    # dependencies, agents, isolation
make bench-fg SUITE=smoke     # about 30 seconds, end to end
```

Then play the adopted Goose on one game:

```bash
EVAL_SEED=0 EVAL_MAX_ACTIONS=5000 PYTHONHASHSEED=0 \
    uv run python run_local.py --game ft09 --agent mb_gated_att
```

[docs/usage.md](docs/usage.md) covers adding your own agent, the benchmark suites, the
`EVAL_*` switches and scoring. [CONTRIBUTING.md](CONTRIBUTING.md) has the rules for changing
shared code.

## Reproducing the figures

Run output lives under `results/`, which is not in git. One row per run of every registered
test, with the action at which each level was completed, is in
[docs/reports/runs.csv](docs/reports/runs.csv). From a machine that has the runs:

```bash
uv run python docs/reports/make_impact_charts.py    # the four figures in docs/reports/
uv run python docs/reports/make_runs_table.py       # runs.csv
uv run python tools/paired_compare.py --base <manifest>:<arm> --new <manifest>:<arm> --rule confirm
```

## Credits

- **StochasticGoose**, the agent this work builds on, is by Dries Smit (lead developer) at
  Tufa Labs, with Jack Cole as adviser and reviewer:
  [github.com/DriesSmit/ARC3-solution](https://github.com/DriesSmit/ARC3-solution). This
  repository is a fork of it.
- **The harness** in `ARC-AGI-3-Agents/` is ARC Prize's (a git submodule, MIT licence).
- **The Knowledge Planner and its explorer** (`custom_agents/kp_ref/`) are a Team B
  groupmate's code, kept unedited and run through a bridge.

Neither this repository nor the upstream one has a licence file.
