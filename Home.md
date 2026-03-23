# GMGN OpenAPI

GMGN OpenAPI provides programmatic access to on-chain token data, market analytics, wallet intelligence, and trading execution across multiple blockchains (Solana, BSC, Base). With these APIs you can query real-time token prices, K-line data, security risk indicators, top trader/holder rankings, wallet holdings and transaction history, as well as submit and track on-chain swap orders — all through a unified authenticated interface.

---

## Documentation

### English

| Page | Description |
| --- | --- |
| [API](API) | Overview: response envelope format, endpoint categories, authentication summary, rate limiting rules, and full error code reference |
| [API-Auth](API-Auth) | Authentication specification: standard auth vs. critical auth modes, required headers and query parameters, signature message format and signing algorithms |
| [API-Token](API-Token) | Token endpoints: query token basic info (price, supply, holders, social links, risk scores), main pool details, and security information (honeypot, taxes, lock status) |
| [API-Market](API-Market) | Market data endpoints: K-line (OHLCV) candlestick data, top traders and top holders for a token, and trending token swap rankings with filter/sort options |
| [API-Trade](API-Trade) | Trade endpoints: submit a swap transaction, get a swap quote without executing, and query order status; covers per-chain fee fields, slippage options, and MEV protection |
| [API-User](API-User) | User wallet endpoints: list bound wallets and balances, query all token holdings with PnL stats, retrieve transaction activity history, wallet performance statistics, and single token balance |

---

### 中文

GMGN OpenAPI 提供对多条区块链（Solana、BSC、Base）上链上 Token 数据、市场分析、钱包情报及交易执行的程序化访问。通过这些接口，您可以查询实时 Token 价格、K 线数据、安全风险指标、Top 交易者/持有人排行、钱包持仓与交易历史，以及提交和追踪链上兑换订单——所有功能均通过统一的鉴权接口提供。

| 页面 | 说明 |
| --- | --- |
| [API-Chinese](API-Chinese) | 概览：响应信封格式、接口分类与鉴权方式说明、限频策略及完整错误码表 |
| [API-Auth-Chinese](API-Auth-Chinese) | 鉴权规范：普通鉴权与关键鉴权的区别、请求头与 Query 参数要求、签名消息格式及签名算法 |
| [API-Token-Chinese](API-Token-Chinese) | Token 接口：查询 Token 基础信息（价格、供应量、持有人、社媒链接、风险评分）、主池子详情、安全信息（蜜罐、税率、锁仓状态） |
| [API-Market-Chinese](API-Market-Chinese) | 市场数据接口：K 线（OHLCV）数据、Token 的 Top 交易者与 Top 持有人查询、热门代币 Swap 排行榜（支持多维过滤与排序） |
| [API-Trade-Chinese](API-Trade-Chinese) | 交易接口：提交兑换交易、获取兑换报价（不提交上链）、查询订单状态；含各链 Fee 字段说明、滑点选项与防 MEV 配置 |
| [API-User-Chinese](API-User-Chinese) | 用户接口：查询绑定钱包列表及余额、钱包全量 Token 持仓与 PnL 统计、交易活动记录、钱包统计数据、单 Token 余额查询 |
