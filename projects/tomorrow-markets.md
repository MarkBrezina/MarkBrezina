# Tomorrow Markets

[Portfolio](../README.md) · [Interactive project](https://tomorrowmarkets.github.io/) · [Source](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io)

**A browser-based trading and portfolio simulation project.** It lets me explore order-book mechanics, trader behaviour and the design of an interface where users can trade manually or specify algorithms.

## My contribution

I developed the project concept, market behaviours and game features, with implementation across the trading engine and user interface. It connects my simulation research with a usable application for people learning how markets and trading rules interact.

## Source review route

| Area | Entry point |
| --- | --- |
| Matching and order-book mechanics | [OrderBook.js](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/blob/main/src/engine/OrderBook.js) |
| Market and agent behaviour | [BotFleet.js](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/blob/main/src/engine/BotFleet.js) and [MarketRegimes.js](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/blob/main/src/engine/MarketRegimes.js) |
| Historical and portfolio modes | [HistoricalMarket.js](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/blob/main/src/engine/HistoricalMarket.js) and [PortfolioChallenge.js](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/blob/main/src/engine/PortfolioChallenge.js) |
| Algorithm interface | [AlgoAPI.js](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/blob/main/src/engine/algo/AlgoAPI.js) and the neighbouring runners |
| Application checks | [Tests](https://github.com/TomorrowMarkets/tomorrowmarkets.github.io/tree/main/tests) |

The repository distinguishes implemented features from future patch plans. Shared leaderboards and daily portfolios depend on the configured Supabase backend and data publisher. The deployed service was not functionally tested as part of this portfolio review.

## What this demonstrates

Modular application design, stateful trading/accounting logic, database-backed features and the translation of quantitative ideas into an interactive product. Simulated returns and game scores describe the environment being played; they do not establish live investment performance.

**Tools:** JavaScript, HTML/CSS, Supabase/PostgreSQL and Python data tooling.  
**Relevant roles:** research development, data products and simulation engineering.
