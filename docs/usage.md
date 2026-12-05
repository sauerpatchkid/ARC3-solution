# Using the repo

How to install the project, run an agent, add your own, run the frozen benchmark and score
runs. The results are in the [README](../README.md); the rules for changing shared code are in
[CONTRIBUTING.md](../CONTRIBUTING.md).

## Install

Prereqs: WSL2 + Ubuntu, an NVIDIA GPU with the Windows driver, `uv`, and `make`.

```bash
git clone --recurse-submodules <your-fork-url> ARC3-solution
cd ARC3-solution
git submodule update --init --recursive   # if you forgot --recurse-submodules
make install
uv pip install arc-agi                    # the local engine; not on PyPI mirrors
make check                                # verifies deps, agents, isolation
make bench-fg SUITE=smoke                 # ~30 s end-to-end proof it works
```

Put an ARC API key in `ARC-AGI-3-Agents/.env` (needed for the hosted API and for
the local engine's one-time game download). Copy `.env.example` (dot, not hyphen).
`make help` lists everything.

## Add your own agent

No file outside `custom_agents/` needs to change.

```bash
cp custom_agents/TEMPLATE.py custom_agents/my_agent.py
```

`TEMPLATE.py` is a working random agent with the whole contract wired up; its
docstring documents the surface the runner drives. Add one line to `REGISTRY`
in `custom_agents/__init__.py`:

```python
REGISTRY = {
    "goose":        ("action", "Action"),
    "mb_gated_att": ("presets", "MbGatedAtt"),
    "random":       ("random_agent", "RandomAgent"),
    "mine":         ("my_agent", "MyAgent"),        # <- yours
}
```

and run it:

```bash
make check                                 # confirms it imports and has the surface
uv run python run_local.py --game ft09 --agent mine
make bench SUITE=standard AGENT=mine
```

Seeding, the action cap, the transition corpus, metrics, the benchmark suites
and the comparison table all work for your agent once it is registered, because
they go through `eval_common.py` and the corpus.

**The one hard rule:** log every transition, before any filtering of your own.
All metrics are computed from the corpus. `inspect_corpus.py` is the schema
authority: if it loads your shards, you are in contract.

## The frozen benchmark

`benchmark.py` defines what "the benchmark" means: which games, which seeds, how
many actions. Two people who run the same suite have run the same thing.

```bash
make suites                                # list them
make bench SUITE=standard AGENT=mb_gated_att   # backgrounded; hours
make bench SUITE=standard AGENT=mine
make compare M1=<reference manifest> M2=<your manifest>
```

| Suite | What | Cost |
|---|---|---|
| `smoke` | ft09, 1 seed, 2k actions | ~30 s: does it run at all |
| `quick` | 3 games × 2 seeds × 20k | ~15 min: for iterating, **not for reporting** |
| `standard` | 6 games × 3 seeds × 100k | ~3.8 h: **report this one** |
| `full` | all 25 games × 1 seed × 100k | ~5.3 h: breadth, not statistical power |

The project's own headline numbers use none of these suites: the
100,000-action comparisons ran all 25 games × seeds 0, 1 and 2 (54 → 79 → 101
to 112; G4's 110 vs 101), and the planner's three tests 25 games × 2 seeds ×
5,000 actions. `standard` stays the suite for comparing your agent with a
teammate's.

**Changing a suite invalidates every comparison already made with it.** Add a
new suite instead. `make compare` refuses manifests that did not run the same
games and seeds.

**Reading a comparison.** Never read one exploration metric alone: a high
`meaningful` change rate only means the frame keeps changing. Judge by `levels`
and `uniq/act`, with `redundancy` and `act/s` as the cost side, and report
`k/n seeds reached` next to any level median. **Runs are not reproducible
seed-for-seed on the GPU** (two runs with the same seed first differ anywhere
from the first moves to a few thousand actions: in upgrade screen 3's 25 pairs
the median was action 482, and 7 differed before action 300), so compare
distributions across seeds.

## Run, score, compare

```bash
EVAL_SEED=0 EVAL_MAX_ACTIONS=10000 PYTHONHASHSEED=0 \
    uv run python run_local.py --game ft09 --agent mb_gated_att     # ~120 act/s
uv run python compute_metrics.py results/runs/<ts>/ft09/transitions \
    --game ft09 --agent mb_gated_att --seed 0 --suite results/local_suite.csv
```

- `compute_metrics.py` writes `metrics.json`: levels and level-up times, unique
  canonical states per action, late-run novelty, meaningful change rate,
  redundancy, series. Use `unique_states_per_action` for coverage, never
  `discovery_auc` alone.
- `analyze_curves.py` gives levels against budget, AULC and censoring counts;
  every sweep calls it.
- `tools/paired_compare.py --base <manifest>:<arm> --new <manifest>:<arm> --rule adopt|dev|confirm`
  gives a verdict against a pre-registered rule.
- `tools/levels_by_budget.py --base <manifest>:<arm> --new <manifest>:<arm>`
  compares two arms on *when* levels were completed: levels by action budget,
  AULC, and which arm finished each level in fewer actions. No verdict.
- **Did my change alter the agent?** GPU runs can't answer that. Record 2,000
  moves on the CPU before and after and compare them move for move:
  `tools/cpu_check.py`.
- Ad-hoc sweeps you won't report: `make sweep`, `make long`, `make random`.
  Anything compared against a teammate goes through `make bench`.
- Cross-game curriculum (one brain across a game list):
  `uv run python run_curriculum.py --games ft09,dc22,ls20`.
- Glassbox has its own commands, one per stage: `make gb-help`. The guided
  agent is `mb_gated_att` with `EVAL_GB=1 EVAL_GB_BOOK=$PWD/artifacts/glassbox_book`,
  the rule book G4 ran with (registered in `artifacts/registry.json`).
- The Knowledge Planner: `EVAL_KP=1` on a `--agent goose` run. Its test:
  `uv run python experiments/kp/kp_test.py plan` (also `status`, `verdict`);
  what it does on recordings, on the CPU: `uv run python tools/kp_offline.py takeover`.
  A word in front of `kp_test.py` picks another run set (`LADDER=1`, `E21=1`,
  `E21TEST=1`, `FIX=1`, `FIXTEST=1`: the table in
  [`experiments/README.md`](../experiments/README.md)). Figures and tables of
  several agents at one budget: `experiments/kp/ladder_chart.py` and
  `experiments/kp/sweep_table.py`.
- The four figures of the whole project, each as PNG and PDF:
  `uv run python docs/reports/make_impact_charts.py` (it reads finished runs
  under `results/`).
- One row per run of the 12 registered online tests, the runs the figures
  read and A0 run again: `docs/reports/make_runs_table.py` writes
  `docs/reports/runs.csv`.
- The planned levels on the benchmark's own action-efficiency scale (RHAE,
  against each level's human baseline): `experiments/kp/rhae_table.py`.
- Hosted API path (unchanged, slower): `make action`. It needs
  `git -C ARC-AGI-3-Agents apply ../harness_patches.patch` once. Don't mix API
  and local numbers: the game seed differs.

## The evaluation contract (`eval_common.py`)

| Variable | Meaning | Default |
|---|---|---|
| `EVAL_SEED` | base seed; each game adds a stable offset | time-based |
| `EVAL_MAX_ACTIONS` | per-game action cap (0 = unlimited) | unlimited |
| `EVAL_LOG_METRICS` / `EVAL_LOG_TRANSITIONS` / `EVAL_SAVE_VIS` | TensorBoard / the corpus / PNG heatmaps | on / on / off |
| `EVAL_RESET_ON_LEVEL` | reset model, optimizer and buffer at each level (Goose) | on |
| `EVAL_RESULTS_DIR` | root for all output | `results` |
| `EVAL_LABEL` | Goose's training label: `change` or `novel` | `change` |
| `EVAL_CANON_WARMUP` / `EVAL_CANON_REFRESH` | the online decoration mask: warm-up / recompute cadence | `200` / `250` |
| `EVAL_RETURN_MAP` | the return map | off |
| `EVAL_MAP_STALL` / `EVAL_MAP_CLICK_TRIES` / `EVAL_MAP_MAX_ROUTE` / `EVAL_MAP_RETURN` | map tuning | `200` / `20` / `100` / `1` |
| `EVAL_UPGRADES` | comma list from `bars`, `attempt`, `map_gated`, `deadclick`, `carry_noops`, `carry_hints`, `map_sched` (in `map_gated`'s place), `objclick` | unset |
| `EVAL_TRAIN_EVERY` / `EVAL_TRAIN_RECENT` | train every N actions / this many of the newest stored moves in every batch (`train_more.py`) | `5` / `0` |
| `EVAL_GB` / `EVAL_GB_BOOK` | Glassbox's guide in the agent; the offline run whose book it carries (unset: no LLM rules) | off / unset |
| `EVAL_KP` / `EVAL_KP_PLAN` / `EVAL_KP_CONFIG` | the Knowledge Planner behind Goose (`kp_bridge.py`); `EVAL_KP_PLAN=0` = watch and learn only; its settings file (`experiments/kp/kp_e21.toml`: with the explorer for games with keys; `kp_fix.toml`: and the repairs). Refused together with `EVAL_GB` | off / on / `experiments/kp/kp.toml` |

`--agent mb_gated_att` fixes `EVAL_LABEL=novel EVAL_RETURN_MAP=1
EVAL_UPGRADES=bars,map_gated,attempt`. Always run with `PYTHONHASHSEED=0`.
Removed settings (`EVAL_MASK_TRIED`, upgrades `graded`, `map_objects`,
`map_diverse`) stop the run with a pointer to their git tag.

A run writes `results/runs/<timestamp>/<game>/`: `transitions/` (the `.npz`
corpus), `run_config.json`, `tensorboard/`, and after scoring `metrics.json`.
One row per move; a reset is an action but not a row, so `n_actions` (rows) is a
little smaller than `actions_taken` (what the cap counts). The unified action
index: `0-4` = ACTION1–5, `5 + 64*y + x` = ACTION6 at column x, row y.

## Repository layout

```
ARC3-solution/
├── README.md, CONTRIBUTING.md # the overview; the rules for changing shared code
│
├── custom_agents/             # all live agents (README.md inside)
│   ├── __init__.py            #   the agent registry: add yours here
│   ├── TEMPLATE.py            #   copy this to start a new agent
│   ├── action.py              #   Goose (the CNN agent); features hook in on tagged lines
│   ├── canon.py               #   Goose upgrade: screen fingerprints, the novelty label
│   ├── return_map.py          #   Goose upgrade: the return map
│   ├── upgrades.py            #   Goose upgrades: bars / attempt / map_gated / deadclick / map_sched / objclick
│   ├── carry.py               #   Goose upgrade: colour no-ops and goal hints carried between levels
│   ├── train_more.py          #   Goose upgrade: train more often, on fresher data
│   ├── presets.py             #   --agent mb_gated_att, the adopted Goose
│   ├── kp_bridge.py, kp_fixes.py, kp_ref/   # the Knowledge Planner: bridge, repairs, a groupmate's files (unedited)
│   ├── gridtools.py, random_agent.py, view_utils.py   # shared helpers, the random floor
│   └── gb/                    #   Glassbox: one file per stage (README.md inside)
├── legacy/                    # earlier methods, frozen (README.md inside)
├── future/                    # ideas not built yet (README.md inside)
├── docs/                      # every write-up: README.md (the map), usage.md, 1-goose-upgrades/,
│                              #   2-llm-history/, 3-glassbox/, 4-knowledge-planner/,
│                              #   reports/ (the figures of the whole project, report-notes.md: the
│                              #   report's notes, runs.csv: one row per run, the advisor's documents)
│
├── run_local.py               # run one agent on one game (the local engine)
├── run_curriculum.py          # several games in a row, one persistent brain
├── sweep.sh                   # benchmark and ad-hoc sweep runner
├── benchmark.py               # the frozen test set
├── eval_common.py             # the evaluation contract (seeds, caps, the corpus)
├── utils.py                   # run folders and the git stamp
│
├── compute_metrics.py         # score one run's corpus
├── metrics_common.py          # the shared decoration-cell detector
├── analyze_curves.py          # levels against budget, AULC (its "RHAE" is not the benchmark's score)
├── summarize_overnight.py     # one report per sweep
├── compare.py                 # side-by-side table from bench manifests
├── inspect_corpus.py          # corpus schema check
├── manifest.py                # the one reader for sweep manifests
│
├── check_repo.py              # make check: isolation, registry, deps, suites
├── tiers.py, registry.py      # game tiers (dev / seen / held-out); the frozen-artifact registry
├── artifacts/                 # registry.json and the frozen artifacts it names
├── tools/                     # checks, verdicts and offline drivers (README.md inside): cpu_check.py
│                              #   (did it change?), paired_compare.py (verdicts), levels_by_budget.py
│                              #   (when levels came), gb_*.py (Glassbox), kp_offline.py (Knowledge Planner)
├── experiments/               # launchers and settings, one folder per part (README.md inside)
│   ├── goose/                 #   carry_test.sh (the carry test), screen3.py (upgrade screen 3)
│   ├── glassbox/              #   glassbox.toml (every setting) and gb.mk (make gb-help)
│   ├── kp/                    #   the Knowledge Planner: its settings (kp*.toml), kp_test.py (every run
│   │                          #   set), the tests' rules, ladder_chart.py, sweep_table.py and rhae_table.py
│   │                          #   (figures, tables)
│   └── llm/                   #   the local LLM server and its environment
├── tests/                     # pytest, one file per module
│
├── custom_agent.py, harness_patches.patch   # the hosted-API path only (make action)
├── ARC-AGI-3-Agents/          # git submodule (arcprize harness) - do not edit
└── results/                   # all run output (not in git)
```

## Why `legacy/` cannot affect your runs

`legacy/` holds the previously tried methods (index: `legacy/README.md`). You
can ignore it. It is isolated by three mechanisms, all enforced by
`make check`:

1. **No live file imports it.** The arrow points one way: archived code may
   read the baseline, nothing live reads archived code. Glassbox *copied* what
   it reuses from Rulebook v2 into `custom_agents/gb/core/`.
2. **No baseline tooling runs it.** The root Makefile and `sweep.sh` never call
   into `legacy/` or the LLM's environment.
3. **Separate virtualenv.** The LLM server runs in `.venv-llm` (vLLM and its
   own torch), built by `experiments/llm/make_env.sh`, so it never touches the
   baseline's pinned torch.

## Comparing agents

The random agent samples uniformly over the *same* masked 5 + 64×64 action
space Goose samples from, so it is a matched floor for a click-heavy agent.
Its uplift ratios make change rate, redundancy and coverage comparable across
games. **Every agent's corpus must be scored by this `compute_metrics.py`**, not
by its own tooling, or the canonicalizer differs and the comparison means
nothing.

## Measurement caveats

- **GPU runs are not reproducible.** Two runs with the same seed first differ anywhere from
  the first moves to a few thousand actions (upgrade screen 3's 25 same-seed pairs: median
  action 482). Compare distributions across seeds, never two runs move for move. CPU runs
  do repeat exactly, which is what `tools/cpu_check.py` relies on.
- **The rotating-ticker detector misses most tickers.** The scorer sees a rotating ticker
  only when it ticks alone, so ft09, ls20, ar25, lp85, dc22 and g50t are scored with an empty
  decoration mask. That inflates `unique_states_per_action` (about 1.4x on ft09) but not
  levels, which come from the engine's own count. It is left unfixed because fixing it
  would move every published number.
- **Recordings changed on 6 Oct 2026.** Since then the move that ends an attempt is recorded,
  so per-action rates are not strictly comparable across that date.
- **September's won runs are one level short.** Runs before 3 Oct have no `run_end.json`
  (the engine's level count), so a level finished on a run's final move is missing. Eleven
  September runs won lp85 and count 7 of its 8 levels, one each in the 54, 79 and 112
  totals. No verdict changes.
- **The ARC-AGI-3 action-efficiency score (RHAE)** is not what `analyze_curves.py
  --human-baselines` prints (that divides by actions since the run's start).
  `experiments/kp/rhae_table.py` uses the official scorer.
