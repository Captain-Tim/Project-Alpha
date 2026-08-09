# Mini Project 001 Design

## Status

Design approved. Implementation not started. The project has no result yet.

## Research question

Does a rule that holds SPY during the next trading session after a negative
close-to-close day produce higher net daily intraday returns than holding SPY
in every trading session?

SPY is an exchange-traded fund that tracks large US companies. This project
uses it only as a simple, liquid example dataset.

## Hypothesis and baseline

The hypothesis is that the rule's mean net daily intraday return is higher
than the baseline's mean net daily intraday return in the final-test period.
The rule has a return of zero on days without a signal.

The baseline holds SPY from every trading day's open to its close. It uses the
same data period and the same fixed round-trip cost assumption as the rule.

The final-test conclusion uses two measures: cumulative net return and mean
net daily intraday return. The result is `supported` only when both measures
are higher for the rule than for the baseline. It is `rejected` only when both
are lower. It is `inconclusive` when the measures disagree. This is a learning
rule for reporting a comparison, not statistical proof of an edge.

The project does not make an investment recommendation.

## Fixed research plan

- **Instrument:** SPY.
- **Frequency:** daily open and close prices.
- **Development period:** 2010-01-01 through 2020-12-31.
- **Final-test period:** 2021-01-01 through 2025-12-31.
- **Signal:** after the regular-session close on day `t`, a negative day means
  `Close(t) < Close(t-1)`. `Open(t+1)` does not participate in the signal.
- **Rule:** when the signal is true, submit a market-on-open buy order before
  day `t+1` opens, buy at `Open(t+1)`, and sell at `Close(t+1)`. Otherwise
  hold cash for day `t+1`.
- **Gross trade return:** `Close(t+1) / Open(t+1) - 1`.
- **Net trade return:** gross trade return minus a fixed 0.10% round-trip
  cost. No cost is charged on a cash day.
- **Baseline return:** `Close(t) / Open(t) - 1` minus the same fixed 0.10%
  round-trip cost on every baseline trading day.
- **No tuning:** do not change the one-day signal, time periods, or cost after
  inspecting the final-test result.

The development period is for checking the data and implementation. The final
test may be inspected only after the rule and checks above are complete.
Returns belong to a period by their execution date: a return earned on a 2021
trading day belongs to the final test even when its signal uses the final 2020
close. Development results must not include a return earned on a 2021 trading
day.

## Data contract

Before analysis, choose one publicly downloadable daily SPY OHLC data source.
Use regular-session, unadjusted `Open` and `Close` fields. Record its URL,
download date, licence or stated terms, date coverage, source timezone or
trading-day label, field definitions, and adjustment policy in `data-audit.md`.
Save the downloaded raw CSV unchanged under `data/raw/` and use that saved
file for all subsequent runs.

The data audit must check for missing or duplicate dates, non-positive open or
close values, unexpected ordering, and any date gaps that affect the selected
periods. It must state that dividends, splits, and pre-market or after-hours
trading are out of scope. A data provider is an acquisition detail, not a
parameter to tune.

## Required outputs

- `research-plan.md`: the frozen execution copy of the question, hypothesis,
  baseline, fixed rules, data-source record, and date split before final
  evaluation. `design.md` records the approved design rationale.
- `data-audit.md`: source record and data-quality findings.
- `notebooks/`: one research notebook that loads the saved raw CSV, produces
  the rule and baseline, and writes the outputs.
- `results/summary.md`: trade count, mean intraday return, cumulative return,
  and a plain-language comparison for the development and final-test periods.
- `results/`: a cumulative-return chart for the rule and baseline.
- `retrospective.md`: linked evidence, review results, limitations, and the
  next skill to practise.

## Sanity check

Before using real data, test this hand-checkable case:

1. Day `t-1` closes at 100 and day `t` closes at 99, so the signal is true.
2. Day `t+1` opens at 98 and closes at 100.
3. The gross rule return is `100 / 98 - 1`, and the net return deducts 0.10%.
4. If day `t` instead closes at 101, the next-day rule return is zero because
   the strategy remains in cash.

The implementation must reproduce both cases exactly.

## Skill-review scope

The retrospective may submit evidence for Skills 1-12, 14, 15, and 20 in the
[quant research skill map](../../docs/quant-research-skill-map.md).

| Skill candidates | Planned evidence |
|---|---|
| 1-4 | `research-plan.md` |
| 5-6 | `data-audit.md` and the saved raw CSV |
| 7-8 | the data-audit record and notebook variable definitions |
| 9 | rerun instructions, settings, and generated outputs |
| 10-12 | notebook rule, hand-checkable sanity cases, and timeline explanation |
| 14 | `results/summary.md` and the cumulative-return chart |
| 15 | the frozen date split and separate development/final-test outputs |
| 20 | `retrospective.md` |

Skill 13 uses the fixed cost above as a supporting constraint, but is not an
initial verification target. Skills 16-19 are out of scope for verification in
this project.

## Limits

This is one historical SPY study with one rule, one fixed cost assumption, and
two fixed time periods. It cannot establish a tradable edge, realistic trading
costs, robustness across rules or markets, or future performance.
