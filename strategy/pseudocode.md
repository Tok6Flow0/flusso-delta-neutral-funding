# Delta Neutral Funding: pseudocode

The decision loop from [`STRATEGY.md`](../STRATEGY.md), written so it can be traced line by line. It describes the logic. It is not an executable program.

```
every scan:
    markets = perpetuals listed on two or more venues

    for underlying in markets:
        legs = []
        for venue in venues_listing(underlying):
            leg = read(venue, underlying)            # funding, interval, flips, volume, open interest, book
            if leg.price_age > 15 minutes:  continue
            if leg.funding_age > 2 hours:   continue
            if any required field missing:  continue
            leg.rate_per_hour = leg.funding_rate / leg.interval_hours
            legs.append(leg)

        if count(legs) < 2: continue

        long_leg  = leg with the lowest  rate_per_hour      # pays least, or is paid
        short_leg = leg with the highest rate_per_hour      # is paid most
        if long_leg.venue == short_leg.venue: continue
        if short_leg.venue not in trading_venues or long_leg.venue not in trading_venues: continue

        earning = the leg whose funding you receive
        if earning.flips_24h >= 6: continue
        if thin(long_leg) or thin(short_leg): continue      # thin = weak volume and weak open interest together

        gap_per_hour = short_leg.rate_per_hour - long_leg.rate_per_hour
        net_one_day  = gap_per_hour * 24 - 0.0020            # about 0.20% round trip, both legs, in and out
        net_apy      = net_one_day * 365
        if net_apy < 0.25: continue

        candidates.append(underlying, long_leg, short_leg, net_apy)

    best = candidate with the highest net_apy
    if best is none:
        report("no qualifying pair", examined, reasons)
        return

    size = owner_allocation_within_risk_limits()
    place_together(buy  best.long_leg  at size,
                   sell best.short_leg at size)              # both or neither

for each open hedge:
    gap = short.rate_per_hour - long.rate_per_hour
    if gap <= 0                    : close_both("gap closed or reversed")
    if notional drift beyond limit : close_both("legs out of balance")
    if hedge venue degraded        : close_both("hedge venue unreliable")
    if held >= about 7 days        : close_both("time limit")
```
