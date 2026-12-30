# Systematic Trading Research Framework

A step-by-step process for taking a trading idea from a hunch to a tested strategy, and for stopping early when it doesn't work.

**The short version:** find an edge you can explain, test it in its simplest form, and only add complexity that improves results on data it wasn't designed on.

## Contents

1. [Principles](#principles)
2. [The process](#the-process)
3. [Stage-by-stage guide](#stage-by-stage-guide)
4. [How to judge a result](#how-to-judge-a-result)
5. [Pitfall checklist](#pitfall-checklist)
6. [Worked example: crypto momentum](#worked-example-crypto-momentum)
7. [Templates](#templates)
8. [Notebook and repo layout](#notebook-and-repo-layout)
9. [Sources](#sources)

## Principles

1. **Edge before backtest.** Name who is paying you and why they keep doing it. A backtest shows whether rules could have captured an edge. It is a poor tool for discovering one.
2. **A plain-language reason comes first.** If you can't explain why it should work, don't trade it.
3. **Start simple and add one thing at a time.** Each filter, sizing rule or tilt is its own experiment, with a before and after comparison.
4. **Write the rules down before you run them.** Fix the hypothesis, data split and pass rule before you see any result.
5. **Keep seen and unseen data apart.** Design on one part and check on another, such as later years or other assets. A holdout used twice is no longer a clean test.
6. **Judge return against drawdown, after all costs.** Compare with a fair benchmark, such as buy and hold.
7. **A failed test is a result.** Record it and move on. Most ideas should fail early and cheaply.
8. **Prove the code before trusting the number.** Check for look-ahead, missing dead assets and timing errors before celebrating.

## The process

An idea moves through eleven stages. Three of them are gates, where most ideas should stop.

```text
0  Idea
1  Hypothesis
2  Experiment design
3  Data collection
4  Preprocessing
5  Edge study            <- GATE 1: does the effect exist?
6  Simplest strategy     <- GATE 2: does it make money after costs?
7  Add complexity one layer at a time           (repeat for each new rule)
8  Robustness            <- GATE 3: does the result hold up?
9  Paper trade
10 Live and monitor
```

## Stage-by-stage guide

| # | Stage | What you do | Output | Stop or go back if |
|---|---|---|---|---|
| 0 | **Idea** | Pick an effect with outside support, such as published research, market structure or behaviour. Name who is on the other side and why it persists. | One-paragraph edge statement | You can't explain it simply |
| 1 | **Hypothesis** | Turn the idea into a claim you can test. | Hypothesis, and what would disprove it | Nothing could prove it wrong |
| 2 | **Experiment design** | Choose the assets, period, data split, costs, benchmarks and pass rule. | Written plan, fixed before testing | The rules depend on seeing results |
| 3 | **Data collection** | Get prices, volume and any costs such as funding. Include assets that no longer trade. | Raw data and a short data card | The data can't be trusted |
| 4 | **Preprocessing** | Line up dates, remove assets that don't belong, handle gaps, and check against a known answer. | Clean tables that pass the checks | The checks fail |
| 5 | **Edge study (gate 1)** | Measure the raw effect with no costs or position sizes. | Edge table, chart and verdict | The effect is zero, or only in one period |
| 6 | **Simplest strategy (gate 2)** | Trade the raw signal with basic sizing and realistic costs. | Baseline results | It loses money after costs |
| 7 | **Add layers** | Test one new rule at a time, each with its own mini-plan. | Layer log: kept or dropped | The layer doesn't beat the version before it |
| 8 | **Robustness (gate 3)** | Lock the strategy, then try to break it. See the list below. | Robustness verdict | The result depends on one setting, asset or period |
| 9 | **Paper trade** | Run the locked rules daily with no money. | Paper record compared with the backtest | It behaves differently from the backtest |
| 10 | **Live and monitor** | Start small and track the fall from the peak. | Monitoring log and a stopping rule | It falls further than you planned for |

**If a strategy fails gate 2,** record the failure. You can test a specific fix, but treat it as a new experiment with its own pass rule. Don't adjust the old one until it passes.

### Robustness checks

| Check | What it tells you |
|---|---|
| **Other assets** | Does it work on assets you didn't design on? |
| **Dead assets removed** | How much would incomplete data have flattered the result? |
| **All costs, then double costs** | How cheap does trading need to be? |
| **Other settings** | Is your choice typical, or a lucky exception? Don't switch to the best one. |
| **Year by year** | Did one good year do all the work? |
| **Without the 10 best days** | Does it rely on a few lucky days? |
| **One day late** | Is there look-ahead, and can it cope with delays? |
| **Random dates** | Does the timing carry real information? |
| **T-stat and range of outcomes** | Could it be luck, and how bad could it get? |

## How to judge a result

- **CAGR ÷ max drawdown:** yearly growth for each unit of worst fall. This is the main score.
- **T-stat:** how unlikely a result is to be luck. A value of 2 is the usual bar. Use 3 when you test many ideas, because some will pass 2 by chance.
- **Same risk:** scale strategies to move by a similar amount before comparing them, using the design period only. Bigger positions alone can make a strategy look better.
- **Design and holdout side by side:** expect the holdout to be weaker. If the design result is far better, trust the holdout.

**A good result still needs honest wording.** "It made money in this backtest" and "it beats the benchmark" are different claims, and each needs its own evidence.

## Pitfall checklist

Tick these off before trusting any result. Each one came up in our own research.

**Data**

- [ ] **Missing dead assets.** Testing only on assets that still trade makes results look better.
- [ ] **Reused tickers.** An old ticker can return as a different asset. LUNA is one example.
- [ ] **Re-priced assets.** A token swap or split can look like a huge trend.
- [ ] **Assets that don't belong.** Stablecoins and stock tokens can slip into a crypto list.
- [ ] **Calendar gaps.** Missing days drop returns. Check one known year against a public chart.

**Timing**

- [ ] **Look-ahead.** Only use information you had at the time of the trade.
- [ ] **Hindsight in the asset list.** Rebuild the list each day from past data only.
- [ ] **Old results in a notebook.** Editing a cell doesn't update the cells below it. Restart and run everything before trusting the numbers.

**Testing**

- [ ] **Missing costs.** Include fees, slippage, funding and borrowing.
- [ ] **Using the holdout to choose.** Once it has shaped a decision, you need new data for a clean test.
- [ ] **Picking the best setting.** The best of many versions is often just the luckiest.
- [ ] **Changing the pass rule afterwards.** If it missed the bar, it missed the bar.
- [ ] **Unclear labels.** Always write the period and the costs included next to a number.

## Worked example: crypto momentum

**Idea:** coins that have been rising tend to keep rising for a while.

**Data:** daily Binance spot prices for 2017 to 2026, including about 200 coins that stopped trading. The design years are 2019–2022, and the holdout is 2023 onwards.

| Stage | Result | Decision |
|---|---|---|
| **5. Edge study** | Recent risers beat fallers the next day. T-stats were 2.7 to 4.6 in design and 0.7 to 3.0 in the holdout. | Passed |
| **6. Simplest strategy** | Beat BTC in design (0.68 against 0.58), but lost money in the holdout after costs. | **Failed** |
| **7. Five added layers** | The holdout score rose from -0.01 to 0.98 before funding. | Four of the five helped in both periods |
| **8. Robustness** | Still beat BTC after funding, but not if trading costs double or on smaller coins. | Passed, with clear limits |

**Final result, after trading costs and funding**

| | 2020–22 CAGR | Worst fall | CAGR ÷ worst fall | 2023–26 CAGR | Worst fall | CAGR ÷ worst fall |
|---|---|---|---|---|---|---|
| **Strategy** | 96.0% | -41% | **2.32** | 40.9% | -48% | **0.86** |
| BTC hold | 33.5% | -77% | 0.44 | 31.5% | -65% | 0.48 |

**What the framework showed**

- **The simplest version failed.** The effect was real, but trading costs took the profit.
- **Picking the best setting would have hurt.** The best lookback pair in design scored 1.32, then only 0.17 in the holdout.
- **Beating BTC is not proven.** The strategy won in only three of seven years, and the gap to BTC has a t-stat of 0.7.

**Limitation:** the five layers came from earlier research that used many of the same years, so this is not a blind test. Only new data can confirm it.

## Templates

### Plan

Fill this in before you run anything.

```markdown
# PLAN: <name>
Date fixed: YYYY-MM-DD

Edge: who pays, why, and why it persists (2-3 sentences)
Hypothesis: <a claim you can test>
Disproved if: <the result that would prove it wrong>

Data: source, assets, period, known problems
Split: DESIGN = <period or assets>, HOLDOUT = <period or assets>
Rules: exact signal, sizing, trading and cost rules
Versions: <named list, fixed in advance>
Versions already tried: <number>
Benchmarks: <e.g. buy and hold>
Pass rule: <exact condition in design, then in the holdout>

Limitation: <anything you have already seen that could bias this>
```

### Verdict

Add this after every experiment.

```markdown
**Design:** <score against the version before it and the benchmark>
**Holdout:** <score, or "not checked, because it failed in design">
**Verdict: kept / dropped,** because <one reason linked to the pass rule>
**Limitation:** <what this result doesn't show>
```

### Notebook outline

1. Edge statement
2. Data and preprocessing
3. Features, target and list of assets
4. Hypothesis and test plan
5. Edge study and verdict (gate 1)
6. Backtest tools
7. Simplest strategy and verdict (gate 2)
8. Layers, one at a time, each with a verdict
9. Robustness and verdict (gate 3)
10. Conclusion, limitations and next steps

## Notebook and repo layout

Start simple, with one folder per approach:

```text
quant-research/
  README.md                       # one line per notebook: question and verdict
  crypto/
    notebooks/
      time_series_momentum/
        01_daily_tsmom_v2.ipynb
        data/                     # not uploaded to GitHub
```

- **Number notebooks** in the order the questions were asked.
- **Keep failed experiments,** in a separate notebook if they distract from the main story.
- **Fix the random seed,** so results can be repeated.
- **Move shared code into a small package** once several notebooks use the same functions.

## Sources

- Kris Longmore, Robot Wealth: [For The Love of The Game](https://ibkrcampus.com/campus/ibkr-quant-news/for-the-love-of-the-game/), on finding an edge before running a backtest
- Kris Longmore, Robot Wealth: [No Magic Formulas: How I Actually Decide What to Trade](https://ibkrcampus.com/campus/ibkr-quant-news/no-magic-formulas-how-i-actually-decide-what-to-trade/), on choosing strategies you can explain
- Robert Carver, *Systematic Trading*, on position sizing and no-trade buffers
- Harvey, Liu & Zhu (2016), "… and the Cross-Section of Expected Returns", on using a t-stat of 3 when many ideas are tested

*This is a research process, not investment advice.*
