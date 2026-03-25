# GMGN OpenAPI

English | [简体中文](Home-Chinese)

GMGN OpenAPI provides programmatic access to on-chain token data, market analytics, wallet intelligence, and trading execution across multiple blockchains (Solana, BSC, Base). With these APIs you can query real-time token prices, K-line data, security risk indicators, top trader/holder rankings, wallet holdings and transaction history, as well as submit and track on-chain swap orders — all through a unified authenticated interface.

---

## Documentation

| Page | Description |
| --- | --- |
| [Overview](API) | Response envelope format, endpoint categories, authentication summary, rate limiting rules, and full error code reference |
| [Authentication](API-Auth) | Standard auth vs. critical auth modes, required headers and query parameters, signature message format and signing algorithms |
| [Token](API-Token) | Query token basic info (price, supply, holders, social links, risk scores), main pool details, and security information (honeypot, taxes, lock status) |
| [Market Data](API-Market) | Trending tokens with filter/sort options, K-line (OHLCV) candlestick data, top traders and top holders for a token|
| [Trade](API-Trade) | Submit a swap transaction, get a swap quote without executing, and query order status; covers per-chain fee fields, slippage options, and MEV protection |
| [User & Wallet](API-User) | List bound wallets and balances, query all token holdings with PnL stats, retrieve transaction activity history, wallet performance statistics, and single token balance |
| [Trenches](API-Trenches) | Query new tokens in the trenches (New created, Almost bonded, Migrated) |
