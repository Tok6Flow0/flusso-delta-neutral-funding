# Delta Neutral Funding: the rules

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

These rules summarize [`STRATEGY.md`](../STRATEGY.md). Where the two differ, the prompt is the authority.
