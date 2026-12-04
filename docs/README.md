# Project map: from Goose to Glassbox

The docs folders are numbered in the order things happened:

1. **[Goose upgrades](1-goose-upgrades/)**: improvements to the exploring agent itself. No LLM.
2. **[LLM history](2-llm-history/)**: the previously tried methods, and why each one stopped. Their code is frozen in `legacy/`.
3. **[Glassbox](3-glassbox/)**: Goose plus checked LLM rules, built on what parts 1 and 2 taught.
4. **[Knowledge Planner](4-knowledge-planner/)**: a groupmate's planner, run unedited behind Goose, for the levels after the first. No LLM.

What may come next is not here: it is in [`future/`](../future/README.md) until it
is built and tested, and its write-up then joins folder 1 or 3. The root
[README](../README.md) has the short version of all four parts.

```mermaid
flowchart LR
    subgraph P1["1 · Goose upgrades (no LLM)"]
        A["Goose, semester 1<br/>54 levels"] --> B["+ novelty label<br/>79 levels"] --> C["+ return map, bars,<br/>map_gated, attempt<br/>= mb_gated_att, 112 levels<br/>(101 when run again)"]
    end
    subgraph P2["2 · LLM history"]
        D["Judge, heuristics<br/>(semester 1)"] --> E["Coach"] --> F["Rulebook v1"] --> G["Rulebook v2"]
    end
    C --> H["3 · Glassbox<br/>Goose + checked LLM rules"]
    G --> H
    C --> K["4 · Knowledge Planner<br/>Goose + a groupmate's planner<br/>for the levels after the first"]
```

Levels are counted on all 25 public games × 3 seeds × 100,000 actions each.

**The whole project in four figures**, drawn from finished runs by
[`reports/make_impact_charts.py`](reports/make_impact_charts.py), each with a
PDF beside it:
[the levels at each step](reports/impact_levels.png),
[the 10 dev and seen games against the 15 held-out games](reports/impact_tiers.png),
[how soon the levels come](reports/impact_efficiency.png) and
[where they are, game by game](reports/impact_by_game.png). The numbers behind
them: [`impact_seed_totals.csv`](reports/impact_seed_totals.csv) and
[`impact_by_game.csv`](reports/impact_by_game.csv). The report's outline,
evidence table, cost table and limits:
[`reports/report-notes.md`](reports/report-notes.md).

## 1. Goose upgrades: the agent, step by step

Goose is a small CNN that learns online which actions change the screen and
samples its moves from that prediction. Each upgrade below is a separate file
and switch, off by default. The adopted bundle is `--agent mb_gated_att`.

| Step | What changed, in plain words | Code (switch) | Result | Write-up |
|---|---|---|---|---|
| Baseline | Goose as inherited: learns "did this move change the screen?" | `custom_agents/action.py` (`--agent goose`) | 54 levels, 11 games | — |
| Plan B | **Novelty label:** learn "did this move reach a screen not seen before on this level?", with blinking cells and progress bars masked out | `canon.py` (`EVAL_LABEL=novel`) | **adopted:** 79 levels, 18 games | [plan](1-goose-upgrades/plan-B-goose-novelty.md), [dev](1-goose-upgrades/plan-B-dev-sweep-results.md), [confirm](1-goose-upgrades/plan-B-confirm-sweep-results.md) |
| Option 1 | **Return map:** remember which move leads from which screen to which, and walk back to untried places when stuck | `return_map.py` (`EVAL_RETURN_MAP=1`) | dev pass (45 vs 32); not adopted alone (hurt ar25, tr87) | [plan](1-goose-upgrades/option-1-return-map.md), [dev](1-goose-upgrades/option-1-dev-results.md), [confirm](1-goose-upgrades/option-1-confirm-results.md) |
| Upgrade screen | Nine small candidate upgrades screened in two rounds | `upgrades.py` (`EVAL_UPGRADES=...`) | winner: map + bars + map_gated + attempt | [round 1](1-goose-upgrades/upgrade-screen.md) ([results](1-goose-upgrades/upgrade-screen-results.md)), [round 2](1-goose-upgrades/upgrade-screen2.md) ([results](1-goose-upgrades/upgrade-screen2-results.md)) |
| Upgrade confirm | The winner as one agent | `presets.py` (`--agent mb_gated_att`) | **adopted:** 112 levels, 22 games; 31 better / 36 same / 8 worse; run again on 7-8 Nov: 101 ([g4-confirm.md](3-glassbox/g4-confirm.md)) | [plan](1-goose-upgrades/upgrade-confirm.md), [results](1-goose-upgrades/upgrade-confirm-results.md) |

After the adoption, on 10 Nov 2026: [three probes before building](1-goose-upgrades/input-probes.md)
(no agent changed, no GPU). A reset watchdog has nothing to act on (179 of 7.39
million moves in G4's 75 unguided runs); ACTION7 is an undo on three of its six
games and does nothing on two; the engine's in-between frames hide something on
ft09 (every dead click flashes), sc25 and cd82 only.

On 12 Nov 2026: [carry inside Goose](1-goose-upgrades/carry-inside-goose.md).
The part of Glassbox's guide that needs no LLM (colour no-ops and goal hints
carried between levels) became a Goose upgrade, `custom_agents/carry.py`, two
switches, off by default. It makes the same moves as Glassbox's LLM-free arm
(checked move for move on the CPU: 2,934 of 2,934 on ft09). Its test was
registered on 12 Nov: 56 runs, level races on levels 2 and up as the primary
measure.

On 13 Nov 2026: [the carry test's results](1-goose-upgrades/carry-results.md).
**FAIL, not adopted.** On the six click games the carry arm finished 23 later
levels in fewer actions and the plain Goose 22 (interval [-15, +18]). No levels
were lost (87 against 81 on seven games, inside the noise). Level 1, where the
two arms are the same agent, split 13 against 7: that is the size of the noise.
The lead seen on 10 Nov did not repeat.

On 16-17 Nov 2026: [upgrade screen 3](1-goose-upgrades/upgrade-screen3.md).
Three new upgrades, each off by default: `map_sched` (a bandit over five map
schedules), `objclick` (clicks chosen by shape) and more training on fresher
data (`EVAL_TRAIN_EVERY`, `EVAL_TRAIN_RECENT`). A 9-arm screen, alone and
combined, on all 25 games x 1 seed x 5,000 actions. Exploratory; nothing is
adopted from it.

On 17 Nov 2026: [upgrade screen 3's results](1-goose-upgrades/upgrade-screen3-results.md).
All 225 runs finished. Levels by 5,000 actions: the adopted Goose 15, and 15
when run again; all three upgrades together 22 (+7, 95% interval [+1, +13]),
ranked first, and it clears the noise by the rule written before the runs.
`map_sched` with more training (21) and `objclick` alone (19) clear it too.
No single upgrade's effect is settled, and more training costs about 3 times
the time per action. One seed: a candidate for a registered confirm. One row
per run: [`upgrade-screen3-runs.csv`](1-goose-upgrades/upgrade-screen3-runs.csv).

`mb_gated_att` is **A0**, the reference every Glassbox result is compared
against. Its 75 confirm runs (`results/confirm_upgrade/20260927_221915/`) were
that reference until 19 Oct, and their recordings are what Glassbox's offline
stages read. From then on the adopted Goose was run again: after G2
([A0 run again](3-glassbox/a0-fresh.md), 19 Oct), and beside
[dev sweep 2](3-glassbox/dev-sweep-2.md) (4-5 Nov), G4 (7-8 Nov: 101 levels,
where the 27 Sep runs made 112) and the carry test (its `A5` arm, 12-13 Nov).

## 2. LLM history: what was tried, and why it stopped

| Attempt | The idea | Test | Result | What it taught | Write-up |
|---|---|---|---|---|---|
| Semester 1 | An LLM judges which screen is more promising; an LLM writes scoring heuristics | Probes A and C | NO-GO (chance; never beat a one-line rule) | Per-move LLM judgement doesn't help | `legacy/llm_track/README.md` |
| Coach (Plan A) | When Goose stalls, the LLM reads a text summary of the screen and suggests what to try | offline probe, 100 points | NO-GO: 21 hits vs 21.2 expected by chance | Advice from a description isn't enough; the LLM needs to be checked against evidence | [plan A](2-llm-history/plan-A-llm-advisor.md), [Coach](2-llm-history/llm-coach.md), [results](2-llm-history/coach-probe-results.md) |
| Rulebook v1 | The LLM writes the game's mechanics as Python rules; every rule is replayed against Goose's recorded moves | Stage A; Tier 0a on 8 dev games | FAIL: 1 of 3, then 2 of 8. Rules did not carry to the next level (ft09 wrong on 58.8%) | Checking works; rules must carry between levels | [plan](2-llm-history/llm-rulebook.md), [Stage A](2-llm-history/rulebook-stageA.md), [Tier 0a](2-llm-history/rulebook-tier0a.md) |
| Rulebook v2 | Rules take their level facts as parameters and are re-fitted to each new level by search, with no LLM | CP0, CP1 (pre-registered) | CP1 FAIL: 2 of 8 games. Safety met: 0.0% wrong after re-fitting, on all 8 | **Transfer is fixed; the model now writes too few exact rules** (none on tu93, tr87, m0r0) | [plan](2-llm-history/rulebook-v2.md), [pre-registration](2-llm-history/rulebook-v2-prereg.md), [CP0](2-llm-history/rulebook-v2-cp0-results.md), [CP1](2-llm-history/rulebook-v2-cp1-results.md) |

The code for each attempt is frozen in `legacy/` (see `legacy/README.md`).

## 3. Glassbox: Goose with checked LLM rules

Glassbox keeps what worked (replay checking, re-fitting rules to each new
level, pre-registered gates) and attacks v2's bottleneck, too few exact rules.
It is split into stages that each fix one problem and can be tested alone:

| Stage | The problem it fixes |
|---|---|
| S1 SEE | The LLM must work out from pictures what moved and what blocked it, and we can't tell "couldn't see it" from "couldn't write it" |
| H1 VOCAB | Rules are long raw numpy with boundary bugs; 44% of answers ran out of room |
| S2 WRITE | One rule tried to explain several mechanisms at once |
| S3 CHECK | Near-miss rules only became exact by covering less |
| S4 CARRY | A new level needs its rules re-fitted, and at first has little evidence |
| S5 ACT | Rules have never been used online to steer Goose |
| H2 SCHEDULER | LLM calls are slow and must come at useful moments, within a budget |
| H3 TEMPLATES | Every new game starts from zero rules |
| S6 SHOW | Results are spread over many files, with no way to see a prediction next to what happened |

- [The plan](3-glassbox/glassbox-plan.md): what each stage does, why, and how it's tested.
- [The pre-registration](3-glassbox/glassbox-prereg.md): the gates, fixed before each run.
- [G0, guard rescue](3-glassbox/g0-guard-rescue.md) (16 Oct): no rescue; m0r0's near-misses come from a gap in the decoration mask (the end of its move-budget bar), not missing conditions.
- [G0b, the bar mask](3-glassbox/g0b-bar-mask.md) (16 Oct): masking the whole bar makes all 11 of m0r0's near-misses trusted; its book goes from 0% to 53.5% of changed cells; T1 51.7% (memory 53.9%), wrong 4.3%.
- [G1, the offline rule test](3-glassbox/g1-offline-rules.md) (17 Oct): FAIL, 3 of 8 above G0b (5 needed), safety met. tu93 (0% → 59.0%) and tr87 (0% → 35.5%) get their first trusted rules; ft09, g50t, vc33, cd82 lose ground; the new books carry worse.
- [A pooled book, G0b + G1](3-glassbox/pool-g0b-g1.md) (18 Oct, exploratory): both runs' rules in one book, no LLM; never below the better source, above both on dc22, g50t, cd82; T1 the better source's on every game. Also S4's role tie-break: m0r0's G1 rules 6.8% → 26.5% at T1.
- [The offline counterfactual](3-glassbox/cf-counterfactual.md) (18 Oct, prereg 5a): on A0's recordings S5's carried no-ops would have covered 60.1% of vc33's and 22.9% of ft09's moves in each new level's first 2,000 actions, all of them moves that did nothing; masking ≤ 0.05%; m0r0 5.4% (expectation missed: only 9.7% of its moves are clicks). GB-free covers nearly the same.
- [G2, the online dev gate](3-glassbox/g2-online.md) (19 Oct, prereg 5b): **FAIL**, Goose with S5 34 levels vs A0's 37 on the 16 dev runs (1 better, 12 same, 3 worse), no game worse on both seeds; the LLM-free arm 35. Differences are within seed noise; the LLM's no-op rules add nothing measurable.
- [A0 run again](3-glassbox/a0-fresh.md) (run 19 Oct, exploratory): the adopted Goose, unchanged, completed 33 levels on G2's 16 runs where its 27 Sep runs completed 37 (1 / 12 / 3). G2's arms (34, 35) are above it: G2's gap is A0's own noise, about ±2.6 levels per 16 runs.
- [dc22's no-op rules over whole levels](3-glassbox/dc22-noop-check.md) (2 Nov, exploratory): on 9 recordings they covered 4,160 moves and none changed anything; dc22's level-2 stall happens with no guide too. Also: online, colours are carried later than the counterfactual assumed (vc33, dc22, m0r0, cd82).
- [The book on every later level](3-glassbox/carry-later-levels.md) (2 Nov, exploratory): what IMAGINE would have to work with where Goose stops.
- [G3, templates on held-out games](3-glassbox/g3-templates.md) (3 Nov, prereg 6): **FAIL**, as expected: no template was adopted on any of the 8 held-out games (0 of 792 tries; none got a changed cell right), so GB+T equals GB. GB's first held-out numbers: mean cell coverage 13.8% (32.0% on the dev games), 16 trusted rules; s5i5's book beats both baselines at T1.
- [S5 v2, colour no-ops judged at the level's end](3-glassbox/s5-v2.md) (3 Nov, exploratory, tuned on dev games): a replay that rebuilds the agent's own mask reproduces what G2's online runs carried; with v2 it carries what the counterfactual carries on all 10 recordings (m0r0 7 and 3 colours instead of 1 and 0) and gives prereg 5a's numbers exactly. Dev sweep 2's candidate.
- [Dev sweep 2: GB against the same-day A0](3-glassbox/dev-sweep-2.md) (5 Nov, prereg 7a): **PASS**, GB (S5 v2) 72 levels vs A0-fresh 67 on 8 dev games x 4 seeds (6 / 24 / 2), no game worse on all seeds; small against the noise (~1.6 standard deviations), all on vc33, dc22 and cd82. Online, S5 v2 carried exactly the colours its replay says (87 of 87). So G4 runs, against a same-day A0 arm (prereg §7 registered 7 Nov).
- [G4, the confirm on all 25 games](3-glassbox/g4-confirm.md) (8 Nov, prereg §7): **ADOPT**, Goose with S5 v2 110 levels vs 101 for the adopted Goose run beside it on 25 games x 3 seeds (12 better, 57 same, 6 worse), no game worse on every seed; untouched tier 14 vs 13. Weak evidence: +9 is about one standard deviation of chance, the same-day A0 came in 11 below A0's 27 Sep runs, and GB ties those (110 vs 112). Outside the dev tier the guide used no LLM output; its gains there sit where its goal hints changed the most moves. No effect of the guide on levels was shown, with or without the LLM's rules: its LLM-free part, tested alone with a registered rule, did not make later levels come sooner ([the carry test](1-goose-upgrades/carry-results.md), 13 Nov: 23 level races against 22).
- [Time to level: what the guide changes](3-glassbox/time-to-level.md) (10 Nov, exploratory, finished runs re-scored): by action budget nothing shows early (GB against the same-day A0: +1 by 2,000 actions, +2 by 10,000, +6 by 30,000, +9 by 100,000, where two unguided arms differ by 11). Level by level, GB finished levels after the first in fewer actions on 36 against 17 in G4 and 23 against 16 in dev sweep 2; two unguided arms split 24 against 27, and level 1, where nothing is carried, splits evenly. G2's LLM-free arm does as well as the guided one. **This did not repeat** in the registered [carry test](1-goose-upgrades/carry-results.md) of 13 Nov (23 against 22 on new seeds).
- [The funnel](3-glassbox/funnel.md) (12 Nov, the report's table, from finished runs): of a dev game's changing cases S1 describes 83%, an admitted rule gets 57% and the book gets the whole screen on 28% (pooled book, mean over 8 games); 78%, 40% and 5% on the held-out games. Seeing is not the main loss; writing exact, trusted rules is. Online, rule survival is 92% and what steers Goose is almost all the LLM-free colour rule. Also there: G4's replay check (the replay carries the 66 colours the runs carried, 65 at the same level).
- The code: [`custom_agents/gb/`](../custom_agents/gb/README.md).

## 4. Knowledge Planner: a planner for the levels after the first

Goose plays level 1. At each level clear the planner learns what is clickable,
what a click does and which rule is true only on the solved board, and it
plans the next level to that rule. It hands a level back to Goose when it has
no rule, no plan or too many wrong predictions. No LLM.

The planner is a groupmate's agent (their E20), run unedited through a small
bridge (`custom_agents/kp_bridge.py`, `EVAL_KP=1`, off by default). Every run
with the planner is Goose with upgrade screen 3's three upgrades (`SOT`), at
5,000 actions; the four-agent ladder adds the baseline and the adopted Goose.
All of it is from 19 to 21 Nov 2026.

- [The plan](4-knowledge-planner/kp-plan.md): the method, the decisions, the phases and the test's draft.
- [Phase 0, three checks before anything was built](4-knowledge-planner/kp-phase0.md): the planner gives its report's numbers on this machine; 180 recordings replay on the engine move for move; and the go/no-go passed: from Goose's own level 1 the planner won ft09 from 20 of 20 recordings and reached level 4 of lp85 from 15 of 15.
- [The bridge, checked](4-knowledge-planner/kp-bridge-check.md): with `EVAL_KP` unset both standard agents take the same moves as before (1,970 of 1,970 and 1,960 of 1,960 on the CPU). With it on, the bridge makes the planner's own clicks (178 of 178 on ft09, 721 of 721 on lp85). Also the GPU smoke.
- [Where it works and where it does not](4-knowledge-planner/kp-offline-dev.md) (exploratory, the ten games it may be built on): it reaches ft09 and lp85. On cd82, dc22, m0r0 and vc33 it never starts, because pieces move and the screen leaves the level's slots. One setting was tried and none adopted, so the planner is E20 unmodified.
- [The dev sweep](4-knowledge-planner/kp-dev-sweep.md) (exploratory): 36 levels against 20 on seven dev and seen games (lp85 the seen one) x 2 seeds. +13 is the planner, +3 is chance.
- [The test, written before its first run](4-knowledge-planner/kp-test.md): `SOT`, `SOT-KP` and `SOT` again on all 25 games x seeds 11 and 12 x 5,000 actions. The planner clears the noise if it is above both baselines and its lead is above the 97.5th percentile of the chance gap.
- [The test's results](4-knowledge-planner/kp-results.md): **clears the noise**, 62 levels against 44 and 47 (+18 against a bar of 10). ft09 +9 and lp85 +10, the two games the planner was built on; no click on any other game; the 15 held-out games 18 against 17 and 18. A tuned-tier result at 5,000 actions and two seeds. Nothing is adopted.
- [Four agents at the same budget and on the same seeds](4-knowledge-planner/kp-ladder.md) (20 Nov, exploratory): the baseline Goose 8.5 levels a seed, the adopted Goose 16.0, `SOT` 22.0, `SOT` with the planner 31.0, on 25 games x seeds 11 and 12 x 5,000 actions. With a figure and a table of every game.
- [An explorer for keyboard games](4-knowledge-planner/kp-explorer.md) (20 Nov, exploratory): the planner does nothing on games played with keys. The groupmate's explorer E21, after Goose's level 1, got 63 levels against Goose's 52 on 35 recordings (cd82 and tu93), never fewer; their planner E22 and explorer E24 lost levels. E21 runs behind a switch, off by default. GPU sweep on the ten dev and seen games: 48 levels against 46. Not adopted.
- [The explorer's test, written before its first run](4-knowledge-planner/kp-explorer-test.md) (registered 20 Nov): `SOT-KP`, the same with the explorer, and `SOT-KP` again on all 25 games x seeds 16 and 17 x 5,000 actions. Two rules: more levels (the planner's test's rule), and sooner on the levels after the first of the 18 games with keys.
- [The explorer's test's results](4-knowledge-planner/kp-explorer-results.md): **inside the noise on both rules.** 59 levels against 58 and 57 (+1 against a bar of 9); on the levels after the first of the games with keys it was sooner in 4 level races of 5 (+3 against a bar of 4). The explorer cleared 8 levels, all on cd82 and tu93, where it was chosen. On ten other games with keys, five of them held-out, it entered 14 later levels and cleared none, and Goose cleared none there either. Nothing is adopted.
- [Nine repairs to the planner and the explorer](4-knowledge-planner/kp-fixes.md) (20-21 Nov, exploratory): where the two tests' recordings show the planner and the explorer stop, and one small repair for each defect, made from outside the groupmate's files (`custom_agents/kp_fixes.py`). On recordings lp85 goes from 4 levels (3 of them planned) to a win from 19 of 19, with ft09 unchanged; the explorer's two repairs add one level in 35 recordings. GPU sweep on the ten dev and seen games: 51 levels against 48, lp85 won in every run.
- [The repairs' test, written before its first run](4-knowledge-planner/kp-fixes-test.md) (registered 21 Nov): `SOT-KP21`, the same with the repairs, and `SOT-KP21` again on all 25 games x seeds 18 and 19 x 5,000 actions. One rule: more levels.
- [The repairs' test's results](4-knowledge-planner/kp-fixes-results.md): **the repairs clear the noise.** 67 levels against 59 and 60 (+8 against a bar of 6). Six of the eight are lp85's, which the repaired planner wins at both seeds (8 levels where both controls had 5); the other two are Goose's level 1 on games with keys. The planner made no click outside ft09 and lp85, the explorer's two repairs added no level and cost one (sp80, one seed), and the held-out tiers show nothing (17 against 16 and 16). A narrow pass on one tuned-tier game. Nothing adopted.
- The code: `custom_agents/kp_bridge.py`, `custom_agents/kp_fixes.py`, `custom_agents/kp_ref/` (the groupmate's files, never edited), `experiments/kp/`, `tools/kp_offline.py`.

## 5. What may come next

[`future/README.md`](../future/README.md): the items of the week to 17 Nov, the nine
ideas from the review of 10 Nov 2026
([`future/improvement-lists-2026-11-10.md`](../future/improvement-lists-2026-11-10.md))
with their cost, and how an idea moves from there into the live code.

## Notes

- `reports/` holds the four figures of the whole project (`impact_*.png`, a
  PDF beside each, with the tables behind them), the report's notes
  (`report-notes.md`), one row per run of the 12 registered online tests, the
  runs the figures read and A0 run again (`runs.csv`), the
  progress documents written for the advisor in September, and the scripts
  that made each of them.
- `2-llm-history/plan update.docx` is the outside review of 14 Oct 2026 that
  `rulebook-v2.md` answers in its section 10.5. It keeps the name it was given.
- **Paths inside the history documents are as they were when written.** Until
  16 Oct 2026 every plan lived in `docs/plans/`; it is now in one of the three
  numbered folders under the same file name. Code paths moved too:
  `custom_agents/wm/` → `legacy/rulebook/wm/` (copied to `custom_agents/gb/core/`),
  `experiments/upgrade_*` → `legacy/goose_experiments/`,
  `experiments/rulebook/` → `legacy/rulebook/experiments/`.
