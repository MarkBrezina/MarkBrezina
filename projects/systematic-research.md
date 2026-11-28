# Systematic trading research

[Portfolio](../README.md) · [Research archive](https://github.com/TomorrowCapitalResearch/Centralised-system) · [Performance reporting](../research/performance.md)

My independent research tests how price, volume, volatility and market participation relate to subsequent returns, and whether any association survives a trading implementation. The public `Centralised-system` repository currently contains research notes, designs and reported experiment results. It is not a released execution system.

## What the work demonstrates

- Defining measurable hypotheses and simple controls before expanding model complexity.
- Comparing discovery and later evaluation periods, and recording when a promising result disappears.
- Separating entry logic from sizing, regime filters and execution assumptions.
- Considering timestamp availability, overlapping labels, trading costs and uncertain maker fills.
- Keeping negative results available so that rejected ideas do not repeatedly return as new discoveries.

## Selected reported findings

These figures are transcribed from the linked research notes. The underlying runs were not reproduced for this portfolio. They describe different experiments, not one combined strategy.

| Experiment | Reported result | Interpretation |
| --- | --- | --- |
| Volatility targeting across 310 strategy/period pairs | Mean Sharpe 0.057 to 0.058 | Risk scaling did not materially improve average Sharpe in this set |
| Inverse-volatility Donchian sizing | Maximum drawdown approximately 9% to 4%, Sharpe unchanged | A risk-management improvement can matter without creating alpha |
| Wick ladder on non-crypto markets | All six tested cells lost in both periods | The crypto result did not transfer under these test assumptions |
| Wick ladder on early BTC/USD | Reported 10-slot-book Sharpe 4.18 on 2012-2016 data | Historical simulation with strong fill/venue limitations; not the current strategy's live return |

Read the [full strategy tests and caveats](https://github.com/TomorrowCapitalResearch/Centralised-system/blob/92009ecaa7346d35e40c60d9bd4bc13f4fc2445a/hypotheses/strategies/readme.md). Early BTC results used a later venue's assumed fee schedule, and much of the per-fill profit also appeared in sign-flipped controls. The result calls for fill-level investigation rather than a headline profitability claim.

## Current work

I am extending the research into market-state descriptions, inventory sizing and execution controls. The strategies currently under consideration have backtest and demo results; live deployment is planned after further testing. These statements do not establish a live-money record.

[Turbulence and inventory study](turbulence.md) describes the distinction between that proposal, related historical tests and the evidence still needed to measure its incremental contribution.

**Tools:** Python, pandas, NumPy, statistical diagnostics, time-series modelling and research notebooks.  
**Relevant roles:** quantitative research, research development, performance analysis and model validation.
