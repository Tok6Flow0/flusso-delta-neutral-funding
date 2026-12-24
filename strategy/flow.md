# Delta Neutral Funding order flow

The [research check](research.md) runs on shortlisted markets. Use available news to find changes, resolve material conflicts against primary evidence and price the order from fresh books. An empty feed leaves coverage unknown.

The [machine-readable flow](../flow.json) includes the market feeds and account inputs. Both legs use the smaller matched exposure after rounding to venue lots.

Auto keeps 10% free on each selected venue and applies the account’s tighter caps. Select exactly one exchange per leg. The two legs must use different exchanges.

```mermaid
flowchart TD
    n0["Reconcile before entry"]
    n1{"Fresh prices and funding?"}
    n2["Normalize and check funding"]
    n3["Match the same underlying"]
    n4{"A hedge venue qualifies?"}
    n5{"Net annualized carry at least 25%?"}
    n6["Match funded legs at up to 5% each"]
    n7{"Do both legs fit?"}
    n8{"Which venue earns funding?"}
    n9["Earning limit on Gate"]
    n10["Earning limit on Bybit"]
    n11["Earning limit on Crypto.com"]
    n12["Earning limit on Kraken"]
    n13["Earning limit on KuCoin"]
    n14["Earning limit on OKX"]
    n15["Verify earning leg receipt"]
    n16{"Which other venue hedges?"}
    n17["Hedge limit on Gate"]
    n18["Hedge limit on Bybit"]
    n19["Hedge limit on Crypto.com"]
    n20["Hedge limit on Kraken"]
    n21["Hedge limit on KuCoin"]
    n22["Hedge limit on OKX"]
    n23["Verify hedge leg receipt"]
    n24{"Both fills balanced?"}
    n25["Collect funding each payout"]
    n26{"Keep the pair open?"}
    n27["Cancel residuals and reduce exposure"]
    n28["Record orders, fills and remaining exposure"]
    n29["Record the failed check"]
    n0 --> n1
    n1 -->|yes| n2
    n2 --> n3
    n3 --> n4
    n4 -->|yes| n5
    n5 -->|yes| n6
    n6 --> n7
    n7 -->|yes| n8
    n8 -->|gate| n9
    n8 -->|bybit| n10
    n8 -->|cryptocom| n11
    n8 -->|kraken| n12
    n8 -->|kucoin| n13
    n8 -->|okx| n14
    n9 --> n15
    n10 --> n15
    n11 --> n15
    n12 --> n15
    n13 --> n15
    n14 --> n15
    n7 -->|yes| n16
    n16 -->|gate| n17
    n16 -->|bybit| n18
    n16 -->|cryptocom| n19
    n16 -->|kraken| n20
    n16 -->|kucoin| n21
    n16 -->|okx| n22
    n17 --> n23
    n18 --> n23
    n19 --> n23
    n20 --> n23
    n21 --> n23
    n22 --> n23
    n15 --> n24
    n23 --> n24
    n24 -->|yes| n25
    n26 -->|next run| n25
    n25 --> n26
    n24 -->|mismatch| n27
    n26 -->|no| n27
    n27 --> n28
    n1 -->|stale| n29
    n4 -->|no hedge| n29
    n5 -->|costs win| n29
    n7 -->|rejected| n29
```

See the [order procedure](../STRATEGY.md) for hold receipts, cancellation and recovery.
