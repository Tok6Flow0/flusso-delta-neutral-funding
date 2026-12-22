# Evidence

No trade record has been published for Delta Neutral Funding.

This folder is where one goes. A record is a CSV of trades with a signed statement from Flusso beside it:

| File | What it is |
| --- | --- |
| `trades.csv` | One row per closed trade. |
| `attestation.json` | What Flusso states about the file: the strategy, the window, the number of trades, and the SHA-256 of `trades.csv`. |
| `attestation.sig` | Flusso's signature over `attestation.json`. |

The file formats and the steps to check a signature are in the [publishing guide](https://flusso.stream/how-it-works#community).
