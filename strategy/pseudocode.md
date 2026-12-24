# Delta Neutral Funding decision loop

This is a trace of [STRATEGY.md](../STRATEGY.md). Apply the run and venue limits before each submission.

```text
reconcile_prior_orders_fills_and_positions()
handle_recovery_and_exits_first()
policy = read_current_policy_and_effective_allocation()
funds = simulated_balances_if_paper_else_getVenueFunds()
if blocked_mode_or_invalid_policy_or_zero_cap(): return exact_reason()

function budget(venues):
    require fresh_complete_funds_and_permissions(venues)
    local = floor_cents(0.90 * net_spendable_once_per_venue(funds, venues))
    A = sum_distinct(local)
    if allocation_assigned: A = min(A, unused_cap_after_exposure_and_orders())
    return A, local

require current_account_limits_and_authorized_route()
reject_stale_or_incomplete_candidates()

for each underlying without open or pending exposure:
    for each distinct tradable venue pair with fresh inputs:
        long, short = sort_by_signed_funding_per_hour(pair)
        gap = short.hourly - long.hourly
        if gap <= 0 or any_earning_leg_flips_24h >= 6: continue
        if thin_volume_and_open_interest_on_either_leg: continue
        leads = optional_news_once_by_asset_and_venue(pair)
        terms = verify_both_contracts_and_clocks(pair, leads)
        if impaired_exit_or_unresolved_change(terms): continue
        next_24h_scheduled_fraction = scheduled_net(terms, prorate_continuous_once,
                                                    exclude_uncertain_credits, include_possible_debits)
        require_fresh_entry_and_exit_depth_after_research(pair)
        A, local = budget(pair.venues)
        N = min(0.05 * A, gross_room / 2, owner_leg_cap, funded_caps(local), depth_caps)
        for size in decreasing_common_lots(N):
            c = max(0.0020, round_trip_fraction(size))
            d = min(24 * gap, next_24h_scheduled_fraction) - c
            if 365 * d < 0.25: continue
            keep(pair, size, d)
            break

if no candidates: return rejection_reasons()
choose highest_net_then_fewest_flips_then_deepest_then_ids()
recheck_costs_depth_and_reserve_both()
if live and missing_hold_receipt(): release_unused_holds_and_stop()
submit_parallel_limits(buy_long, sell_short)
if fills_unbalanced:
    cancel_remaining_confirm_late_fills_and_close_unmatched_reduce_only()
    if smaller_hedge_invalid: unwind_both()
on_each_check_or_payout:
    if gap <= 0 or excess_drift or degraded or risk_exit or age >= 7 days:
        close_both_reduce_only_and_verify_flat()

record_confirmed_quantities_costs_and_remaining_exposure()
```

Use one idempotency key per request, including one for a whole batch. Apply owner caps when set. Exclude a candidate with invalid funds and continue ranking others. On timeout, reconcile before retrying. Cancel unfilled entry quantities by 30 seconds, sooner if conditions fail, and check late fills before releasing funds.
