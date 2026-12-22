# Delta Neutral Funding: decision flow

```mermaid
flowchart TD
    A[Read funding on every venue] --> B{Fresh and complete?}
    B -- No --> Z[Skip the market]
    B -- Yes --> C[Convert to per-hour rates]
    C --> D[Pair lowest rate with highest rate]
    D --> E{Earning leg flipped<br/>fewer than 6 times in 24h?}
    E -- No --> Z
    E -- Yes --> F{Net of 0.20% costs,<br/>one day annualises to 25%?}
    F -- No --> Z
    F -- Yes --> G{Both books deep enough?}
    G -- No --> Z
    G -- Yes --> H[Buy the low-rate venue<br/>Sell the high-rate venue<br/>Equal notional, one group]
    H --> I{Both legs filled?}
    I -- No --> J[Close the filled leg and report]
    I -- Yes --> K[Collect funding]
    K --> L{Gap reversed, legs unbalanced,<br/>venue degraded, or 7 days held?}
    L -- No --> K
    L -- Yes --> M[Close both legs together]
```
