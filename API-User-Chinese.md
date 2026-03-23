[← 返回首页](Home-Chinese)

# 用户接口

需要 API Key 鉴权（普通鉴权）。鉴权规范见 [docs/auth.md](API-Auth-Chinese)。

> **所有接口均需携带以下 Query 参数用于鉴权：**
> - `timestamp`（必填）：Unix 秒级时间戳，有效窗口 ±5 秒
> - `client_id`（必填）：调用方生成的 UUID，7 秒内防重放

---

### GET /v1/user/info

查询当前 API Key 绑定的钱包列表及主要货币余额（native token + 稳定币）。

> 无额外业务参数。

**响应：** 标准信封，`data.wallets` 为钱包数组。

**WalletEntry 字段**

| 字段         | 类型       | 说明                                         |
| ---------- | -------- | ------------------------------------------ |
| `chain`    | string   | 链名称（sol / bsc / base 等）                    |
| `address`  | string   | 钱包地址                                       |
| `balances` | object[] | 主要货币余额列表，见下方 **TokenBalance 字段**           |

**TokenBalance 字段**

| 字段              | 类型     | 说明          |
| --------------- | ------ | ----------- |
| `symbol`        | string | Token 符号    |
| `token_address` | string | Token 合约地址  |
| `balance`       | string | 余额（原生单位）    |
| `usd_value`     | string | 余额 USD 估值   |

```json
{
  "code": 0,
  "data": {
    "wallets": [
      {
        "chain": "sol",
        "address": "7vfCXTUXx5WJV5JADk17DUJ4ksgau7utNKj4b963voxs",
        "balances": [
          {"symbol": "SOL",  "token_address": "So11111111111111111111111111111111111111112", "balance": "1.5", "usd_value": "150.0"},
          {"symbol": "USDC", "token_address": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v", "balance": "100.0", "usd_value": "100.0"}
        ]
      },
      {
        "chain": "bsc",
        "address": "0xabc...",
        "balances": [
          {"symbol": "BNB",  "token_address": "0x0000000000000000000000000000000000000000", "balance": "0.5", "usd_value": "300.0"},
          {"symbol": "USDT", "token_address": "0x55d398326f99059ff775485246999027b3197955", "balance": "50.0", "usd_value": "50.0"}
        ]
      }
    ]
  }
}
```

**特殊情况：**

- API Key 未绑定任何钱包时，`wallets` 为空数组 `[]`
- 只绑定了部分链时，仅返回已绑定链的信息
- 余额查询失败（下游不可用）时，对应 wallet 的 `balances` 为 `[]`，不影响整体返回

---

### GET /v1/user/wallet_holdings

查询钱包所有 Token 持仓详情（含 PnL 统计）。

| 参数              | 必填 | 说明                                                                                                                    |
| --------------- | -- | ----------------------------------------------------------------------------------------------------------------------- |
| `chain`         | 是  | sol / bsc / base 等                                                                                                     |
| `wallet_address`| 是  | 钱包地址                                                                                                                  |
| `order_by`      | 否  | 排序字段：`last_active_timestamp`（默认）/ `realized_profit` / `unrealized_profit` / `total_profit` / `usd_value` / `history_bought_cost` / `history_sold_income` |
| `direction`     | 否  | `desc`（默认）/ `asc`                                                                                                     |
| `limit`         | 否  | 分页大小（最大 50）                                                                                                           |
| `cursor`        | 否  | 分页游标（字符串，由上一次响应的 `next` 字段提供）                                                                                        |
| `hide_abnormal` | 否  | 隐藏小池子/貔貅（默认 `false`）                                                                                                  |
| `hide_closed`   | 否  | 隐藏已清仓（默认 `true`）                                                                                                      |
| `hide_airdrop`  | 否  | 隐藏未购买（空投）（默认 `true`）                                                                                                  |

**响应：** 标准信封，`data.list` 为持仓数组。

**WalletHoldingItem 字段**

持仓统计：

| 字段                         | 类型      | 说明                   |
| -------------------------- | ------- | -------------------- |
| `balance`                  | string  | 当前持仓数量               |
| `usd_value`                | string  | 当前持仓 USD 价值          |
| `realized_profit`          | string  | 已实现盈亏（USD）           |
| `realized_profit_pnl`      | string? | 已实现 PnL 百分比          |
| `unrealized_profit`        | string  | 未实现盈亏（USD）           |
| `unrealized_profit_pnl`    | string? | 未实现 PnL 百分比          |
| `total_profit`             | string  | 总盈亏（USD）             |
| `total_profit_pnl`         | string  | 总 PnL 百分比            |
| `start_holding_at`         | int64   | 首次买入时间（Unix 秒）       |
| `end_holding_at`           | int64   | 清仓时间（Unix 秒，0=持仓中）   |
| `last_active_timestamp`    | int64   | 最近活跃时间（Unix 秒）       |
| `wallet_token_tags`        | string[]| 持仓标签                 |

历史交易汇总：

| 字段                            | 类型     | 说明           |
| ----------------------------- | ------ | ------------ |
| `history_bought_amount`       | string | 历史买入总量       |
| `history_bought_cost`         | string | 历史买入总成本（USD） |
| `history_bought_fee`          | string | 历史买入手续费      |
| `history_sold_amount`         | string | 历史卖出总量       |
| `history_sold_income`         | string | 历史卖出总收入（USD） |
| `history_sold_fee`            | string | 历史卖出手续费      |
| `history_transfer_in_amount`  | string | 历史转入总量       |
| `history_transfer_in_cost`    | string | 历史转入成本估算     |
| `history_transfer_out_amount` | string | 历史转出总量       |
| `history_transfer_out_income` | string | 历史转出收入估算     |
| `history_transfer_out_fee`    | string | 历史转出手续费      |
| `history_total_buys`          | int    | 历史买入笔数       |
| `history_total_sells`         | int    | 历史卖出笔数       |
| `history_total_transfer_ins`  | int    | 历史转入笔数       |
| `history_total_transfer_outs` | int    | 历史转出笔数       |

Token 信息（嵌套 `token` 对象）：

| 字段                   | 类型     | 说明              |
| -------------------- | ------ | --------------- |
| `token_address`      | string | Token 合约地址      |
| `symbol`             | string | 符号              |
| `name`               | string | 名称              |
| `decimals`           | int    | 精度              |
| `logo`               | string | Logo URL        |
| `price`              | string | 当前价格（USD）       |
| `liquidity`          | string | 流动性（USD）        |
| `total_supply`       | string | 总供应量            |
| `is_show_alert`      | bool   | 是否触发风险提醒        |
| `is_honeypot`        | bool?  | 是否蜜罐            |
| `launchpad`          | string | 发行平台（如 `pump`） |
| `open_timestamp`     | int64  | 首次开盘时间（Unix 秒） |
| `creation_timestamp` | int64  | 创建时间（Unix 秒）   |

---

### GET /v1/user/wallet_activity

查询钱包活动记录。

| 参数              | 必填 | 说明                                   |
| --------------- | -- | ------------------------------------ |
| `chain`         | 是  | sol / bsc / base 等                   |
| `wallet_address`| 是  | 钱包地址                                 |
| `token_address` | 否  | 过滤指定 Token 合约地址                      |
| `limit`         | 否  | 分页大小                                 |
| `cursor`        | 否  | 分页游标（字符串，由上一次响应的 `next` 字段提供）        |
| `type`          | 否  | 活动类型过滤，可多次传递（如 `type=buy&type=sell`） |

**响应：** 标准信封，`data.activities` 为活动数组。

**WalletActivity 字段**

| 字段                 | 类型     | 说明                                  |
| ------------------ | ------ | ----------------------------------- |
| `wallet`           | string | 钱包地址                                |
| `chain`            | string | 链名称                                 |
| `tx_hash`          | string | 交易哈希                                |
| `timestamp`        | int64  | 交易时间（Unix 秒）                        |
| `event_type`       | string | 活动类型，如 `buy` / `sell` / `transfer`  |
| `token_amount`     | string | Token 数量                            |
| `quote_amount`     | string | 报价 Token 数量                         |
| `cost_usd`         | string | 花费 USD（卖出时为收入）                      |
| `buy_cost_usd`     | string?| 买入成本 USD（仅买入时）                      |
| `price_usd`        | string | 成交价格（USD）                           |
| `price`            | string | 成交价格（原生报价）                          |
| `is_open_or_close` | int    | 开仓/平仓标记：1=开，-1=平，0=加减仓             |
| `quote_address`    | string | 报价 Token 合约地址                       |
| `from_address`     | string | 转出地址                                |
| `to_address`       | string | 转入地址                                |
| `gas_native`       | string | Gas 费（原生代币）                         |
| `gas_usd`          | string | Gas 费（USD）                          |
| `dex_native`       | string | DEX 手续费（原生代币）                       |
| `dex_usd`          | string | DEX 手续费（USD）                        |
| `priority_fee`     | string | 优先费（SOL）                            |
| `tip_fee`          | string | Tip 费                               |
| `launchpad`        | string | 发行平台（如 `pump`）                      |
| `token`            | object | Token 信息，含 `address` / `symbol` / `logo` / `total_supply` |
| `quote_token`      | object | 报价 Token 信息，含 `token_address` / `name` / `symbol` / `decimals` / `logo` |

---

### GET /v1/user/wallet_stats

查询钱包统计数据。

| 参数              | 必填 | 说明                  |
| --------------- | -- | ------------------- |
| `chain`         | 是  | sol / bsc / base 等  |
| `wallet_address`| 是  | 钱包地址                |
| `period`        | 是  | 统计周期，如 `7d` / `30d` |

**响应：** 标准信封，`data` 为 `WalletStatItem`。

| 字段                   | 类型     | 说明             |
| -------------------- | ------ | -------------- |
| `wallet_address`     | string | 钱包地址           |
| `native_balance`     | string | 原生代币余额         |
| `realized_profit`    | string | 已实现盈亏（USD）     |
| `realized_profit_pnl`| string | 已实现 PnL 百分比    |
| `buy`                | int    | 买入笔数           |
| `sell`               | int    | 卖出笔数           |
| `bought_cost`        | string | 总买入成本（USD）     |
| `bought_fee`         | string | 总买入手续费         |
| `sold_income`        | string | 总卖出收入（USD）     |
| `sold_fee`           | string | 总卖出手续费         |
| `total_cost`         | string | 净总成本（USD）      |
| `last_timestamp`     | int64  | 最近交易时间（Unix 秒） |
| `pnl_stat`           | object | PnL 分布统计，见下方 **PnlStat 字段** |

**PnlStat 字段**

| 字段                   | 类型      | 说明                   |
| -------------------- | ------- | -------------------- |
| `token_num`          | int     | 有交易的代币数量             |
| `winrate`            | float64 | 胜率（0~1）              |
| `pnl_lt_nd5_num`     | int     | PnL < -50% 的代币数量     |
| `pnl_nd5_0x_num`     | int     | -50% ≤ PnL < 0 的代币数量 |
| `pnl_0x_2x_num`      | int     | 0 ≤ PnL < 2x 的代币数量   |
| `pnl_2x_5x_num`      | int     | 2x ≤ PnL < 5x 的代币数量  |
| `pnl_gt_5x_num`      | int     | PnL ≥ 5x 的代币数量       |
| `avg_holding_period` | float64 | 平均持仓时长（秒）            |

---

### GET /v1/user/wallet_token_balance

查询钱包的单个 Token 余额。

| 参数              | 必填 | 说明                 |
| --------------- | -- | ------------------- |
| `chain`         | 是  | sol / bsc / base 等 |
| `wallet_address`| 是  | 钱包地址               |
| `token_address` | 是  | Token 合约地址         |

**响应：** 标准信封，`data` 为 `WalletTokenBalanceItem`。

| 字段              | 类型     | 说明              |
| --------------- | ------ | --------------- |
| `wallet_address`| string | 钱包地址            |
| `token_address` | string | Token 合约地址      |
| `balance`       | string | 余额（最小单位整数字符串）   |
| `decimal`       | number | Token 精度（小数位数）  |
| `height`        | number | 记录所在区块高度        |
| `tx_index`      | number | 区块内交易索引         |
