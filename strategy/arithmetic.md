# Delta Neutral Funding calculations

Use signed fractions per payout. Divide by the interval in hours before comparing venues. Express costs relative to one leg, including both trades in and both trades out.

```text
g = short rate / short hours − long rate / long hours
c = max(0.0020, total estimated round-trip costs / one-leg notional)
d = min(24 × g, net funding fraction from scheduled payments in 24h) − c
qualifies when 365 × d ≥ 0.25
```

This is a simple annualized hurdle. Funding can change before the next payment. The fraction uses one leg as its denominator, so it is not a return on portfolio equity.

## Worked example

| Leg | Funding per payment | Interval | Funding per hour |
| --- | ---: | ---: | ---: |
| Long | −0.010% | 8 hours | −0.00125% |
| Short | +0.060% | 4 hours | +0.01500% |

With three long payments and six short payments, the projected gap is 0.39% per day. Subtract the 0.20% cost floor to get 0.19%. Multiplying by 365 gives 69.35%.

With $20,000 unused, the 5% cap is $1,000 per leg. At that size, projected funding is $3.90 and projected costs are $2.00, leaving $1.90 before basis P&L. If the smaller funded book supports only $800, cut both legs to $800 or less, round down to compatible lots and repeat the test.

These examples use hypothetical inputs. See the [order procedure](../STRATEGY.md) and [Bybit’s funding calculation](https://www.bybit.com/en/help-center/article/Funding-fee-calculation).
