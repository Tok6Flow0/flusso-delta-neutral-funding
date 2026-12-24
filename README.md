<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Delta Neutral Funding. Hold the same perpetual long on one exchange and short on another, and keep the funding paid between them.">
</picture>

<p>
  <a href="https://flusso.stream/how-it-works#community"><img alt="Flusso tier: Prompt" src="https://img.shields.io/badge/flusso-prompt-12857a?style=flat-square"></a>
  <a href="https://flusso.stream/community"><img alt="Listed in Flusso Community" src="https://img.shields.io/badge/listed%20in-Flusso%20Community-171310?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5b5347?style=flat-square"></a>
</p>

# Delta Neutral Funding

Perpetuals on two exchanges can pay different funding rates for the same underlying. Buy where hourly funding is lower and sell where it is higher. Test the projected receipts against the cost of four trades, then size both legs to the same exposure.

Consider two perpetuals on the same asset. One exchange shows 0.04% every eight hours and the other shows 0.01% every hour. The smaller quote pays twice as much per hour. Even so, the gap earns only 0.12% over a full day at unchanged rates. With a 0.20% minimum round-trip cost, the strategy skips this pair and checks the next one. [See how to verify the payout clocks](strategy/research.md).

## Trading rules

| Step | Decision |
| --- | --- |
| **Scope** | Same underlying, opposite perpetual positions on different eligible exchanges. |
| **Screen** | Check hourly funding, scheduled payments, sign changes, volume, open interest and depth. Require fewer than six flips per earning leg in 24 hours. |
| **Entry** | Require a simple annualized net one-day projection of at least 25%, using a round-trip cost floor of 0.20% of one leg. Rank by net carry. |
| **Auto** | Keep 10% of spendable funds free on each selected venue. Sum the remaining amounts and apply any smaller unused allocation to get A. |
| **Size** | Cap each leg at 5% of A. Reduce both to match exposure within funded depth, lot sizes and risk limits. |
| **Orders** | Submit the low-rate buy and high-rate sell together as independent limit orders. |
| **Mismatch** | Cancel remaining quantities. Close unmatched exposure reduce-only immediately. Unwind both if a smaller valid hedge cannot be formed. |
| **Exit** | Close both on a nonpositive gap, excess drift, venue degradation, a required risk exit or seven days from first fill. |

## Run the procedure

1. Open [Delta Neutral Funding in Flusso Community](https://flusso.stream/app/community?repo=Tok6Flow0%2Fflusso-delta-neutral-funding) and fork version 2.2.0, or give your agent the full [STRATEGY.md](STRATEGY.md). Existing forks keep their saved versions.
2. Select the account, validate the strategy and choose Auto sizing. Select two funded venues with compatible contracts and reduce-only closes. A comparison feed cannot fund a leg.
3. Choose the AI runner, cadence and risk limits. Enable the intended mode. In Live, an authorized runner submits qualifying orders. Paper uses simulated balances and fills. Smart Risk can restrict a run to paper or signals.
4. Check the first receipt for the budget, binding constraint, order state and confirmed fills. Both legs use the smaller matched exposure after rounding to venue lots.

Auto uses the current account’s spendable funds when no strategy allocation is assigned. An explicit zero cap stops new entries. A failed balance or policy read is a blocker. [See the calculations](strategy/arithmetic.md) for a worked example.

## TradingView

Paste [indicator.pine](strategy/indicator.pine) into TradingView’s Pine Editor, save it and add it to the chart. In Settings → Inputs, replace every default Close source with the corresponding synchronized external plot. The source must return `na` for stale or missing observations.

Bind two signed rates in percentage points per payment, then set both intervals in hours and estimated round-trip cost in percentage points. With A at −0.01 every eight hours, B at 0.06 every four hours and a cost of 0.20, expect 69.35% and long A. The chart projects regular payments. The agent also checks the actual payout calendar.

Enable **All external plots are mapped** last. Select the study’s alert condition and use Once Per Bar Close. Recreate alerts after input changes. This Pine v6 indicator calculates a screen from supplied plots. It has no exchange connection and cannot verify orders or settlements. See [TradingView’s source inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/).

## Files

| File | Purpose |
| --- | --- |
| [STRATEGY.md](STRATEGY.md) | Full order, recovery and exit procedure |
| [Research](strategy/research.md) | Exchange notices, funding schedules and a partial-hour example |
| [Rules](strategy/rules.md) | Entry and management checks |
| [Calculations](strategy/arithmetic.md) | Sizing formulas and worked examples |
| [Pseudocode](strategy/pseudocode.md) | Decision loop |
| [Flow chart](strategy/flow.md) and [flow.json](flow.json) | Human and machine-readable flows |
| [indicator.pine](strategy/indicator.pine) | Pine v6 study with setup and alert notes |
| [flusso.json](flusso.json) | Community manifest and file paths |

## Risks and evidence

Basis can widen while the hedge is open. Each venue applies its own margin rules. A failed leg leaves price exposure and a funding reversal can consume the expected spread.

This is a **Prompt** listing. The [evidence directory](evidence/) has no verified trading record. All examples are illustrative. Trading can lose capital.

[MIT license](LICENSE)
