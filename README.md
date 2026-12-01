<div align="center">

![StockRocket Data](https://stock.opencode.fit/og-image.png)

# StockRocket Data | StockData

**StockData 全球市场数据 API ｜ Global Market Data API**

[官网 Website](https://stock.opencode.fit) · [API 文档 Docs](https://stock.opencode.fit/docs) · [服务状态 Status](https://stock.opencode.fit/health) · [Telegram](https://t.me/stockRocketData)

[简体中文](#zh-cn) · [English](#english)

</div>

<a id="zh-cn"></a>

## 简体中文

StockRocket Data（StockData）为开发者、量化研究团队和行情终端提供统一的 REST 与 WebSocket 市场数据接口。通过一套 API Key、字段结构和接入协议，减少多市场数据采集、清洗与字段映射成本。

| 数据能力 | 覆盖范围 |
| --- | --- |
| 全球股票 | 13+ 市场的实时行情、指数、多周期 K 线与逐笔成交 |
| 主要市场 | 美国、中国香港、中国大陆、印度、日本、英国、德国、澳大利亚、加拿大、韩国、新加坡、马来西亚、印度尼西亚 |
| 加密货币 | 主流 USDT 现货交易对行情、K 线与近期成交 |
| 公司与 IPO | 上市公司资料、全球 IPO 与印度 IPO 日历 |
| 外汇、商品与期货 | 通过新闻与扩展数据源提供相关市场资讯 |

### 快速接入

```bash
curl --request GET \
  --url 'https://stock.opencode.fit/api/market/list?asset_type=stock&country_id=5&symbols=AAPL' \
  --header 'X-API-Key: YOUR_API_KEY'
```

接入示例：[Java、Node.js、Python、Go](https://github.com/StockRocketData/stockrocket-api-demos)

StockData 官方入口：[stockdata](https://github.com/StockRocketData/stockdata)

[English](#english)

<a id="english"></a>

## English

StockRocket Data, also presented as StockData, provides a unified REST and WebSocket market data API for developers, quant research teams and trading terminals. One API key and one consistent schema reduce the cost of collecting, cleaning and mapping data across multiple markets.

| Capability | Coverage |
| --- | --- |
| Global equities | Real-time quotes, indices, OHLCV K-lines and tick trades across 13+ markets |
| Major markets | US, Hong Kong, mainland China, India, Japan, UK, Germany, Australia, Canada, South Korea, Singapore, Malaysia and Indonesia |
| Crypto | USDT spot quotes, K-lines and recent trades |
| Companies and IPOs | Listed-company profiles, global IPO and India IPO calendars |
| FX, commodities and futures | Market news and extended data-source coverage |

### Quick start

```bash
curl --request GET \
  --url 'https://stock.opencode.fit/api/market/list?asset_type=stock&country_id=5&symbols=AAPL' \
  --header 'X-API-Key: YOUR_API_KEY'
```

Examples: [Java, Node.js, Python and Go](https://github.com/StockRocketData/stockrocket-api-demos)

Official StockData resource: [stockdata](https://github.com/StockRocketData/stockdata)

[简体中文](#zh-cn)

## Official links

- Website: https://stock.opencode.fit
- API documentation: https://stock.opencode.fit/docs
- OpenAPI schema: https://stock.opencode.fit/openapi.json
- Service status: https://stock.opencode.fit/health
- Contact: https://t.me/stockRocketData

> Market data is provided for research, integration testing and compliant business use. It does not constitute investment advice.
