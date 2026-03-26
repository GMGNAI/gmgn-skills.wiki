[← 返回首页](Home-Chinese)

# 市场数据接口

需要 API Key 鉴权（普通鉴权）。鉴权规范见 [docs/auth.md](API-Auth-Chinese)。

> **所有接口均需携带以下 Query 参数用于鉴权：**
> - `timestamp`（必填）：Unix 秒级时间戳，有效窗口 ±5 秒
> - `client_id`（必填）：调用方生成的 UUID，7 秒内防重放

---

### GET /v1/market/token_kline

查询 Token K 线数据。

| 参数           | 必填 | 说明                                                   |
| ------------ | -- | ---------------------------------------------------- |
| `chain`      | 是  | sol / bsc / base                                     |
| `address`    | 是  | Token 合约地址                                           |
| `resolution` | 是  | 粒度：`1m` / `5m` / `15m` / `1h` / `4h` / `1d`         |
| `from`       | 否  | 开始时间（Unix 毫秒），可选；建议与 `to` 同时传入以精确控制范围，否则由服务端决定返回窗口 |
| `to`         | 否  | 结束时间（Unix 毫秒），可选；同上                                  |

**响应：** 标准信封，`data.list` 为 K 线数组，每个元素为一根蜡烛。

| 字段       | 类型     | 说明                    |
| -------- | ------ | --------------------- |
| `time`   | number | K 线开始时间（Unix 秒）       |
| `open`   | string | 开盘价（USD）              |
| `high`   | string | 最高价（USD）              |
| `low`    | string | 最低价（USD）              |
| `close`  | string | 收盘价（USD）              |
| `volume` | string | 成交额（USD）         |
| `amount` | string | 成交量（Token 数量）              |
| `source` | string | 数据来源池类型，固定为 `"tpool"` |

```json
{
  "code": 0,
  "message": "",
  "reason": "",
  "data": {
    "list": [
      {
        "time": 1700000000,
        "open": "0.001234",
        "high": "0.001500",
        "low": "0.001100",
        "close": "0.001350",
        "volume": "1234567.89",
        "amount": "1523.45",
        "source": "tpool"
      }
    ]
  }
}
```

---

### GET /v1/market/token_top_traders

查询 Token Top 交易者。

| 参数          | 必填 | 默认值                  | 说明                                                                                              |
| ----------- | -- | -------------------- | ----------------------------------------------------------------------------------------------- |
| `chain`     | 是  | —                    | sol / bsc / base                                                                                |
| `address`   | 是  | —                    | Token 合约地址                                                                                      |
| `limit`     | 否  | `20`                 | 返回条数，范围 1~100，超出范围自动截断                                                                          |
| `order_by`   | 否  | `amount_percentage`  | 排序字段：`amount_percentage` / `profit` / `unrealized_profit` / `buy_volume_cur` / `sell_volume_cur` |
| `direction` | 否  | `desc`               | 排序方向：`asc` / `desc`                                                                             |
| `tag`       | 否  | `renowned`           | 过滤钱包标签：`renowned` / `smart_degen`                                                               |

**响应：** 标准信封，`data.list` 为交易者数组。

**身份与标签**

| 字段                | 类型            | 说明                                |
| ----------------- | ------------- | --------------------------------- |
| `address`         | string        | 钱包地址                              |
| `account_address` | string        | 账户地址（Solana 区分 token account）     |
| `addr_type`       | number        | 地址类型：0=普通，1=DEX，2=CEX            |
| `name`            | string\|null  | 钱包昵称                              |
| `avatar`          | string\|null  | 头像 URL                            |
| `twitter_username`| string\|null  | Twitter 用户名                       |
| `twitter_name`    | string\|null  | Twitter 显示名                       |
| `wallet_tag_v2`   | string        | 钱包标签，如 `smart_degen`、`renowned`  |
| `tags`            | string[]      | 标签列表                              |
| `maker_token_tags`| string[]      | 做市相关标签                            |
| `is_new`          | bool          | 是否新钱包                             |
| `is_suspicious`   | bool          | 是否可疑地址                            |
| `is_on_curve`     | bool          | 是否链上活跃（Solana bonding curve）      |
| `transfer_in`     | bool          | 是否存在转入记录                          |

**持仓**

| 字段                   | 类型     | 说明                  |
| -------------------- | ------ | ------------------- |
| `balance`            | number | 当前持仓量（Token 数量）     |
| `amount_cur`         | number | 当前持仓量（同 balance）    |
| `usd_value`          | number | 当前持仓 USD 价值         |
| `amount_percentage`  | number | 持仓占总供应量百分比          |
| `native_balance`     | string | 原生代币余额（SOL/BNB 等）   |

**交易统计（当前周期）**

| 字段                 | 类型     | 说明            |
| ------------------ | ------ | ------------- |
| `buy_tx_count_cur` | number | 买入交易笔数        |
| `sell_tx_count_cur`| number | 卖出交易笔数        |
| `buy_volume_cur`   | number | 买入成交额（USD）   |
| `sell_volume_cur`  | number | 卖出成交额（USD）   |
| `buy_amount_cur`   | number | 买入数量（Token）  |
| `sell_amount_cur`  | number | 卖出数量（Token）  |
| `netflow_usd`      | number | 净流入额（USD）    |
| `netflow_amount`   | number | 净流入量（Token）  |

**盈亏**

| 字段                  | 类型            | 说明              |
| ------------------- | ------------- | --------------- |
| `profit`            | number        | 总盈亏（USD）        |
| `realized_profit`   | number        | 已实现盈亏（USD）      |
| `unrealized_profit` | number        | 未实现盈亏（USD）      |
| `realized_pnl`      | number\|null  | 已实现 PnL 百分比    |
| `unrealized_pnl`    | number\|null  | 未实现 PnL 百分比    |
| `profit_change`     | number\|null  | 盈亏变化率           |
| `total_cost`        | number        | 总成本（USD）        |
| `avg_cost`          | number\|null  | 平均买入成本（USD/Token） |
| `avg_sold`          | number\|null  | 平均卖出价格（USD/Token） |

**时间**

| 字段                     | 类型            | 说明                   |
| ---------------------- | ------------- | -------------------- |
| `start_holding_at`     | number\|null  | 首次买入时间（Unix 秒）       |
| `end_holding_at`       | number\|null  | 清仓时间（Unix 秒，持仓中为 null） |
| `last_active_timestamp`| number        | 最近活跃时间（Unix 秒）       |
| `created_at`           | number        | 钱包首次出现时间（Unix 秒）     |

**转账记录**（嵌套对象，仅在有关联转账时返回）

| 字段                  | 类型     | 说明               |
| ------------------- | ------ | ---------------- |
| `token_transfer`    | object | 最近一次转账记录（结构见下）   |
| `token_transfer_in` | object | 最近一次转入记录         |
| `token_transfer_out`| object | 最近一次转出记录         |
| `native_transfer`   | object | 原生代币转账记录（结构由上游定义） |

`token_transfer` / `token_transfer_in` / `token_transfer_out` 子字段：

| 字段          | 类型            | 说明                        |
| ----------- | ------------- | ------------------------- |
| `address`   | string        | 对手方地址                     |
| `name`      | string\|null  | 对手方名称                     |
| `timestamp` | number        | 交易时间（Unix 秒）              |
| `tx_hash`   | string        | 交易哈希                      |
| `type`      | string        | 转账方向：`transfer_in` / `transfer_out` |

```json
{
  "code": 0,
  "message": "",
  "reason": "",
  "data": {
    "list": [
      {
        "address": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
        "account_address": "ATokenAcc...",
        "addr_type": 0,
        "wallet_tag_v2": "smart_degen",
        "tags": ["smart_degen"],
        "balance": 1234567.89,
        "usd_value": 1523.45,
        "amount_percentage": 0.012,
        "buy_tx_count_cur": 3,
        "sell_tx_count_cur": 1,
        "buy_volume_cur": 2000.0,
        "sell_volume_cur": 500.0,
        "profit": 320.5,
        "realized_profit": 100.0,
        "unrealized_profit": 220.5,
        "realized_pnl": 0.15,
        "unrealized_pnl": 0.22,
        "avg_cost": 0.00123,
        "avg_sold": 0.00145,
        "start_holding_at": 1700000000,
        "end_holding_at": null,
        "last_active_timestamp": 1700100000,
        "created_at": 1690000000,
        "is_new": false,
        "is_suspicious": false
      }
    ]
  }
}
```

---

### GET /v1/market/token_top_holders

查询 Token Top 持有者。

| 参数          | 必填 | 默认值                  | 说明                                                                                              |
| ----------- | -- | -------------------- | ----------------------------------------------------------------------------------------------- |
| `chain`     | 是  | —                    | sol / bsc / base                                                                                |
| `address`   | 是  | —                    | Token 合约地址                                                                                      |
| `limit`     | 否  | `20`                 | 返回条数，范围 1~100，超出范围自动截断                                                                          |
| `order_by`   | 否  | `amount_percentage`  | 排序字段：`amount_percentage` / `profit` / `unrealized_profit` / `buy_volume_cur` / `sell_volume_cur` |
| `direction` | 否  | `desc`               | 排序方向：`asc` / `desc`                                                                             |
| `tag`       | 否  | `renowned`           | 过滤钱包标签：`renowned` / `smart_degen`                                                               |

**响应：** 字段结构与 `token_top_traders` 完全相同，`data.list` 为持有者数组，每个元素结构见上方 TopTrader 字段说明。

---

### GET /v1/market/rank

查询 Swap Rank（热门代币排行）。

| 参数          | 必填 | 默认值                                               | 说明                                                                                   |
| ----------- | -- | ------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `chain`     | 是  | —                                                 | `sol` / `bsc` / `base`                                                               |
| `interval`  | 否  | `1h`                                              | 统计时间窗口：`1m` / `5m` / `1h` / `3h` / `24h`；缺省时默认 `1h`                                        |
| `limit`     | 否  | `10`                                              | 返回条数，范围 1~100                                                                        |
| `order_by`  | 否  | `default`                                         | 排序字段，可选值见下方                                                                          |
| `direction` | 否  | `desc`                                            | 排序方向：`asc` / `desc`                                                                  |
| `filters`   | 否  | sol: `renounced,frozen`；bsc/base: `not_honeypot,verified,renounced` | 过滤标签，可多次传递（如 `?filters=has_social&filters=renounced`），可选值见下方 |
| `platforms` | 否  | 见下方链默认值                                           | 发行平台过滤，可多次传递（如 `?platforms=Pump.fun&platforms=moonshot`）                             |

**platforms 链默认值：**

| 链          | 默认平台                                                                                                                  |
| ---------- | --------------------------------------------------------------------------------------------------------------------- |
| `sol`      | `Pump.fun` / `pump_mayhem` / `pump_mayhem_agent` / `pump_agent` / `letsbonk` / `bonkers` / `bags` / `memoo`          |
| `bsc/base` | `fourmeme` / `fourmeme_agent` / `bn_fourmeme` / `flap` / `clanker` / `lunafun` / `bankr` / `flaunch` / `Zora` / `zora_creator` / `baseapp` / `basememe` / `Virtuals_v2` |

**order_by 可选值：**

| 可选值                          | 说明               |
| ----------------------------- | ---------------- |
| `default`                     | 默认综合排序           |
| `swaps`                       | 交易笔数             |
| `volume`                      | 成交量              |
| `liquidity` / `marketcap`     | 流动性 / 市值         |
| `holder_count`                | 持有人数量            |
| `price`                       | 当前价格             |
| `change1m` / `change5m` / `change1h` | 1m / 5m / 1h 涨跌幅 |
| `creation_timestamp`          | 创建时间             |
| `history_highest_market_cap`  | 历史最高市值           |
| `smart_degen_count` / `renowned_count` | Smart Degen / Renowned 持有人数 |
| `gas_fee`                     | Gas 费用           |

**filters 可选值：**

| 分类      | 可选值（sol）                                                                              | 可选值（bsc / base）                                                                          |
| ------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 社区与认证   | `has_social` / `not_social_dup` / `not_image_dup` / `dexscr_update_link`             | `has_social` / `not_social_dup` / `not_image_dup` / `dexscr_update_link` / `verified`   |
| 风险过滤    | `not_wash_trading`                                                                    | `not_honeypot` / `not_wash_trading`                                                      |
| 代币经济学   | `renounced` / `frozen` / `burn` / `token_burnt`                                      | `renounced` / `locked` / `token_burnt`                                                   |
| 创建者行为   | `creator_add_liquidity` / `creator_remove_liquidity` / `creator_sell` / `creator_buy` | `creator_add_liquidity` / `creator_remove_liquidity` / `creator_sell` / `creator_buy`   |
| 市场来源    | `is_internal_market` / `is_out_market`                                                | `is_internal_market` / `is_out_market`                                                   |

**响应：** 标准信封，`data.rank` 为代币数组。

**基础信息**

| 字段                   | 类型     | 说明                     |
| -------------------- | ------ | ---------------------- |
| `id`                 | number | 内部 ID                  |
| `address`            | string | Token 合约地址             |
| `chain`              | string | 所在链                    |
| `name`               | string | Token 名称               |
| `symbol`             | string | Token 符号               |
| `logo`               | string | Logo URL               |
| `trans_name`         | string | 英文翻译名称                 |
| `trans_symbol`       | string | 英文翻译符号                 |
| `trans_name_zhcn`    | string | 中文翻译名称                 |
| `trans_symbol_zhcn`  | string | 中文翻译符号                 |

**价格与市场**

| 字段                          | 类型     | 说明                    |
| --------------------------- | ------ | --------------------- |
| `price`                     | number | 当前价格（USD）             |
| `price_change_percent`      | number | 统计周期内涨跌幅              |
| `price_change_percent1m`    | number | 1 分钟涨跌幅               |
| `price_change_percent5m`    | number | 5 分钟涨跌幅               |
| `price_change_percent1h`    | number | 1 小时涨跌幅               |
| `volume`                    | number | 成交量（USD，统计周期内）        |
| `liquidity`                 | number | 当前流动性（USD）            |
| `market_cap`                | number | 市值（USD）               |
| `total_supply`              | number | 总供应量                  |
| `initial_liquidity`         | number | 初始流动性（USD）            |
| `history_highest_market_cap`| number | 历史最高市值（USD）           |

**交易**

| 字段              | 类型     | 说明          |
| --------------- | ------ | ----------- |
| `swaps`         | number | 统计周期内总交易笔数  |
| `buys`          | number | 统计周期内买入笔数   |
| `sells`         | number | 统计周期内卖出笔数   |
| `holder_count`  | number | 持有人数量       |
| `top_10_holder_rate` | number | 前 10 持有人占比 |

**池子与发行**

| 字段                     | 类型     | 说明                                        |
| ---------------------- | ------ | ----------------------------------------- |
| `open_timestamp`       | number | 首次开盘时间（Unix 秒）                            |
| `creation_timestamp`   | number | Token 创建时间（Unix 秒）                         |
| `pool_type`            | number | 池子类型（数字编码）                                |
| `pool_type_str`        | string | 池子类型字符串                                   |
| `launchpad`            | string | 发行平台，如 `pump` / `fourmeme`                |
| `launchpad_platform`   | string | 发行平台展示名，如 `Pump.fun` / `fourmeme`         |
| `launchpad_status`     | string | 发行状态：`"0"`=内盘，`"1"`=已迁移至主流 DEX           |
| `exchange`             | string | 所在 DEX 交易所                                |
| `launch_quote_address` | string | 发行时报价代币地址                                 |
| `migrated_pool_exchange`| string | 迁移后的 DEX 交易所                             |

**社区**

| 字段                 | 类型     | 说明                        |
| ------------------ | ------ | ------------------------- |
| `twitter_username` | string | Twitter 用户名或链接            |
| `website`          | string | 官网 URL                    |
| `telegram`         | string | Telegram 链接               |
| `tcid`             | string | Twitter 社区 ID（BSC 专属）     |

**安全与代币经济**

| 字段                       | 类型            | 说明                            |
| ------------------------ | ------------- | ----------------------------- |
| `renounced_mint`         | number\|null  | 铸币权已放弃（Solana）：1=是，0=否，null=不适用 |
| `renounced_freeze_account`| number\|null | 冻结账户权已放弃（Solana）：1=是，0=否，null=不适用 |
| `burn_ratio`             | number        | 销毁比例（0~1）                     |
| `burn_status`            | string        | 销毁状态：`burn` / 空              |
| `dev_token_burn_amount`  | number        | 开发者销毁数量                       |
| `dev_token_burn_ratio`   | number        | 开发者销毁占比                       |
| `is_honeypot`            | number        | 是否貂鼠盘（EVM）：1=是，0=否           |
| `buy_tax`                | string        | 买入税率（EVM）                     |
| `sell_tax`               | string        | 卖出税率（EVM）                     |
| `lock_percent`           | number        | 流动性锁定比例（EVM）                  |
| `is_renounced`           | number        | 合约已放弃所有权（EVM）：1=是，0=否        |
| `is_open_source`         | number        | 是否开源（EVM）：1=是，0=否            |

**创建者**

| 字段                    | 类型     | 说明                                                              |
| --------------------- | ------ | --------------------------------------------------------------- |
| `creator`             | string | 创建者地址                                                           |
| `creator_token_status`| string | 创建者状态：`creator_close` / `creator_hold` / `creator_remove_liquidity` 等 |
| `creator_close`       | bool   | 创建者是否已完全离场                                                      |

**风险指标**

| 字段                       | 类型     | 说明                      |
| ------------------------ | ------ | ----------------------- |
| `is_wash_trading`        | bool   | 是否存在刷量行为                |
| `is_show_alert`          | bool   | 是否触发风险提醒                |
| `bluechip_owner_percentage` | number | 蓝筹持有人占比（0~1）           |
| `smart_degen_count`      | number | Smart Degen 持有人数量       |
| `renowned_count`         | number | Renowned 持有人数量          |
| `sniper_count`           | number | Sniper 数量               |
| `bot_degen_count`        | number | Bot Degen 数量            |
| `bot_degen_rate`         | number | Bot Degen 占比            |
| `rat_trader_amount_rate` | number | 老鼠仓交易占比                 |
| `rug_ratio`              | number | Rug 风险指数                |
| `entrapment_ratio`       | number | 套牢盘比例                   |
| `bundler_rate`           | number | 捆绑交易比例                  |
| `image_dup`              | string | 图片重复标记：`"0"`=无重复        |
| `twitter_dup`            | number | Twitter 重复计数            |
| `telegram_dup`           | number | Telegram 重复计数           |
| `website_dup`            | number | 官网重复计数                  |
| `dev_team_hold_rate`     | number | 开发团队持仓比例                |
| `top70_sniper_hold_rate` | number | Top 70 Sniper 持仓比例      |

**dexscr 相关**

| 字段                      | 类型     | 说明                       |
| ----------------------- | ------ | ------------------------ |
| `dexscr_ad`             | number | dexscreener 广告标记         |
| `dexscr_update_link`    | number | dexscreener 已更新链接：1=是，0=否 |
| `dexscr_trending_bar`   | number | dexscreener trending bar |
| `dexscr_boost_fee`      | number | dexscreener boost 费用     |
| `dexscr_ad_ts`          | number | dexscr_ad 时间戳（Unix 秒）    |
| `dexscr_update_link_ts` | number | dexscr_update_link 时间戳   |
| `dexscr_boost_ts`       | number | dexscr_boost 时间戳         |
| `dexscr_trending_bar_ts`| number | dexscr_trending_bar 时间戳  |

**Twitter 行为**

| 字段                          | 类型     | 说明               |
| --------------------------- | ------ | ---------------- |
| `twitter_change_flag`       | number | Twitter 信息变更标记   |
| `twitter_rename_count`      | number | Twitter 改名次数     |
| `twitter_del_post_token_count`| number | Twitter 删帖数量    |
| `twitter_create_token_count`| number | Twitter 发帖数量     |

**排名与评分**

| 字段              | 类型     | 说明                 |
| --------------- | ------ | ------------------ |
| `rank`          | number | 当前排名               |
| `score`         | number | 综合评分               |
| `hot_level`     | number | 热度等级（0=普通，越高越热）    |
| `cto_flag`      | number | 是否 CTO（社区接管）：1=是，0=否 |
| `is_og`         | bool   | 是否为 OG 代币          |

**其他**

| 字段                    | 类型     | 说明                         |
| --------------------- | ------ | -------------------------- |
| `gas_fee`             | number | 平均 gas 费用（USD）             |
| `square_mentions`     | number | Binance Square 提及次数（BSC 专属） |
| `visiting_count`      | number | GMGN 页面访问量                 |
| `is_token_live`       | bool   | 是否正在直播                     |
| `start_live_timestamp`| number | 直播开始时间（Unix 秒）             |
| `end_live_timestamp`  | number | 直播结束时间（Unix 秒）             |

```json
{
  "code": 0,
  "message": "",
  "reason": "",
  "data": {
    "rank": [
      {
        "id": 179422859,
        "chain": "sol",
        "address": "39YGKkWi8GeSbFri8dTo5nJBiraZ3XJZphsniTMEpump",
        "name": "Gigachad",
        "symbol": "GIGACHAD",
        "logo": "https://gmgn.ai/external-res/ecfc54bc25f77929146a2456727ae9f9_v2.webp",
        "price": 0.00000626841,
        "price_change_percent": 128.192,
        "price_change_percent1m": 0.0000303107,
        "price_change_percent5m": -2.64969,
        "price_change_percent1h": -10.7238,
        "volume": 679018,
        "liquidity": 6736.34,
        "market_cap": 6268.29,
        "total_supply": 999980298,
        "initial_liquidity": 15675.6,
        "history_highest_market_cap": 126661,
        "swaps": 15328,
        "buys": 8887,
        "sells": 6441,
        "holder_count": 239,
        "top_10_holder_rate": 0.2257,
        "open_timestamp": 1773631807,
        "creation_timestamp": 1773631807,
        "pool_type": 0,
        "pool_type_str": "",
        "launchpad": "pump",
        "launchpad_platform": "Pump.fun",
        "launchpad_status": "1",
        "exchange": "pump_amm",
        "twitter_username": "https://grok.com/imagine",
        "website": "https://grok.com/imagine",
        "telegram": "",
        "renounced_mint": 1,
        "renounced_freeze_account": 1,
        "burn_status": "burn",
        "creator": "DwyEawtMyDDVFxgLvaLrDkbQYi8hTb6YWgrpJCKB6UVC",
        "creator_token_status": "creator_close",
        "creator_close": true,
        "is_wash_trading": false,
        "bluechip_owner_percentage": 0,
        "smart_degen_count": 17,
        "renowned_count": 10,
        "sniper_count": 46,
        "rug_ratio": 0.04878048780487805,
        "bundler_rate": 0.0781,
        "entrapment_ratio": 0.052,
        "score": 1.70589,
        "rank": 12,
        "hot_level": 0,
        "cto_flag": 1,
        "gas_fee": 32.52063103531503,
        "visiting_count": 25,
        "trans_name": "",
        "trans_symbol": "",
        "trans_name_zhcn": "巨型查德",
        "trans_symbol_zhcn": "巨型查德",
        "launch_quote_address": "So11111111111111111111111111111111111111112",
        "migrated_pool_exchange": "pump_amm"
      }
    ]
  }
}
```
