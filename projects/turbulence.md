# Turbulence and inventory sizing

[Portfolio](../README.md) · [Repository](https://github.com/MarkBrezina/Turbulence-Adjusted-Inventory-Position-Sizing) · [Related research](systematic-research.md)

**Research question:** does adapting entry distance, inventory and holding time to market state improve a dip-buying strategy beyond a simple volatility-based baseline?

## Design

The proposal separates the signal, state estimate, position sizing and order handling. Its planned comparison is fixed rules, volatility-scaled entries, volatility targeting, and a fuller state-conditioned policy. A shared accounting and fill model is needed to attribute any difference to the additional state information.

## What can currently be concluded

The public project began as a research design. Related tests in the central archive show useful distinctions: volatility targeting can reduce drawdown without increasing Sharpe; wick-ladder results differ markedly between early crypto data and non-crypto markets; and candle-based maker fills can dominate apparent profitability.

Those results are relevant context. They are not a completed matched test of the original full state-conditioned policy against its volatility-only baseline. The current backtest and demo Sharpe estimates have not yet been connected to a public run manifest with dates, costs, equity series and strategy versions.

## Evidence needed for the next result

Compare the same base strategy and dataset under each sizing policy, with equal risk constraints, frozen selection rules and identical execution assumptions. Report return, drawdown, exposure, turnover, time underwater, adverse excursion and performance by period. Keep a later demo or live record separate from historical research.

The value of this project is the attempt to isolate what the sizing layer contributes. A profitable descendant strategy, by itself, does not answer that attribution question.
