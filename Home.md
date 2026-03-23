# GMGN OpenAPI

English | [简体中文](Home-Chinese)

GMGN OpenAPI provides programmatic access to on-chain token data, market analytics, wallet intelligence, and trading execution across multiple blockchains (Solana, BSC, Base). With these APIs you can query real-time token prices, K-line data, security risk indicators, top trader/holder rankings, wallet holdings and transaction history, as well as submit and track on-chain swap orders — all through a unified authenticated interface.

---

## Documentation

| Page | Description |
| --- | --- |
| [API](API) | Overview: response envelope format, endpoint categories, authentication summary, rate limiting rules, and full error code reference |
| [API-Auth](API-Auth) | Authentication specification: standard auth vs. critical auth modes, required headers and query parameters, signature message format and signing algorithms |
| [API-Token](API-Token) | Token endpoints: query token basic info (price, supply, holders, social links, risk scores), main pool details, and security information (honeypot, taxes, lock status) |
| [API-Market](API-Market) | Market data endpoints: K-line (OHLCV) candlestick data, top traders and top holders for a token, and trending token swap rankings with filter/sort options |
| [API-Trade](API-Trade) | Trade endpoints: submit a swap transaction, get a swap quote without executing, and query order status; covers per-chain fee fields, slippage options, and MEV protection |
| [API-User](API-User) | User wallet endpoints: list bound wallets and balances, query all token holdings with PnL stats, retrieve transaction activity history, wallet performance statistics, and single token balance |
