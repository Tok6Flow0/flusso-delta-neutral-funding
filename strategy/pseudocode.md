# Delta Neutral Funding decision loop

This is a trace of [STRATEGY.md](../STRATEGY.md). Apply the run and venue limits before each submission.

```text
reconcile_prior_orders_fills_and_positions()
handle_recovery_and_exits_first()
A = unused_allocation_after_exposure_and_reservations()
require current_account_limits_and_authorized_route()
reject_stale_or_incomplete_candidates()

for each underlying without open or pending exposure:
    for each distinct tradable venue pair with fresh inputs:
        long, short = sort_by_signed_funding_per_hour(pair)
        gap = short.hourly - long.hourly
        if gap <= 0 or any_earning_leg_flips_24h >= 6: continue
        if thin_volume_and_open_interest_on_either_leg: continue
        N = min(0.05 * A, gross_room / 2, funded_caps, depth_caps)
        for size in decreasing_common_lots(N):
            c = max(0.0020, round_trip_fraction(size))
            d = min(24 * gap, next_24h_scheduled_fraction) - c
            if 365 * d < 0.25: continue
            keep(pair, size, d)
            break

if no candidates: return rejection_reasons()
choose highest_net_then_fewest_flips_then_deepest_then_ids()
recheck_costs_depth_and_reserve_both()
submit_parallel_limits(buy_long, sell_short)
if fills_unbalanced:
    cancel_remaining_confirm_late_fills_and_close_unmatched_reduce_only()
    if smaller_hedge_invalid: unwind_both()
on_each_check_or_payout:
    if gap <= 0 or excess_drift or degraded or risk_exit or age >= 7 days:
        close_both_reduce_only_and_verify_flat()

record_confirmed_quantities_costs_and_remaining_exposure()
```

Every submission uses a stable intent and distinct keys for separate actions. On timeout, reconcile before retrying. Cancel unfilled entry quantities by 30 seconds, sooner if conditions fail, and check late fills before releasing funds.
