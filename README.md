<div align="center">

![StockRocket Data](https://stock.opencode.fit/og-image.png)

# StockRocket Data

**Global market data API for developers, quant research teams and trading terminals.**

[Website](https://stock.opencode.fit) · [API Reference](https://stock.opencode.fit/docs) · [Service Status](https://stock.opencode.fit/health) · [Telegram](https://t.me/stockRocketData)

</div>

## What we build

StockRocket Data provides a unified REST and WebSocket interface for global financial market data. One API key gives developers consistent access to multiple markets without maintaining separate collectors, field mappings and data-cleaning pipelines.

| Data | Coverage |
| --- | --- |
| Global equities | Real-time quotes, indices, OHLCV K-lines and tick trades across 13+ markets |
| Markets | US, Hong Kong, mainland China, India, Japan, UK, Germany, Australia, Canada, South Korea, Singapore, Malaysia and Indonesia |
| Crypto | USDT spot market quotes, K-lines and recent trades |
| Company data | Listed-company profiles, global and India IPO calendars |
| FX, commodities and futures | Market news and extended data-source coverage through the news API |

## Integration

- **REST**: `/api/market/list`, `/api/market/kline`, `/api/market/trades`
- **WebSocket**: `/ws`, `/ws/trades`
- **Authentication**: `X-API-Key` header, or the `key` query parameter for controlled server-side tests
- **K-line intervals**: `1`, `5`, `15`, `30`, `60`, `D`, `W`, `M`
- **Languages**: Java, Node.js, Python and Go examples are available in [stockrocket-api-demos](https://github.com/StockRocketData/stockrocket-api-demos)

## Quick start

```bash
curl --request GET \
  --url 'https://stock.opencode.fit/api/market/list?asset_type=stock&country_id=5&symbols=AAPL' \
  --header 'X-API-Key: YOUR_API_KEY'
```

Request a trial key through [Telegram](https://t.me/stockRocketData), then use the environment variable `STOCKROCKET_API_KEY` in your local or server application.

## Official links

- Website: https://stock.opencode.fit
- API documentation: https://stock.opencode.fit/docs
- OpenAPI schema: https://stock.opencode.fit/openapi.json
- Service status: https://stock.opencode.fit/health
- Contact: https://t.me/stockRocketData

> Market data is provided for research, integration testing and compliant business use. It does not constitute investment advice.
