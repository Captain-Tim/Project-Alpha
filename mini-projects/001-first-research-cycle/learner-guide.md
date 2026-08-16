# Mini Project 001 Learner Guide

## Your role

You will download the data, write the notebook and supporting code, inspect the
results, and write the retrospective. This guide tells you what evidence to
produce and what to check. It does not provide a completed analysis or a
trading result.

Read `design.md` before each stage. Do not change its fixed rule, dates, or
cost assumption after inspecting final-test results.

## Stage checkpoints

After each stage, update `learning-log.md` before moving on. Keep each entry
short and record:

- what the stage completed;
- learner feedback on difficulty, length, pace, and remaining confusion;
- coach feedback on demonstrated understanding and missing background.

Keep one `Current handoff` section at the end of `learning-log.md`. Replace
that section after each stage so it always states the latest project status
and the next small action. Do not keep a separate handoff inside each stage.

The learning log supports teaching adjustments and future-session continuity.
It is not a final retrospective or proof that a skill has passed review.

## Stage 1: Freeze the research plan

Create `research-plan.md` before downloading or analysing data. Copy these
decisions from `design.md`:

- the SPY research question and hypothesis;
- the rule and baseline;
- the 2010-2020 development period and 2021-2025 final-test period;
- the 0.10% round-trip cost; and
- the three final-test conclusion labels: `supported`, `rejected`, and
  `inconclusive`.

Add the chosen public data source, its URL, its stated terms, and the date you
download it. This file becomes frozen once you begin the notebook.

## Stage 2: Save and inspect the raw data

Create `data/raw/` and save the original CSV there without editing it. Create
`data-audit.md` and record:

- the source URL, download date, data coverage, and source trading-day label;
- the names and meaning of the `Open` and `Close` fields;
- whether the values are adjusted or unadjusted;
- the count and treatment of missing or duplicate dates;
- whether any open or close values are non-positive;
- whether the dates are in chronological order; and
- the limitation that dividends, splits, and trading outside regular hours are
  not handled.

Stop and investigate before continuing if the selected development or
final-test period has a missing required price.

## Stage 3: Write the rule only after a hand check

Before loading real data into a strategy calculation, implement a small,
hand-checkable example from `design.md`:

1. A close falls from 100 to 99, so the next session has a trade.
2. The next open is 98 and the next close is 100.
3. Confirm that gross return is `100 / 98 - 1` and net return subtracts 0.10%.
4. Change the second close to 101 and confirm the next-session rule return is
   zero.

Keep this check in the notebook or in a small test file. Do not proceed until
you can explain why the next open is used for execution but not for the
signal.

## Stage 4: Build the research notebook

Create one notebook in `notebooks/`. It should, in this order:

1. Load only the saved raw CSV.
2. Sort and validate the dates again.
3. Construct the negative-day signal from the previous two closes.
4. Shift the signal so that it controls the next trading session, not the
   session that created it.
5. Calculate the rule's daily net return, using zero on cash days.
6. Calculate the baseline's daily net return, applying the same 0.10% cost on
   every baseline trading day.
7. Assign each return to development or final test by its execution date.

Write a short Markdown explanation next to the calculation that states the
timeline: close creates signal, next open enters, next close exits.

## Stage 5: Inspect development results

Use only 2010-2020 for this stage. Produce development-period values for:

- number of rule trading days;
- rule mean net daily return;
- baseline mean net daily return; and
- cumulative net return for both series.

If a result looks surprising, inspect the data and code. You may fix a clear
implementation error, but record the change and reason in `research-log/`.
Do not change the rule, cost, date split, or conclusion criteria.

## Stage 6: Run the final test once

After the development notebook, sanity check, and frozen plan are complete,
run the same fixed calculation on 2021-2025. Save:

- the rule and baseline trade-day counts;
- their mean net daily returns;
- their cumulative net returns; and
- one cumulative-return chart with both series.

Apply the frozen conclusion rule exactly:

- `supported`: both rule measures exceed the baseline;
- `rejected`: both rule measures are below the baseline;
- `inconclusive`: one measure is higher and the other is lower.

Do not rerun the final test with a changed signal, date range, cost, or
baseline to seek a better result.

## Stage 7: Write the result and retrospective

Create `results/summary.md`. State the development and final-test values
separately, then give the conclusion label and one plain-language sentence
about what it means.

Complete `retrospective.md` with links to `research-plan.md`, `data-audit.md`,
the notebook, the result summary, and the chart. For each skill you submit for
review, explain what the linked evidence demonstrates. Do not mark a Project
Ygg status here.

End the retrospective by naming one limitation and one skill to practise again
in a different project.

## When to ask for review

Ask for review only after all of these are true:

- the raw CSV is saved and documented;
- the hand-checkable sanity case passes;
- the development and final-test calculations use the frozen rule;
- the result summary and chart exist; and
- the retrospective links the evidence for each submitted skill.

At review time, the result can be negative or inconclusive. The review checks
your research process and explanation, not whether the rule made money.
