# StockRocketData GitHub Account Setup

## Public profile fields

| Field | Recommended value |
| --- | --- |
| Profile name | `StockRocket Data` |
| Bio | `Global market data API: stocks, crypto, FX and futures intelligence. REST + WebSocket. https://stock.opencode.fit` |
| Company | `StockRocket Data` |
| Location | `Global` or leave blank |
| Website | `https://stock.opencode.fit` |
| Social link | `https://t.me/stockRocketData` |
| Profile avatar | Upload `https://stock.opencode.fit/favicon-512.png` |

## Profile README repository

1. Create a public repository named exactly `StockRocketData/StockRocketData`.
2. Make it public and initialize it with any placeholder README.
3. Replace the root `README.md` with `README.md` from this folder.
4. Pin the repository on the profile.

GitHub displays the root README from this special repository on the profile page.

## Demo repository

Create a public repository named `StockRocketData/stockrocket-api-demos`, then upload the contents of the `stockrocket-api-demos` folder as the repository root.

Recommended repository settings:

| Setting | Value |
| --- | --- |
| Description | `Java, Node.js, Python and Go examples for the StockRocket REST and WebSocket market data API.` |
| Website | `https://stock.opencode.fit` |
| Topics | `market-data`, `stock-api`, `crypto-api`, `websocket`, `rest-api`, `java`, `nodejs`, `python`, `golang` |

## Pinned repositories

Pin these repositories after publishing:

1. `StockRocketData/StockRocketData` - profile overview.
2. `StockRocketData/stockrocket-api-demos` - language integration examples.

## Publication commands

After installing GitHub CLI and signing in as `StockRocketData`:

```bash
gh auth login
gh api --method PATCH user \
  -f name='StockRocket Data' \
  -f bio='Global market data API: stocks, crypto, FX and futures intelligence. REST + WebSocket. https://stock.opencode.fit' \
  -f company='StockRocket Data' \
  -f location='Global' \
  -f blog='https://stock.opencode.fit'
```

Create and push the two repositories from their local folders with `gh repo create`, or create them in the GitHub web UI and upload the prepared files.
