<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Delta Neutral Funding. Hold the same perpetual long on one exchange and short on another, and keep the funding paid between them.">
</picture>

<p>
  <a href="https://flusso.stream/how-it-works#community"><img alt="Flusso tier: Prompt" src="https://img.shields.io/badge/flusso-prompt-12857a?style=flat-square"></a>
  <a href="https://flusso.stream/community"><img alt="Listed in Flusso Community" src="https://img.shields.io/badge/listed%20in-Flusso%20Community-171310?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5b5347?style=flat-square"></a>
</p>

This repository is the whole strategy: the prompt an AI follows, the rules behind it, the arithmetic, and the decision flow. Nothing is held back inside Flusso. Read it, run it with any agent, or fork it and change it.

| | |
| --- | --- |
| Tier | **Prompt.** A directive, with no trade record attached. [What the tiers mean](https://flusso.stream/how-it-works#community) |
| Market | Crypto perpetual futures |
| Reads | Gate, Bybit, Crypto.com, Kraken, KuCoin, OKX, Vest, and MEXC |
| Trades | Gate, Bybit, Crypto.com, Kraken, KuCoin, and OKX |
| Decision | Fixed rules. An AI or a script can follow them and reach the same answer. |

## The idea

Perpetual futures have no expiry, so exchanges keep their price near spot with a funding payment. When the contract trades above spot, longs pay shorts. When it trades below, shorts pay longs. The payment is made every 1, 4, or 8 hours, depending on the exchange.

The same coin often carries a different funding rate on two exchanges at the same moment. This strategy buys the perpetual where funding is lower and sells it where funding is higher, in equal size. Price moves cancel between the two legs. What is left is the funding gap, paid at every interval for as long as the gap holds.

The work is in deciding which gaps are worth taking. A gap has to be stable enough to outlast the cost of opening and closing four orders, and both books have to be deep enough to carry the size.

## The rules

| | |
| --- | --- |
| **Watches** | Funding rate, payout interval, 24 hour sign flips, 24 hour volume, open interest, and the order book, per venue, for every perpetual listed on at least two venues. |
| **Compares** | Every funding rate converted to a per-hour rate, so a 1 hour venue and an 8 hour venue can be read side by side. |
| **Enters when** | The per-hour gap between two venues, held for one day, annualises to about 25% or more after roughly 0.20% in round-trip costs, and the earning leg has flipped sign fewer than 6 times in 24 hours. |
| **Long leg** | The venue with the lower or more negative funding rate. |
| **Short leg** | The venue with the higher funding rate. Same underlying, equal notional. |
| **Sizes** | From the owner's allocation and risk limits. The strategy carries no size of its own. |
| **Exits when** | The gap closes or reverses, the legs drift out of balance, the hedge venue degrades, or about seven days have passed. Both legs close together. |
| **Stands down when** | Any required reading is missing, a price or book is older than 15 minutes, funding history is older than 2 hours, or no second venue lists the same underlying. |

The full directive is in [`STRATEGY.md`](STRATEGY.md). The same rules are written as [pseudocode](strategy/pseudocode.md), as [arithmetic with a worked example](strategy/arithmetic.md), and as a [flow chart](strategy/flow.md).

## Run it

**With any AI agent.** Give your agent the contents of [`STRATEGY.md`](STRATEGY.md) and access to live market data for the venues above. The prompt names every reading it needs and tells the agent to stop when one is missing.

**In Flusso.** Open [Community](https://flusso.stream/community), choose Delta Neutral Funding, and fork it into the Strategy Builder. Your copy starts as a draft. It places no orders until you connect a venue and switch it on, and it trades inside the limits you set on your account.

**With your own AI connected to Flusso.** [Connect your agent](https://flusso.stream/mcp/connect) and ask it to run this strategy. It reads the same market data Flusso does and reports every run, including the ones where it does nothing.

## What is in this repository

| File | What it is |
| --- | --- |
| [`STRATEGY.md`](STRATEGY.md) | The prompt. Self-contained, written for an AI agent. |
| [`strategy/rules.md`](strategy/rules.md) | Every rule in one table. |
| [`strategy/pseudocode.md`](strategy/pseudocode.md) | The decision loop, line by line. |
| [`strategy/arithmetic.md`](strategy/arithmetic.md) | The formulas, with a worked example. |
| [`strategy/flow.md`](strategy/flow.md) | The decision as a flow chart. |
| [`flow.json`](flow.json) | The same flow chart as data, drawn by Flusso Community. |
| [`flusso.json`](flusso.json) | The manifest Flusso Community reads to list this repository. |
| [`evidence/`](evidence/) | Trade records. Empty for now. |

## Evidence

This repository is published at the **Prompt** tier. It contains no trade record, and nothing here is a claim about performance.

When a record is published it will appear in [`evidence/`](evidence/) as a CSV with a signed statement from Flusso beside it, so anyone can check that the file has not been edited since it was exported.

## Risks

- **Funding can reverse.** The gap is not a coupon. A rate that paid you this morning can charge you this afternoon, and the stability check only describes the past day.
- **The legs are on two exchanges.** A margin call on one leg cannot be met with the profit on the other. A sharp move can liquidate the losing leg while the winning leg sits untouched somewhere else. Keep leverage low and margin spare on both sides.
- **One leg can fill without the other.** Two exchanges cannot fill atomically. For a moment you may hold a naked directional position. The rule is to close the filled leg at once.
- **Costs are an estimate.** The 0.20% figure assumes liquid books. In a thin market the real cost of four crossings can erase a week of funding.
- **Exchange risk is real.** Funds on an exchange are exposed to that exchange. A withdrawal halt on the hedge venue turns a neutral position into a directional one.

This is not investment advice. Trading can lose all of the money you put into it. You decide whether and how to use this strategy, and you are responsible for the orders your agent places.

## Publish your own

Any public repository with the topic `flusso-strategy` and a `flusso.json` at its root is listed in Flusso Community. [Read the publishing guide](https://flusso.stream/how-it-works#community).

## License

[MIT](LICENSE). Use it, change it, and publish what you build.
