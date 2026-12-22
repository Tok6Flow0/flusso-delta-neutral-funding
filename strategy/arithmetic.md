# Delta Neutral Funding: the arithmetic

## Put every rate on the same clock

```
rate_per_hour = funding_rate / payout_interval_hours
```

A rate of 0.04% paid every 8 hours is 0.005% per hour. A rate of 0.01% paid every hour is 0.010% per hour. The second market pays twice as much, though its headline rate is four times smaller.

## The gap you are paid

A long pays funding when the rate is positive and receives it when the rate is negative. A short is the mirror image. With the long on venue L and the short on venue S:

```
gap_per_hour = rate_per_hour(S) - rate_per_hour(L)
```

The gap is positive whenever S has the higher rate. Both rates can be positive: you receive the larger one and pay the smaller one.

## What it costs to collect

Four orders cross the book: two to open, two to close.

```
round_trip_cost ≈ 0.20% of notional
```

Treat that figure as a floor. A thin book costs more, and the real number comes from walking the book at your size.

## The test

```
net_one_day = gap_per_hour × 24 − round_trip_cost
net_apy     = net_one_day × 365
open only if net_apy ≥ about 25%
```

Rearranged, the gap has to pay more than about 0.27% a day before the trade is worth opening.

## Worked example

These numbers illustrate the arithmetic. They are not a record of any trade.

| | Venue L (long) | Venue S (short) |
| --- | --- | --- |
| Funding rate | −0.010% | +0.060% |
| Payout interval | 8 hours | 4 hours |
| Rate per hour | −0.00125% | +0.01500% |

```
gap_per_hour = 0.01500% − (−0.00125%) = 0.01625%
net_one_day  = 0.01625% × 24 − 0.20%  = 0.19%
net_apy      = 0.19% × 365            = 69.35%
```

The pair clears the test. On $10,000 a leg, one day pays about $39.00 in funding against about $20.00 in costs. Once the position is open, the cost of leaving is the same whenever you leave. So the position stays for as long as the gap is still positive, and closes when it is not.
