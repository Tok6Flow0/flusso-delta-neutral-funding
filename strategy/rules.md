# Delta Neutral Funding rules

| Step | Decision |
| --- | --- |
| **Scope** | Same underlying, opposite perpetual positions on different eligible exchanges. |
| **Screen** | Check hourly funding, scheduled payments, sign changes, volume, open interest and depth. Require fewer than six flips per earning leg in 24 hours. |
| **Entry** | Require a simple annualized net one-day projection of at least 25%, using a round-trip cost floor of 0.20% of one leg. Rank by net carry. |
| **Size** | Cap each leg at 5% of unused strategy allocation. Reduce both to match exposure within funded depth, lot sizes and risk limits. |
| **Orders** | Submit the low-rate buy and high-rate sell together as independent limit orders. |
| **Mismatch** | Cancel remaining quantities. Close unmatched exposure reduce-only immediately. Unwind both if a smaller valid hedge cannot be formed. |
| **Exit** | Close both on a nonpositive gap, excess drift, venue degradation, a required risk exit or seven days from first fill. |

Use the [full procedure](../STRATEGY.md) for data age, sizing, retries and reconciliation. The [worked example](arithmetic.md) uses hypothetical inputs.
