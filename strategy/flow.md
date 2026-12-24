# Delta Neutral Funding order flow

The [machine-readable flow](../flow.json) includes the data sources, account inputs and venue outputs for the [procedure](../STRATEGY.md).

```mermaid
flowchart TD
    n0["Reconcile before entry"]
    n1{"Fresh prices and funding?"}
    n2["Normalize and check funding"]
    n3["Match the same underlying"]
    n4{"A hedge venue qualifies?"}
    n5{"Net annualized carry at least 25%?"}
    n6["Match up to 5% per leg"]
    n7{"Do both legs fit?"}
    n8["Submit the earning limit order"]
    n9["Submit the opposite limit order"]
    n10{"Both fills balanced?"}
    n11["Collect funding each payout"]
    n12{"Keep the pair open?"}
    n13["Cancel residuals and reduce exposure"]
    n14["Record orders, fills and remaining exposure"]
    n15["Record the failed check"]
    n0 --> n1
    n1 -->|yes| n2
    n1 -->|stale| n15
    n2 --> n3
    n3 --> n4
    n4 -->|yes| n5
    n4 -->|no hedge| n15
    n5 -->|yes| n6
    n5 -->|costs win| n15
    n6 --> n7
    n7 -->|yes| n8
    n7 -->|yes| n9
    n7 -->|rejected| n15
    n8 --> n10
    n9 --> n10
    n10 -->|yes| n11
    n10 -->|mismatch| n13
    n11 --> n12
    n12 -->|next run| n11
    n12 -->|no| n13
    n13 --> n14
```
