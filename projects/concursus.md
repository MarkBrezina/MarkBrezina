# Concursus

[Portfolio](../README.md) · [Repository](https://github.com/MarkBrezina/Concursus) · [Package guide](https://github.com/MarkBrezina/Concursus/blob/main/src/README.md)

**A Python simulation library for comparing models with theory and data.** The installable package is called `stochastics`; the maintained package and tests live under `src/`.

## The question

How can stochastic processes, agent-based markets and physical simulations share useful conventions while retaining checks specific to each model?

## My contribution

I designed the package structure, APIs, model choices and validation approach. The project grew from earlier stochastic-process, physics and insurance work. Large parts of the current implementation were written or rewritten with AI assistance, as the repository explains.

## What is implemented

| Component | Examples | Validation approach in the project |
| --- | --- | --- |
| Baseline processes | GBM, OU, CIR, Heston, jumps and Hawkes processes | Compare simulated moments with theoretical quantities where available |
| Finance | Limit order book, agent-based exchange, insurance and market models | Order/accounting checks, insurance quantities and market diagnostics |
| Real-data benchmark | Equity, FX and crypto stylised facts | Bootstrap-scaled discrepancies, calibration/holdout separation and compute comparisons |
| Physics and populations | Particle interactions, epidemics, ecosystems and wealth exchange | Conserved quantities, energy bookkeeping and model-specific checks |

## A short review route

1. Read the [package overview](https://github.com/MarkBrezina/Concursus/blob/main/src/README.md).
2. Inspect the [baseline notebook](https://github.com/MarkBrezina/Concursus/blob/main/src/notebooks/03_baseline_processes.ipynb) and [market-model notebook](https://github.com/MarkBrezina/Concursus/blob/main/src/notebooks/06_market_models.ipynb).
3. Compare the [benchmark implementation](https://github.com/MarkBrezina/Concursus/blob/main/src/stochastics/finance/benchmark.py) with its [tests](https://github.com/MarkBrezina/Concursus/blob/main/src/tests/test_finance_benchmark.py).

The repository contains a substantive test suite. Its presence is evidence of the testing approach, not a statement that every test was rerun during this portfolio review. A model's fit to stylised facts also does not establish profitable trading.

**Tools:** Python, NumPy, SciPy, pandas and matplotlib.  
**Relevant roles:** quantitative developer, research engineer, model validation and scientific software development.
