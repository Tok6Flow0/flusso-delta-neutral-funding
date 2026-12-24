# Delta Neutral Funding rules

Before sizing, use the [research guide](research.md). Verify both funding schedules and check official changes to each instrument. Exclude uncertain credits, include possible debits and verify available exit liquidity.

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

Select two funded venues with compatible contracts and reduce-only closes. A comparison feed cannot fund a leg. Both legs use the smaller matched exposure after rounding to venue lots.

Use the [full procedure](../STRATEGY.md) for data age, sizing, retries and reconciliation. The [worked example](arithmetic.md) uses hypothetical inputs.
