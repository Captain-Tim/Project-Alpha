# Mini Project 001 Research Plan

## Research question

Does a rule that holds SPY during the next trading session after a negative
close-to-close day produce higher net daily intraday returns than holding SPY
in every trading session?

## Hypothesis

In the 2021-2025 final-test period, the rule's mean net daily intraday return
will be higher than the baseline's mean net daily intraday return.

## Rule

After the regular-session close on day `t`, the signal is true when
`Close(t) < Close(t-1)`. `Open(t+1)` does not participate in the signal.

When the signal is true, submit a market-on-open buy order before day `t+1`
opens, buy SPY at `Open(t+1)`, and sell it at `Close(t+1)`. Otherwise, hold
cash for day `t+1` and record a return of zero.

The gross trade return is `Close(t+1) / Open(t+1) - 1`. The net trade return
is the gross trade return minus a fixed 0.10% round-trip cost. No cost is
charged on a cash day.

## Baseline

The baseline buys SPY at every trading day's open and sells it at that day's
close. Its net daily return is `Close(t) / Open(t) - 1` minus the same fixed
0.10% round-trip cost on every trading day.

## Research periods

- **Development period:** 2010-01-01 through 2020-12-31.
- **Final-test period:** 2021-01-01 through 2025-12-31.

The development period is used to check the data and implementation. Inspect
the final-test period only after the research plan, implementation, and sanity
checks are complete.

Assign each return to a period by its execution date. A return earned on a
2021 trading day belongs to the final-test period even when its signal uses
the final 2020 close. Do not include a return earned on a 2021 trading day in
the development results.

## Final-test conclusion criteria

Compare the rule with the baseline using cumulative net return and mean net
daily intraday return in the final-test period.

- **Supported:** both measures are higher for the rule than for the baseline.
- **Rejected:** both measures are lower for the rule than for the baseline.
- **Inconclusive:** the measures split directions, or either measure is equal
  for the rule and the baseline.

These labels report the result of this learning exercise. They are not
statistical proof of an edge or an investment recommendation.

## Data source

- **Provider:** Twelve Data.
- **Instrument:** SPY, daily bars.
- **API documentation:** <https://twelvedata.com/docs>.
- **Terms reviewed:** <https://twelvedata.com/terms>.
- **Requested coverage:** 2009-12-30 through 2025-12-31. The two 2009 dates
  provide the prior closes needed to form the first 2010 signal; research
  returns still begin on 2010-01-01.
- **Adjustment policy:** request `adjust=none` and use the returned `open` and
  `close` fields. Do not use adjusted-close or dividend-return data.
- **Trading session:** request daily bars without pre-market or after-hours
  data. Confirm the exchange-local trading-date label during the data audit.
- **Expected fields:** `datetime`, `open`, `high`, `low`, `close`, and
  `volume`. This project uses `datetime`, `open`, and `close`.
- **Download date:** 2026-08-16.

Use this request template without an API key in the URL:

```text
https://api.twelvedata.com/time_series?symbol=SPY&interval=1day&start_date=2009-12-30&end_date=2026-01-01&adjust=none&format=CSV&order=asc
```

The API request uses `end_date=2026-01-01` because Twelve Data treats the end
boundary as exclusive for daily data. The saved research coverage still ends
on 2025-12-31.

Authenticate with the `Authorization` header. Keep the API key outside the
repository and never write it to a tracked file.

Twelve Data's Basic plan permits internal, non-commercial use but does not
permit redistribution of the raw market data. Save the unchanged CSV under
`data/raw/`, keep it out of Git, and publish only derived research outputs.
Public reports and charts that use the data must include the attribution
`Data provided by Twelve Data` with a link to <https://twelvedata.com/>.
