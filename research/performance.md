# Trading performance reporting

[Portfolio](../README.md) · [Systematic research](../projects/systematic-research.md)

## Current status

As of 28 November 2026, the current strategies are being evaluated through historical backtests and a demo account. Live-money deployment is planned after further hypothesis testing and improvements. A public, reconciled live performance series is not available here.

Preliminary Sharpe estimates are kept out of the portfolio headline until each can be attached to a specific version, period, return series and cost treatment. A high backtest estimate and a demo deployment are separate pieces of evidence.

## What a result will include

| Item | Required context |
| --- | --- |
| Evaluation type | Discovery backtest, historically untouched test, forward demo, or live money |
| Strategy and selection | Version/hash, when rules were frozen, configurations explored, and prior exposure to the test period |
| Sample | Exact start/end, venue, assets, data source and number of observations/trades |
| Accounting | Marked portfolio equity, idle cash, open positions, deposits/withdrawals, leverage and allocated capital |
| Execution | Maker/taker rules, partial fills, latency, rejected orders and any simulated fill assumptions |
| Costs | Fees, spread treatment, slippage, funding/borrow where applicable; avoid charging spread twice |
| Performance | Net return, maximum drawdown, volatility, exposure, turnover and a suitable benchmark |
| Sharpe | Sampling frequency, risk-free convention, annualisation and dependence-aware uncertainty |

## Calculation convention

Use a consistently sampled portfolio-equity return series, including open positions and days with no trades. Adjust for external cash flows at their actual timestamps, or use explicitly described subperiod accounting. Per-trade returns are not a substitute for portfolio returns.

For excess returns `x[t] = portfolio_return[t] - risk_free_return[t]`, the conventional estimate is `sqrt(A) * mean(x) / sample_std(x)`. State `A` and the return calendar. Square-root annualisation assumes suitable dependence conditions; serial correlation can distort it. Report uncertainty using a method that respects dependence, and do not describe an annualised statistic from a short sample as a year of realised performance.

## Protecting the strategy while showing the work

A public report can use neutral strategy names and publish normalised net equity, monthly returns, drawdowns, turnover, assumptions and broad mechanism. Exact thresholds, signal code, recent position details and credentials can remain private. The public report should still be specific enough for a reader to understand what was measured.

Separate simulated and realised series visibly. If strategy rules change during demo or live operation, identify the change rather than presenting the whole period as a frozen-system test. A profitable descendant strategy does not, by itself, prove that a particular state or sizing feature caused the improvement.

## References

- William F. Sharpe, [The Sharpe Ratio](https://stanford.edu/~wfsharpe/art/sr/sr.htm), 1994: definition and time dependence.
- Andrew W. Lo, [The Statistics of Sharpe Ratios](https://rpc.cfainstitute.org/research/financial-analysts-journal/2002/the-statistics-of-sharpe-ratios), 2002: estimation uncertainty and serial correlation.
