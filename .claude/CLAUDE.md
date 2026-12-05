# Working notes: StochasticGoose (Team B, ARC-AGI-3)

What is true now and what must not be broken. History lives in `docs/` (map:
`docs/README.md`); finished code lives in `legacy/` (index: `legacy/README.md`).
Every other folder has its index too: `custom_agents/README.md`,
`experiments/README.md` (launchers and settings), `tools/README.md`,
`future/README.md`, `docs/reports/README.md`. Since 4 Dec the root `README.md` is a
short front page; how to run things is in `docs/usage.md` and the rules for
shared code, for people, are in `CONTRIBUTING.md`. This file moved from the root
to `.claude/CLAUDE.md` on 4 Dec (Matt); older pages cite it as `CLAUDE.md`.

## The project in four parts

The docs and the folders follow these four, so keep new work in them:

1. **Goose upgrades (no LLM)**: the exploring agent, Goose (a CNN that learns
   online which actions change the screen), and the semester-2 improvements to
   it. 54 → 79 → 101 to 112 levels on 25 games × 3 seeds × 100k (112 on
   27 Sep; the same code made 101 when run again beside G4 on 7-8 Nov).
   Code: `custom_agents/action.py`, `canon.py`, `return_map.py`, `upgrades.py`,
   `carry.py`, `train_more.py`, `presets.py` (index: `custom_agents/README.md`). Docs:
   `docs/1-goose-upgrades/`.
   Launchers: `legacy/goose_experiments/`.
2. **Glassbox**: Goose plus a local LLM that writes small rules,
   each replay-checked, in separate stages that each fix one problem.
   Code: `custom_agents/gb/` (one file per stage; `gb/README.md` has the
   problem each fixes). Docs: `docs/3-glassbox/`.
3. **Previously tried methods**: the judge, the Coach, Rulebook v1 and v2. All
   stopped at their gates. Docs: `docs/2-llm-history/`. Code: frozen in `legacy/`.
4. **Future methods**: ideas that are not built. `future/README.md` has one
   table of the open ideas (from the 10 Nov review,
   `future/improvement-lists-2026-11-10.md`, and from the planner's tests).
   An idea is built in its real home (`custom_agents/` or `custom_agents/gb/`),
   off by default behind its own flag; its write-up goes to `docs/` once it has
   a result.

The `docs/` folders are numbered in the order things happened (1 Goose
upgrades, 2 LLM history, 3 Glassbox, 4 Knowledge Planner), which is why
Glassbox's folder is `3-`.

**Since 19 Nov there is also the Knowledge Planner (KP):** a groupmate's
planner (their E20), run unedited behind Goose, for the levels after the
first. With it came their explorer for games with keys (E21, behind a switch)
and nine repairs to both, made from outside their files. No LLM. Of its three
registered tests at 5,000 actions, the planner's and the repairs' cleared the
noise (62 levels against 44 and 47; 67 against 59 and 60), with all of the
planner's gain on ft09 and lp85 and six of the repairs' eight levels on lp85
(the other two are Goose's level 1, chance), and the explorer's stayed
inside it. Nothing is
adopted. Code: `custom_agents/kp_bridge.py`, `custom_agents/kp_fixes.py`,
`custom_agents/kp_ref/` (never edited), `experiments/kp/`,
`tools/kp_offline.py`. Docs: `docs/4-knowledge-planner/`. Whether it becomes a
fifth part, and how it is named and credited, is Matt's decision
(`kp-plan.md`, 2.3), so the four parts above stand as written. The steps and
their results: "Now".

**Simplicity and readability come first** (Matt, 16 Oct). A reader should be
able to see what each step changed and why: one problem per stage, one stage
per file, one write-up per result, numbers next to every claim.

## It is a shared repo

Teammates clone it and add their own agents, so these are load-bearing and must
not be casually changed (`CONTRIBUTING.md` is the short version for people):

- `custom_agents/__init__.py`: the agent REGISTRY (one line per agent;
  `TEMPLATE.py` is the starting point).
- `benchmark.py`: the FROZEN test set (`smoke`/`quick`/`standard`/`full`).
  Changing a suite invalidates every comparison made with it; add a new suite.
  `make bench SUITE=x AGENT=y`, `make compare M1= M2=`.
- `check_repo.py` (`make check`): no live file imports `legacy/` (or `wm`); the
  baseline imports `gb` only on lines tagged `# [gb]`; the root Makefile,
  `sweep.sh` and `gb.mk` never run legacy code or `.venv-llm`; every registered
  agent imports; every third-party import is declared. Run it before pushing.
- Also kept for teammates: `run_curriculum.py`, `compare.py`, `sweep.sh`.

Branch: `glassbox` (cut from `refactor/shared-baselines` on 16 Oct). Since 3
Dec it also holds upgrade screen 3, the Knowledge Planner and the repairs,
all behind switches that are off by default (see "Now"). `main` is
deliberately far behind; do not merge or open a PR into it unless asked.

## The agents

| `--agent` | What it is |
|---|---|
| `goose` | Semester-1 baseline. Defaults unchanged, so teammates' comparisons hold |
| `mb_gated_att` | **The adopted Goose, A0** (28 Sep): `EVAL_LABEL=novel EVAL_RETURN_MAP=1 EVAL_UPGRADES=bars,map_gated,attempt`, fixed in `presets.py`. 112 vs 79 levels (101 when run again, 7-8 Nov) |
| `random` | Matched uniform-random floor, for uplift ratios |

A preset name means the same thing forever: a new adopted configuration gets a
new preset (Glassbox's will be `glassbox`), never an edit to an old one.

## Running

```bash
make help                                     # everything; make gb-help for Glassbox
make bench SUITE=standard AGENT=mb_gated_att  # backgrounded, ~3.8 h
EVAL_SEED=0 EVAL_MAX_ACTIONS=2000 PYTHONHASHSEED=0 \
    uv run python run_local.py --game ls20 --agent mb_gated_att   # ~120 act/s
uv run python compute_metrics.py results/runs/<ts>/ls20/transitions \
    --game ls20 --agent mb_gated_att --seed 0 --suite results/local_suite.csv
uv run python tools/paired_compare.py --base <manifest>:<arm> --new <manifest>:<arm> \
    [--rule adopt|dev|confirm] [--expect N]
uv run python tools/levels_by_budget.py --base <manifest>:<arm> --new <manifest>:<arm> \
    [--games a,b] [--by-game]             # WHEN levels came: by budget, AULC, level races; no verdict
bash experiments/goose/carry_test.sh verdict  # the carry test (finished 13 Nov, FAIL): its tables again; also status
uv run python experiments/goose/screen3.py status   # upgrade screen 3 (16-17 Nov): also plan | smoke | start | pause | resume | report
uv run python tools/gb_funnel.py --runs g1,pool_g0b_g1,g3_gb   # what each Glassbox stage did, per game (CPU)
uv run python tools/frozen_moves.py --runs <manifest>:<arm>    # moves on a screen nothing changed (CPU)
uv run python tools/probe_engine.py [--games a,b]              # frames per move, what ACTION7 does (CPU)
uv run python experiments/kp/kp_test.py plan           # the Knowledge Planner's GPU runs: also smoke | start | status | pause | resume | verdict (DEV=1: the dev sweep)
uv run python tools/kp_offline.py takeover             # where the planner works, from recordings (CPU): also induct | funnel
LADDER=1 uv run python experiments/kp/kp_test.py status   # the four-agent comparison's runs (20 Nov); E21=1 = the explorer's dev sweep (they have no verdict)
E21TEST=1 uv run python experiments/kp/kp_test.py verdict # the explorer's registered test (finished 20 Nov, inside the noise on both rules): its tables again; also plan | status
uv run python experiments/kp/explorer_probe.py         # the groupmate's keyboard agents after Goose's level 1, from recordings (CPU)
FIX=1 uv run python experiments/kp/kp_test.py status   # the repairs' dev sweep (20 Nov, the ten dev and seen games); FIXTEST=1 = the repairs' registered test: also plan | start | verdict
uv run python tools/kp_offline.py takeover --stand-in --config experiments/kp/kp_fix.toml --games <a,b> --out <folder>   # the repairs on recordings (CPU); --from-start = the explorer alone
uv run python experiments/kp/ladder_chart.py --series "Name=<manifest>:<arm>" ... --out <path>   # one figure of several agents at 5,000 actions; sweep_table.py = the tables
uv run python docs/reports/make_impact_charts.py       # the four figures of the whole project (docs/reports/impact_*.png, a PDF beside each), from finished runs (CPU)
uv run python docs/reports/make_runs_table.py          # docs/reports/runs.csv: one row per run of the 12 registered online tests, the figures' screen 3 and ladder, and A0 run again, with level-up actions (CPU)
uv run python experiments/kp/rhae_table.py             # the planner's levels on the benchmark's own scale (RHAE, the official scorer), from recordings (CPU)
uv run python -m pytest tests -q              # live tests (~85 s)
uv run python -m pytest legacy/rulebook/tests -q   # frozen Rulebook tests (~40 s)
make gb-config                                # Glassbox's settings and their hashes
```

**Did a change alter the agent?** GPU runs cannot say (see caveats). Record
2,000 moves on the CPU before and after and compare move for move, for both
`goose` and `mb_gated_att` (~20 min each run, so ask Matt first). For an edit
that touches only docstrings and comments, Matt accepted on 3 Dec a proof in
its place, for `action.py`'s sampling docstring: the module's AST with every
docstring removed equals HEAD's (comments are not in the AST). Ask again for
the next one:

```bash
uv run python tools/cpu_check.py run --out /tmp/chk/before --game ft09
uv run python tools/cpu_check.py compare /tmp/chk/before /tmp/chk/after
```

Finished Goose experiments keep their launchers:
`make -f legacy/goose_experiments/experiments.mk <target>` (planb-*, map-*,
upgrade-screen*, upgrade-confirm). `make clean` needs `CONFIRM=yes`.

## eval_common contract (env vars)

| Variable | Default | Notes |
|---|---|---|
| `EVAL_SEED` | time-based | base seed; each game adds `stable_game_offset(game_id)` |
| `EVAL_MAX_ACTIONS` | unlimited | per-game action cap (0 = unlimited) |
| `EVAL_LOG_METRICS` / `EVAL_LOG_TRANSITIONS` / `EVAL_SAVE_VIS` | on / on / off | TensorBoard / `.npz` corpus / PNG heatmaps |
| `EVAL_RESET_ON_LEVEL` | on | reset model/optimizer/buffer at level boundary |
| `EVAL_RESULTS_DIR` | `results` | root for ALL run output |
| `EVAL_LABEL` | `change` | `change` (frame changed) or `novel` (new canonical state this level) |
| `EVAL_CANON_WARMUP` / `EVAL_CANON_REFRESH` | `200` / `250` | the online decoration mask |
| `EVAL_RETURN_MAP` | off | `custom_agents/return_map.py` |
| `EVAL_MAP_STALL` / `EVAL_MAP_CLICK_TRIES` / `EVAL_MAP_MAX_ROUTE` / `EVAL_MAP_RETURN` | `200` / `20` / `100` / `1` | map tuning (`docs/1-goose-upgrades/option-1-return-map.md`) |
| `EVAL_UPGRADES` | unset | comma list from `bars`, `attempt`, `map_gated`, `deadclick`, `carry_noops`, `carry_hints` (the last two: `custom_agents/carry.py`, not adopted), `map_sched` (takes `map_gated`'s place; the two together are refused), `objclick` (both: upgrade screen 3, not adopted) |
| `EVAL_TRAIN_EVERY` / `EVAL_TRAIN_RECENT` | `5` / `0` | train every N actions / this many of the newest stored moves in every batch (`custom_agents/train_more.py`, lines tagged `# [train]`; upgrade screen 3, not adopted) |
| `EVAL_GB` / `EVAL_GB_BOOK` | off / unset | Glassbox's S5 guide in the agent (`gb/s5_act.py`); the book = an offline run under `results/glassbox/`, or `$PWD/artifacts/glassbox_book` (G4's book, in git and registered since 4 Dec); unset: GB-free; hooks tagged `# [gb]` |
| `EVAL_KP` / `EVAL_KP_PLAN` / `EVAL_KP_CONFIG` | off / on / `experiments/kp/kp.toml` | the Knowledge Planner's bridge (`custom_agents/kp_bridge.py`): a groupmate's planner plans the levels after the first; `EVAL_KP_PLAN=0` = watch and learn only; hooks tagged `# [kp]`; refused together with `EVAL_GB`; not adopted: its registered test passed on 19 Nov (`docs/4-knowledge-planner/kp-results.md`), no preset. `EVAL_KP_CONFIG=experiments/kp/kp_e21.toml` = the same with the groupmate's explorer E21 on the levels after the first of games with keys (`[explore] keys = "e21"`; exploratory, 20 Nov, `kp-explorer.md`). `EVAL_KP_CONFIG=experiments/kp/kp_fix.toml` = that with six repairs to the planner and the explorer (`custom_agents/kp_fixes.py`, each its own setting, off by default; `kp-fixes.md`); `kp_fix_l1.toml` = and the explorer on level 1 too |

Always run with `PYTHONHASHSEED=0`. Removed on 2026-10-06, each stops the run
with a pointer to its git tag: `EVAL_MASK_TRIED` and the upgrades `graded`,
`map_objects`, `map_diverse`.

## Where things stand (3 Dec 2026)

- **Goose upgrades: done.** `mb_gated_att` was adopted on 28 Sep (112
  levels; 101 when the same code was run again on 7-8 Nov). The carry upgrade
  failed its test (13 Nov) and upgrade screen 3 (17 Nov) was exploratory:
  neither is adopted.
- **Previously tried methods: closed** (Coach NO-GO; Rulebook v1 FAIL, 2 of 8;
  Rulebook v2 closed after CP1: FAIL 2 of 8, 0.0% wrong at T1).
- **Glassbox: every gate is run.** G4 passed its registered rule inside the
  noise (110 vs 101), and no effect of the guide on levels was shown, with or
  without the LLM's rules (the carry test, 13 Nov).
- **Knowledge Planner (19-21 Nov): three registered tests at 5,000 actions.**
  The planner's cleared the noise (62 levels against 44 and 47), the
  explorer's stayed inside it (59 against 58 and 57), the repairs' cleared it
  (67 against 59 and 60; a narrow pass on one tuned-tier game). Nothing is
  adopted.
- **3 Dec: everything is on `glassbox`.** The three branches of 16-21 Nov
  were merged into it by fast-forward ("Now").
- **3 Dec: a review of 16 proposed report changes** was checked item by item
  and its text and CPU parts were done, committed and pushed (Matt, 3 Dec:
  "accept the AST proof, then commit and push"): the report's notes
  (`docs/reports/report-notes.md`, whose section 1 lists every item and what
  still waits on Matt), a figure split by tier, one row per run in git, the
  planner's levels on the benchmark's own scale, dated lines on the history
  pages, and `action.py`'s sampling docstring ("Now").
- **4 Dec: two registered runs overnight and a tidy-up for GitHub.** The
  final ladder and the SOT confirm (pre-registration entries 14 and 15; "Now").
  While they ran, on branch `polish` (pushed to `glassbox`): a short README,
  `docs/usage.md`, `CONTRIBUTING.md`, a compact `docs/README.md`, the open
  ideas in `future/README.md`, this file moved to `.claude/`, Glassbox's book
  in `artifacts/glassbox_book`, the ARC Prize 2026 results in the report's
  notes, the repo's description and topics on GitHub. New commits carry no
  co-author line (Matt, 4 Dec).
- **Next: the report** (final Mon 7 Dec).

The history is in `docs/`; this section holds only what a new session needs.
The whole project in four figures: `docs/reports/impact_*.png` (a PDF beside
each); the text and tables the report takes: `docs/reports/report-notes.md`.

### Glassbox's results

Each row is written up in `docs/3-glassbox/` under the file named, and the
write-up names its run folder under `results/glassbox/`. Gates are in
`docs/3-glassbox/glassbox-prereg.md` (sections 1 to 9 registered, 10 not used);
the running log is plan §7.4 (`docs/3-glassbox/glassbox-plan.md`).

| Test (prereg section) | Run | Verdict | The numbers | Write-up |
|---|---|---|---|---|
| G0 (3) | 16 Oct | no rescue | the guard fitter rescued nothing; m0r0's near-misses were a mask gap (row 63's bar) | `g0-guard-rescue.md` |
| G0b (3b) | 16 Oct | fixed | with S0 all 11 trusted; m0r0 0% → 53.5% of changed cells; T1 51.7% (memory 53.9%) | `g0b-bar-mask.md` |
| G1 (4) | 17 Oct | **FAIL** | 3 of 8 above G0b, safety met; tu93 0 → 59.0%, tr87 0 → 35.5%, dc22 11.8 → 29.3%; ft09, g50t, vc33, cd82 lost ground | `g1-offline-rules.md` |
| Pooled book `pool_g0b_g1` | 18 Oct | exploratory | never below the better of G0b and G1; above both on dc22 40.4%, g50t 18.1%, cd82 6.6% | `pool-g0b-g1.md` |
| Offline counterfactual (5a) | 18 Oct | as registered | carried no-ops would have covered vc33 60.1% and ft09 22.9% of A0's moves in each new level's first 2,000 actions; masking <= 0.05%; GB-free nearly the same | `cf-counterfactual.md` |
| G2 (5b) | 18-19 Oct | **FAIL** | GB 34 levels vs A0's 37 on the 16 dev runs (1 / 12 / 3); GB-free 35 | `g2-online.md` |
| A0 run again | 19 Oct | exploratory | unchanged `mb_gated_att` 33 vs its own 37 of 27 Sep; noise ~±2.6 levels per 16 runs | `a0-fresh.md` |
| dc22's no-op rules | 2 Nov | exploratory | 4,160 moves covered on 9 recordings, 0 changed anything; the level-2 stall is dc22's | `dc22-noop-check.md` |
| The book on every later level | 2 Nov | exploratory | right wherever it applies only on ft09 L3 and tr87 L2; plan §7.3's IMAGINE precondition is met by no game | `carry-later-levels.md` |
| G3 (6) | 2-3 Nov | **FAIL** | 0 of 792 template tries adopted on the 8 A/B-offline games; GB there: mean cell coverage 13.8% (G1 on dev 32.0%), 46% of answers out of room | `g3-templates.md` |
| S5 v2 check | 3 Nov | exploratory | with the agent's mask, v2 carries the counterfactual's colours on all 10 recordings | `s5-v2.md` |
| Dev sweep 2 (7a) | 4-5 Nov | **PASS** | GB 72 vs a same-day A0's 67 on 8 dev games x seeds 3-6 (6 / 24 / 2); ~1.6 SD | `dev-sweep-2.md` |
| **G4 (7)** | 7-8 Nov | **ADOPT** (its registered rule; inside the noise) | GB 110 vs a same-day A0's 101 on 25 games x seeds 0-2 (12 / 57 / 6), no game worse on all 3 seeds | `g4-confirm.md` |
| Time to level | 10 Nov | exploratory | finished runs re-scored: by budget GB leads the same-day A0 by +1 / +2 / +6 / +9 at 2k / 10k / 30k / 100k (two unguided arms differ by 11 at 100k); level by level, GB finished levels 2 and up in fewer actions on 36 vs 17 in G4 and 23 vs 16 in dev sweep 2 (unguided vs unguided 24 vs 27; level 1 23 vs 28); G2's LLM-free arm 14 vs 7, as the guided one. **Did not repeat** in the registered carry test (13 Nov: 23 vs 22) | `time-to-level.md` |
| The funnel, and G4's replay | 12 Nov | report table | mean over 8 games, share of a level's changing cases: S1 describes 83%, an admitted rule gets 57%, the book gets the whole screen on 28% (pooled book, dev); 78% / 40% / 5% on the held-out games; rule survival online 92%; G4's replay carries the 66 colours the runs carried, 65 at the same level | `funnel.md` |

**How to read G4.** +9 is ~1.1 standard deviations of chance (the rule passes
36% with no effect); the same-day A0 came in 11 below A0's 27 Sep runs (same
code), and GB is level with those (110 vs 112). By tier: dev 54 vs 50 (tuned),
seen 20 vs 19, A/B-offline 22 vs 19, untouched 14 vs 13. The gain sits where
the guide acted: +7 on the 11 games where it changed >= 5% of moves, +1 on the
9 where it changed nothing. Outside the dev tier GB used no LLM output; its
changes there were mostly goal hints (s5i5 +3, r11l +2). G4 had no LLM-free arm.

**The carry test (12-13 Nov): FAIL.** The guide's LLM-free part (colour no-ops,
goal hints), tested alone as a Goose upgrade with a rule registered first:
`A6` (the adopted Goose + `carry_noops,carry_hints`) against `A5` (the adopted
Goose) on vc33, ft09, cd82, dc22, m0r0, lp85 and tu93 (placebo) x seeds 7-10 x
100k = 56 runs. Primary: on levels 2 and up of the six click games A6 finished
23 levels in fewer actions and A5 22 (+1, 95% interval [-15, +18]). Safety met:
87 vs 81 levels (8 / 15 / 5), no game worse on every seed; +3 of the +6 is tu93,
where the carry changed no move. Level 1, where the arms are the same agent,
split 13 vs 7: chance moves these counts more than the carry did. The carry
changed 9.4% of A6's moves. **Nothing adopted, no preset.** So the guide's
effect on levels and on time to level is **not shown**; the 10 Nov lead was
exploratory and did not repeat. Write-up:
`docs/1-goose-upgrades/carry-results.md`; tables `results/sweeps/carry_test_*`.

### What is built

`custom_agents/gb/`, one file per stage. `gb/README.md` has each file's full
status, `make gb-help` each command. 387 live tests (69 of them the Knowledge Planner's).

| Piece | File | State |
|---|---|---|
| S0 MASK | `s0_mask.py` | built; `[mask] complete_bars` off rebuilds CP1's evidence exactly |
| S1 SEE | `s1_see.py` (VERSION 3) | built; "explained" is S1's measure (the plan's "closure" cannot fail) |
| H1 VOCAB | `h1_vocab.py` | built; **registered `glassbox_vocab_v1`, frozen** |
| S2 WRITE v1, S2 POOL | `s2_write.py`, `s2_pool.py` | built |
| S3 CHECK | `s3_check.py`, `s3_guards.py` | grading and the guard fitter built; priorities and trust tiers not built |
| S4 CARRY v1 | `s4_carry.py` | built, with `--later`; `[carry] roles_in_bind` is off by default, so `make gb-g0b-control` still equals CP1; repair calls not built |
| S5 ACT v2 | `s5_act.py` (VERSION 2) | built: prune, goal hints, `GbMap`. **v2 is on in `glassbox.toml`, off in the code's defaults.** Probes not built; IMAGINE and contact goals dropped 2 Nov (plan §7.3) |
| H3 TEMPLATES v1 | `h3_templates.py` | built; the catalog `artifacts/glassbox_templates_v1.jsonl` is **registered `glassbox_templates_v1`, frozen** |
| S6 SHOW v0 | `s6_show.py` | built: `make gb-report RUN=<run>` |
| H2 SCHEDULER | (no file) | not built: no LLM runs online |

- **The agent hook:** `EVAL_GB=1` (+ `EVAL_GB_BOOK=<run>`; unset = GB-free, no
  LLM rules), 16 lines tagged `# [gb]` in `action.py`. With it unset,
  `cpu_check` is identical on every move (goose/ft09 1,970, mb_gated_att/tu93
  1,960; 18 Oct). `s5_act` is imported only under `EVAL_GB=1`, so a change to
  it alone needs no `cpu_check`.
- **Drivers:** `tools/gb_offline.py` (`--stage mask|see|pool|write|check|carry|
  guards|replay|templates|catalog|show`); `tools/gb_sweep.py` (online arms GB,
  GB-free, A0-fresh, 4 at a time; `make gb-status` / `gb-pause` / `gb-stop`,
  `RESUME=1`); verdicts `tools/gb_gate.py` and `tools/paired_compare.py`.
- **What the drivers refuse:** the replay on dev games without `--cf`; S5
  online on dev games without `--g2`, `--dev2` or `--g4`; A/B-offline games
  without `--g3`; untouched games outside G4 (`--g4` runs G4 whole or not at
  all). Each flag belongs to a registered section that has been run. A new run
  on those games needs its own entry in the pre-registration first.
- **Proven equal to CP1:** `make gb-import-cp1` (437 of 437); `make
  gb-g0b-control`.
- **Settings:** `experiments/glassbox/glassbox.toml`, hash `8c8e1cb023c827d2`
  (G4's). 35 of its settings are read by no code and are marked `[unread]`;
  they stay because the hash is registered.

### Dates

Every gate was run by 8 Nov. **Everything in the plans is finished by Tue 17
Nov** (Matt, 3 Nov), then 2-3 weeks of write-up. Course: final report Mon 7 Dec.
Cut: the online ablations (±2.6 levels of noise per 16 runs makes 8-run arms
uninformative) and the frontier showcase (only if the buffer allows).

### Now (3 Dec)

The newest work is the Knowledge Planner line of 19-21 Nov. Every run with the
planner is Goose with upgrade screen 3's three upgrades (`SOT`) at 5,000
actions (the four-agent ladder adds the baseline and the adopted Goose). **None
of it is adopted and there is no preset.** Each page (in
`docs/4-knowledge-planner/` unless a folder is given) has its run folder, its
commit and its settings hash; run folders are under `results/`.

| Step | Date | Result | Page | Runs |
|---|---|---|---|---|
| Upgrade screen 3: `map_sched`, `objclick`, more training, alone and combined | 16-17 Nov | exploratory, 25 games x seed 0: all three together (`SOT`) 22 levels against the adopted Goose's 15 and 15, which clears the noise on one seed; more training costs about 3 times the time per action | `docs/1-goose-upgrades/upgrade-screen3-results.md` | `screen3/20261116_235041/` |
| The planner (the groupmate's E20) behind Goose: the bridge and its checks | 19 Nov | off, `cpu_check` is identical on every move; on, the bridge makes the planner's own clicks (ft09 178 of 178, lp85 721 of 721); offline it reaches ft09 and lp85 only; dev sweep 36 levels against 20 | `kp-phase0.md`, `kp-bridge-check.md`, `kp-offline-dev.md`, `kp-dev-sweep.md` | `kp/dev/20261119_162448/` |
| **The planner's registered test** | 19 Nov | **clears the noise:** `SOT-KP` 62 levels against `SOT` 44 and 47 (+18 against a bar of 10) on 25 games x seeds 11, 12. All of it is ft09 (+9) and lp85 (+10); no click on any other game; the 15 held-out games 18 against 17 and 18 | `kp-test.md`, `kp-results.md` | `kp/test/20261119_181131/` |
| Four agents on the same seeds | 20 Nov | exploratory: the baseline 8.5 levels a seed, the adopted Goose 16.0, `SOT` 22.0, `SOT-KP` 31.0 | `kp-ladder.md` | `kp/ladder/20261120_102540/` |
| The explorer (the groupmate's E21) on the later levels of games with keys | 20 Nov | exploratory: from 35 recordings 63 levels against Goose's 52, never fewer (cd82, tu93); dev sweep 48 against 46 | `kp-explorer.md` | `kp/dev_e21/20261120_112115/` |
| **The explorer's registered test** | 20 Nov | **inside the noise on both rules:** `SOT-KP21` 59 levels against 58 and 57 (+1 against a bar of 9); level races +3 against a bar of 4. Its 8 levels are all cd82's and tu93's | `kp-explorer-test.md`, `kp-explorer-results.md` | `kp/test_e21/20261120_134836/` |
| Nine repairs to the planner and the explorer | 20-21 Nov | exploratory: from recordings lp85 goes from 4 levels (3 of them planned) to a win from 19 of 19, with ft09 the same; the explorer's two repairs add one level in 35 recordings; dev sweep 51 against 48 | `kp-fixes.md` | `kp/fixes/`, `kp/dev_fix/20261120_231444/` |
| **The repairs' registered test** | 21 Nov | **clears the noise:** `SOT-KP21F` 67 levels against 59 and 60 (+8 against a bar of 6) on 25 games x seeds 18, 19. +6 is lp85, won at both seeds; +2 is Goose's level 1, which is chance; the held-out tiers 17 against 16 and 16. A narrow pass on one tuned-tier game | `kp-fixes-test.md`, `kp-fixes-results.md` | `kp/test_fix/20261121_003919/` |
| Three figures of the whole project | 21 Nov | drawn from the finished runs above and the 100,000-action runs: no new run | `docs/reports/` (`make_impact_charts.py`) | |
| A review of 16 proposed report changes | 3 Dec | all 16 worth doing, 9 with changes; done here, committed and pushed on 3 Dec: the report's notes, a fourth figure (the 10 dev and seen games against the 15 held out), one row per run in git, the planner's levels scored by the official RHAE scorer, dated lines on the history pages (September's intervals, `SOT` paired on seeds 11-12: +12 [+3, +22], exploratory), the maps' wording ("101 to 112", G4 inside the noise, credits), `action.py`'s sampling docstring. No new GPU run | `docs/reports/report-notes.md` (section 1: every item and its state) | |
| The final ladder and the SOT confirm (registered: pre-registration entries 14 and 15) | 4-5 Dec | running overnight from 4 Dec: `FINAL=1` (`goose`, `adopted`, `SOT`, `SOT-KP`, `SOT-KP21F` x 25 games x seeds 21, 22: 250 runs, about 6.5 h), then `SOTCONF=1` (`adopted`, `SO`, `SOT` x 25 games x seeds 23-25: 225 runs, about 4.6 h), queued by `results/kp/queue.sh`. One rule each: `SOT` against `adopted`, the confirm rule | `docs/4-knowledge-planner/kp-final-test.md`, `docs/1-goose-upgrades/sot-confirm-test.md` | `kp/final/`, `kp/sot_confirm/` |

**Branches.** `glassbox` holds everything again. On 3 Dec the stack
`goose-screen3`, `kp`, `kp-fixes` (each cut from the tip of the one before)
was merged into it at Matt's word ("merge kp-fixes into glassbox and push"): a
fast-forward of 14 commits, from `dc022d2` to `4c9524f`, with no merge
commit. The three branches were then deleted, here and on origin (Matt, 3
Dec: delete them if they are not necessary any more): every commit of theirs
is in `glassbox`, no code names them and no pull request used them. Work goes
on `glassbox`. `main` stays far behind and there is no PR. Where an older
page names one of the branches, it means these commits:

| Deleted branch | Held | Its commits in `glassbox` |
|---|---|---|
| `goose-screen3` | upgrade screen 3 | `dc022d2..170d117` |
| `kp` | the planner, the explorer and their tests | `170d117..0ab12b2` |
| `kp-fixes` | the repairs and their test, the tidy-up and the figures | `0ab12b2..4c9524f` |

**What the merge changes for a teammate: nothing, until a switch is set.** Of
the 14 commits, two touch a file that a plain `goose` or `mb_gated_att` run
loads: `eefcde8` (16 Nov: `action.py`, `upgrades.py`, `train_more.py`) and
`b34051e` (19 Nov: `action.py`). Each was checked move for move on the CPU
with its switches off (`results/cpu_check/2026-11-16_screen3/`,
`2026-11-19_kp/`: identical on every move). `requirements.txt`, the registry,
`benchmark.py` and `run_local.py` are unchanged. The check was not run again
on 3 Dec.

**The Knowledge Planner's code** (indexes: `custom_agents/README.md`,
`experiments/README.md`, `tools/README.md`):

- **The bridge:** `custom_agents/kp_bridge.py`, `EVAL_KP=1`, 18 lines tagged
  `# [kp]` in `action.py`. With `EVAL_KP` unset, `cpu_check` is identical on
  every move (goose/ft09 1,970; the adopted Goose's flags/tu93 1,960).
- **The groupmate's files:** `custom_agents/kp_ref/`, five files, byte for
  byte (E18, E19, E20, the knowledge bank, E21). **Never edited**; a test
  checks their hashes.
- **The repairs:** `custom_agents/kp_fixes.py`, put in place by the bridge at
  run time, each behind its own setting in `[see]`, `[planner]` or
  `[explore]`, all off by default. The planner's four: an object along a
  whole screen edge is not a piece (B1); a rule refuted once is tried last,
  not never (B3); a mark rule is also tried on one size of mark (B4); a kind
  never clicked is probed (B6). The explorer's two: its clock takes the bars
  Goose has found (A1); a game over at the level's longest life is the
  clock's, not the move's (A2). Built and left off: the explorer on level 1
  with a hand-back to Goose after 1,500 moves (A3, its own arm), A5, B2. Not
  built: A4, A6 (E22), B5 and the two items in Goose itself (Matt, 20 Nov:
  leave them as notes). `kp-fixes.md` and `future/README.md` say why.
- **Settings, one file per arm:** `experiments/kp/kp.toml` (`SOT-KP`, hash
  `d468480ec9387b71`), `kp_e21.toml` (`SOT-KP21`, `991f479318fce2d0`),
  `kp_fix.toml` (`SOT-KP21F`, `929b047c1c8c3253`: the six repairs above),
  `kp_fix_l1.toml` (`SOT-KP21X`, `253d0e2939581555`: A3 too). A file a test
  ran keeps its hash: a new configuration is a new file.
- **Launcher:** `experiments/kp/kp_test.py`; a word in front picks the run set
  (the table is in `experiments/README.md`). It starts only from committed
  code. A finished registered test is not run again.
- **On the CPU, and repeatable exactly:** `tools/kp_offline.py takeover`
  (`--stand-in`, `--from-start`), `experiments/kp/explorer_probe.py`,
  `experiments/kp/run_reference.py`. lp85's level 8 takes 250 to 450 s an
  episode.

**Pacing (Matt, 19 Nov):** keep going on a clean pass; stop before every GPU
run, before any commit or push, and on any miss or surprise.

**Open, Matt's. Nothing below is decided:**

1. Whether the explorer's two repairs stay on in `kp_fix.toml`: they added no
   level and cost one (sp80, one seed), and the planner's four alone were not
   run on the GPU.
2. How the report names the method and the repaired agents and credits the
   groupmate (their files are unedited; on lp85 the behaviour is no longer
   theirs), and whether the four parts become five.
3. What the two passes lead to. No preset exists; one would carry `SOT`'s
   three switches, and `SOT` is not adopted. Its own confirm is proposed in
   the screen 3 results page (`base`, `SO`, `SOT` x seeds 1-3 x 5,000
   actions) and not run.
4. Whether the explorer's switch stays in the code (off by default).
5. The planner's Phase 5 (an LLM proposes goal rules) and Phase 6 (a clean
   port): pages in `future/README.md`, not built.
6. From the 3 Dec review (`docs/reports/report-notes.md`, section 1): ask the
   groupmate whether their five files in `custom_agents/kp_ref/` may stay in
   the public repo (E18-E20 and the knowledge bank since 19 Nov, E21 since
   20 Nov) and how to name them; where the backup of `results/` goes (26 GB;
   this PC has one physical disk, and D: holds the WSL disk image, so it needs
   a USB drive or the cloud; Matt, 4 Dec: not now); the wording of G4 (a draft
   is in the notes' section 3). Done on 4 Dec at his word: the book in git,
   the Kaggle row, `SOT`'s confirm (run overnight), and at the end a tag and
   `glassbox` as GitHub's default branch (`main` itself untouched).

**Older items, still true:** the list of the week to 17 Nov is closed, every
item done or on hold (`future/README.md`); "LLM plays first, Goose takes over"
is on hold (Matt, 12 Nov). The `glassbox` preset is skipped for now (Matt, 8
Nov). No IMAGINE, no contact goals (plan §7.3). The carry switches stay in the
code, off by default (Matt, 13 Nov). Last handoff:
`results/handoff/2026-11-08_g4_done.md`.

The day-by-day log this section held until 21 Nov is in the pages above; the
text itself is in `git show 6812424:CLAUDE.md`.

### Open, known limits

- **Still OPEN, Matt's:** how the report words G4 now that the carry test
  failed (a draft that keeps the registered verdict is in
  `docs/reports/report-notes.md`, section 3); the `glassbox` preset (G4 adopted GB; its book lives under
  `results/`, outside git); the instructor's OK for the "LLM plays first" pilot, and
  which model it uses (on hold); confirm "explained" as the perception number; plan §10
  (a) (advisor and the 30 Oct draft) and (b) (teammates' modules in S5).
- **Known limits:** S1's `sits_on` is read from neighbouring colours (pinned in
  `tests/test_gb_vocab.py`); the binding search's time budget leaves bindings
  untried on tr87 when the machine is busy (run S4 on a quiet machine; H3's
  try too: G3's budget cut 118 of 792 tries short); the
  `ARC-AGI-3-Agents` submodule's local edits make manifests say `+dirty`
  (prereg §11). `--set` overrides are recorded in stage headers, not in the
  run's copied `config.toml`. S5 v1's online colour carry lagged its replay
  (dc22's check; fixed in v2). The agent's own mask (`canon.py`, the bars
  upgrade) still lacks bars' last cells; only S5 completes them. S0's mask misses a bar that changes 3 cells a move (tu93 L4;
  `gridtools.tick_cells` too); a mask kept across levels covers it.
- **Frontier models:** none so far. Every LLM result this semester used the
  local Qwen3.8-27B; semester 1's used smaller local Qwen models. The
  plan's only frontier use, an optional showcase (plan §6.5), was cut (prereg
  §10 is not used). A hosted model for the "LLM plays first" pilot would be new: Matt's
  decision, with the instructor.

## Glassbox rules

- **Stage files are numbered in data order** (`s0_mask.py` … `s6_show.py`,
  helpers `h1_vocab.py` … `h3_templates.py`). Each reads and writes files through
  `gb/artifacts.py`, has its own section in `glassbox.toml`, its own
  `tests/test_gb_<stage>.py`, and one `make gb-<stage>` target added to `gb.mk`
  when it is built. Every module starts with the problem it fixes.
- **`gb/core/` is inherited, not new.** Change it only in ways that leave CP1's
  registered numbers unchanged: run `tests/test_gb_regression.py` (and
  `make gb-import-cp1` for all 8 games) before committing any change to it.
  Anything that should change a result goes in a stage file, behind a knob.
- **`h1_vocab.py` is registered** (`glassbox_vocab_v1`, artifacts/registry.json):
  any edit makes `tools/artifacts.py verify` fail, so a change is version 2
  with its own registration (and it holds S1's relation code too).
- **`legacy/rulebook/` is frozen.** Never edit its prompts (`wm/rules.py`,
  `wm/rules2.py`) or tools: v1's and v2's answer caches are keyed on the
  prompts. Glassbox copies helpers from it; it never imports it.
- **The agent hook** (`EVAL_GB=1`, plan §5.5) goes in `action.py` on lines
  tagged `# [gb]` only, removable with `sed -i '/\[gb\]/d'`, like
  `[return-map]` (25 lines) and `[upgrades]` (26). The map extension subclasses
  `ReturnMap` (`GbMap`, via `upgrades.UpgradedReturnMap`); never edit `return_map.py` or `canon.py` for it.
- **Pre-registration:** nothing in a registered section is edited after its run
  starts (corrections go in section 11). Tiers are in `tiers.py`; the
  untouched tier is only ever run inside the confirm; cross-game artifacts are
  built from dev and seen games only and registered (`tools/artifacts.py`)
  before any held-out use.
- **The LLM server** (`experiments/llm/serve.sh`, Qwen3.8-27B AWQ INT4, port
  8018, alias `rulebook`) takes ~90% of the GPU offline. Ask Matt before any
  GPU run or any run over 30 minutes; the PC must stay on AC power with
  GPU-heavy Windows apps closed.

## Key conventions

- ALL run output goes under `results/` (gitignored, `EVAL_RESULTS_DIR`):
  `results/runs/<ts>/<game>/`, `results/sweeps/`, `results/local_suite.csv`,
  `results/confirm_upgrade/` (A0's 75 runs, also Glassbox's recordings),
  `results/rulebook/` (v1/v2, registered), `results/glassbox/` (new).
  **Nothing in `results/` is backed up by git, and nothing there is moved:**
  manifests and the registry name those exact paths.
  Two deletions were made on 10 Nov 2026 with Matt's OK, listed in
  `results/DELETED_2026-11-10.md`: the `tensorboard/` folder of every run
  (levels and metrics come from the `.npz` recordings) and 73 July run folders
  that no manifest lists. Every manifest row still resolves.
- `future/` holds ideas that are not built, as pages, never as live code. Built
  code goes in its real home behind a flag (see "The project in four parts").
- Manifests (`run_dir<TAB>game<TAB>seed<TAB>arm`) are read through `manifest.py`
  only. Grid helpers come from `custom_agents/gridtools.py` only.
- `legacy/` is a leaf: it may import the baseline; nothing live imports it, and
  baseline tooling never invokes it or `.venv-llm`. `make check` enforces this.
- The `arc-agi` package (provides `arcengine`) is needed for the local engine
  but not declared in `requirements.txt`; install it separately.
- With `EVAL_LABEL` at its default the agent is the old baseline. Every new
  feature gets its own `EVAL_*` flag (default off) and its own line tag.
- Any change that should not alter behaviour is checked with
  `tools/cpu_check.py` before it is committed, for `goose` and `mb_gated_att`.
- Parallel runs share the GPU: 4 at once total ~162 act/s vs 140 for one.
- Do NOT change `EVAL_RESET_ON_LEVEL` semantics or any hyperparameters
  (learning rate, `train_frequency`, batch size, buffer capacity, confidence
  coefficients) without explicit approval; they confound ablations.
- Commit and push only when asked. Commit messages carry no co-author line
  (Matt, 4 Dec).

## Metric definitions

All metrics use the unified indicator-cell canonicalizer (`metrics_common.py`):
fixed tickers (cell changing in >=95% of transitions) plus rotating tickers
(compact cell set covering >=95% of tiny <=2-cell transitions, if those make up
>=30% of the run).

**Never report an exploration metric alone.** A high `meaningful_change_rate`
only means the frame keeps changing. Read change rate, redundancy and coverage
together.

- `n_actions` (RECORDED moves; per-action rates divide by it) vs `actions_taken`
  (the action counter; caps, level-up times, budgets, curves and AULC use it).
- `unique_states_per_action`: the coverage number. `discovery_auc` is
  DEPRECATED for cross-run comparison; never report it without the former.
- `novelty_late_per_1k`: new canonical states per 1k actions over the final
  10%; the stall detector. Baseline medians: tu93 0.0, dc22 2.4, ls20 7.4,
  g50t 9.9, ft09 955.
- Levels vs. budget, AULC: `analyze_curves.py`. Always report AULC next to
  its `T_max`. Its `--human-baselines` RHAE is NOT the benchmark's: it divides
  by the actions since the run's start, not the level's own, with no cap and no
  level weights (found 3 Dec). The benchmark's RHAE (the `arc_agi` package's
  scorer: per level min(115%, (h/a)^2), weighted by level number) is
  `experiments/kp/rhae_table.py`. Levels stay primary: at 100k actions a
  Goose level takes thousands of actions, so RHAE is near 0 for every arm.
- Uplift: game-dependent metrics need the matched random floor (`make random`).
- Verdict rules (`paired_compare.py --rule`): `adopt` (levels >=, wins >
  losses), `dev` (levels >=, wins >= losses), `confirm` (levels strictly more,
  wins > losses). All add "no game worse on every seed".
- Glassbox's per-stage metrics (closure, compile rate, coverage, tiers, T0/T1/T2,
  avoidable waste, masking risk, rule survival): plan §6.1.

Censoring: most runs never reach level k. Always report "k/n seeds reached" next
to any actions-to-level median.

## Known measurement caveats

- **The rotating-ticker detector misses most tickers** (found 2026-09-04, NOT
  fixed in the scorer: changing it moves every published number, an advisor
  decision). ft09, ls20, ar25, lp85, dc22 and g50t are scored with an EMPTY
  decorative mask; on ft09 that inflates `unique_states_per_action` ~1.4x
  (measured on ft09 only; levels are not affected: they come from the engine's
  level counter). The
  agent's `bars` upgrade and the rule evidence mask use the component-level fix
  (`gridtools.tick_cells`); the published scorer does not.
- **Runs are not reproducible** on the GPU: two runs with the same seed
  first differ anywhere from the first moves to a few thousand actions
  (upgrade screen 3's 25 same-seed pairs: median action 482, 7 before action
  300; sb26 at action 2). **Never claim a
  byte-identical comparison between two arms**; compare distributions across
  seeds. CPU runs ARE reproducible (`cpu_check.py`).
- **Recordings changed on 2026-10-06.** Before, the move that ended an attempt
  was not recorded; after, it is (`game_over=1`). The 75 A0 reference runs are
  the old kind (median run recorded 98% of its actions, tu93 88%). Levels are
  unaffected by this change; per-action rates are not strictly comparable
  across it.
- **September's won runs are one level short.** A run's final move is never
  recorded, and runs before 3 Oct have no `run_end.json`, the engine's own
  level count that `compute_metrics.py` adds since then (`b7f40e9`). So a
  level finished on the final move, a won game's last level, is missing from
  them. Eleven September runs won lp85 and count 7 of its 8 levels (their logs
  say WIN): one in each of 54, 79 and 112 (Plan B's A0 seed 0 and A1 seed 2,
  the 27 Sep adopted Goose's seed 1), six in Plan B's dev sweep and two A4 runs
  of the return map's dev test (its 45 is 47). Which runs it hit was found on
  3 Dec (`docs/reports/make_runs_table.py`'s docstring). The published totals
  stay as recorded: no verdict and no better / same / worse count changes,
  but the 27 Sep total's gaps to the 7-8 Nov runs grow by one (113 against
  101 and 110), and 79 → 101 shrinks by one (80 against 101: +21).
- **The adopted agent's walk-back bandit** credits a new level's first attempt
  to whichever arm was active before the level-up (noted in `upgrades.py`). Left
  as confirmed; changing it needs its own test.
- **Dropout stays on while Goose picks actions** (never put in eval mode).
  Inherited from upstream; part of the baseline. Do not "fix" it.
