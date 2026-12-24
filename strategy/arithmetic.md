# Delta Neutral Funding calculations

Use signed fractions per payout. Divide by the interval in hours before comparing venues. Express costs relative to one leg, including both trades in and both trades out.

```text
g = short rate / short hours − long rate / long hours
c = max(0.0020, total estimated round-trip costs / one-leg notional)
d = min(24 × g, net funding fraction from scheduled payments in 24h) − c
qualifies when 365 × d ≥ 0.25
```

This is a simple annualized hurdle. Funding can change before the next payment. The fraction uses one leg as its denominator, so it is not a return on portfolio equity.

For the scheduled projection, start at the expected entry and end 24 hours later. Add only eligible receipts, subtract possible debits and prorate continuous accrual over the actual time held. Count each boundary once. Recalculate the calendar after a contract change. The [half-hour example](research.md) shows how two clocks can reverse the apparent spread. Keep changes in the basis separate from the funding ledger.

## Auto sizing

For each selected execution venue start with current spendable funds. Cash already excludes committed money. When the basis is equity, deduct uncovered exposure once. Verify the balance is live, at most 180 seconds old and covers existing reserves. In Paper use the simulated account.

```text
local[i] = floor(100 × 0.90 × net_spendable_USD[i]) / 100
A        = sum(local[i]) over distinct selected venues
A        = min(A, unused_strategy_cap_USD) when a cap exists
```

A percentage cap uses current account equity less commitments against that cap. Apply a manual notional ceiling separately to each leg after sizing. A zero cap stops new entries. Each venue must fund its own debit and fees.

With $400 and $600 spendable, the local limits are $360 and $540. A is $900, so each leg can reach $45. If the common index values are $3 and $5 per lot, 15 and 9 lots match. With an owner cap of $32 per leg, the largest common notional is $30, or 10 and 6 lots. Check the funding hurdle again at that depth.

## Worked example

| Leg | Funding per payment | Interval | Funding per hour |
| --- | ---: | ---: | ---: |
| Long | −0.010% | 8 hours | −0.00125% |
| Short | +0.060% | 4 hours | +0.01500% |

With three long payments and six short payments, the projected gap is 0.39% per day. Subtract the 0.20% cost floor to get 0.19%. Multiplying by 365 gives 69.35%.

With A = $20,000, the 5% cap is $1,000 per leg. At that size, projected funding is $3.90 and projected costs are $2.00, leaving $1.90 before basis P&L. If the smaller funded book supports only $800, cut both legs to $800 or less, round down to compatible lots and repeat the test.

These examples use hypothetical inputs. See the [order procedure](../STRATEGY.md) and [Bybit’s funding calculation](https://www.bybit.com/en/help-center/article/Funding-fee-calculation).
