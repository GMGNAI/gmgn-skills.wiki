[← 返回首页](Home-Chinese)

# Token 接口

需要 API Key 鉴权（普通鉴权）。鉴权规范见 [docs/auth.md](API-Auth-Chinese)。

> **所有接口均需携带以下 Query 参数用于鉴权：**
> - `timestamp`（必填）：Unix 秒级时间戳，有效窗口 ±5 秒
> - `client_id`（必填）：调用方生成的 UUID，7 秒内防重放

---

### GET /v1/token/info

查询 Token 基础信息，包含基础资料、价格、社媒链接、风险评估及持有人统计。

| 参数        | 必填 | 说明               |
| --------- | -- | ---------------- |
| `chain`   | 是  | sol / bsc / base |
| `address` | 是  | Token 合约地址       |

**响应：** 标准信封，`data` 为 `TokenInfoData`。

**基础字段**

| 字段                     | 类型     | 说明                          |
| ---------------------- | ------ | --------------------------- |
| `address`              | string | Token 合约地址                  |
| `symbol`               | string | 符号                          |
| `name`                 | string | 名称                          |
| `decimals`             | int    | 精度                          |
| `logo`                 | string | Logo URL                    |
| `banner`               | string | Banner 图 URL                |
| `biggest_pool_address` | string | 最大流动性池地址                    |
| `open_timestamp`       | int64  | 首次开盘时间（Unix 秒）              |
| `migrated_timestamp`   | int64  | 迁移时间（Unix 秒）                |
| `holder_count`         | int    | 持有人数量                       |
| `circulating_supply`   | string | 流通供应量                       |
| `total_supply`         | string | 总供应量                        |
| `max_supply`           | string | 最大供应量                       |
| `liquidity`            | string | 流动性（USD）                    |
| `creation_timestamp`   | int64  | 创建时间（Unix 秒）                |
| `standard`             | string | Token 标准（如 `spl`、`erc20`）   |
| `priority_fee`         | string | 推荐优先费                       |
| `tip_fee`              | string | 推荐 Tip 费                    |
| `trade_fee`            | string | 交易手续费                       |
| `total_fee`            | string | 总费用（priority + tip + trade） |
| `og`                   | bool   | 是否为 OG 代币                   |
| `image_dup_count`      | int    | 相似图片数量（>0 可能为仿盘）           |
| `creation_tool`        | string | 创建工具（如 `pump`、`moonshot`）   |
| `trans_symbol`         | string | 翻译后符号（英文）                   |
| `trans_name`           | string | 翻译后名称（英文）                   |
| `offchain`             | bool   | 是否为链下 Token                 |
| `tcid`                 | string | Token 分类 ID                 |
| `visiting_count`       | int    | GMGN 页面访问量                  |

**嵌套对象**

| 字段      | 类型     | 说明                                  |
| ------- | ------ | ------------------------------------- |
| `pool`  | object | 主池子详情，见下方 **PoolInfo 字段**（可选）        |
| `dev`   | object | 创建者信息，见下方 **DevInfo 字段**（可选）         |
| `price` | object | 价格与交易量统计，见下方 **PriceInfo 字段**（可选）    |
| `link`  | object | 社媒与链接，见下方 **LinkInfo 字段**（可选）        |
| `rug`   | object | Rug 历史风险，见下方 **RugInfo 字段**（可选）      |
| `vote`  | object | 社区投票，见下方 **VoteInfo 字段**（可选）         |
| `stat`  | object | 持有人统计，见下方 **TokenStatInfo 字段**（可选）   |
| `wallet_tags_stat` | object | 钱包标签统计，见下方 **WalletTagsStatInfo 字段**（可选） |

**PoolInfo 字段**

| 字段                      | 类型     | 说明              |
| ----------------------- | ------ | --------------- |
| `address`               | string | Token 地址        |
| `pool_address`          | string | 池子合约地址          |
| `quote_address`         | string | 报价 Token 地址     |
| `quote_symbol`          | string | 报价 Token 符号     |
| `liquidity`             | string | 当前流动性（USD）      |
| `base_reserve`          | string | Base Token 储量   |
| `quote_reserve`         | string | Quote Token 储量  |
| `initial_liquidity`     | string | 初始流动性（USD）      |
| `initial_base_reserve`  | string | 初始 Base 储量      |
| `initial_quote_reserve` | string | 初始 Quote 储量     |
| `creation_timestamp`    | int64  | 池子创建时间（Unix 秒） |
| `base_reserve_value`    | string | Base 储量 USD 估值  |
| `quote_reserve_value`   | string | Quote 储量 USD 估值 |
| `quote_vault_address`   | string | Quote Vault 地址  |
| `base_vault_address`    | string | Base Vault 地址   |
| `creator`               | string | 池子创建者地址         |
| `exchange`              | string | 所在 DEX 名称       |
| `token0_address`        | string | Token0 地址（EVM）  |
| `token1_address`        | string | Token1 地址（EVM）  |
| `base_address`          | string | Base Token 地址   |
| `fee_ratio`             | string | 手续费率            |

**DevInfo 字段**

| 字段                            | 类型       | 说明                           |
| ----------------------------- | -------- | ---------------------------- |
| `address`                     | string   | Token 合约地址                   |
| `creator_address`             | string   | 创建者钱包地址                      |
| `creator_token_balance`       | string   | 创建者当前持仓                      |
| `creator_token_status`        | string   | 创建者持仓状态（如 `hold` / `sell`）   |
| `twitter_name_change_history` | string[] | Twitter 名称变更历史               |
| `top_10_holder_rate`          | string   | 前 10 持有人占比                   |
| `dexscr_ad`                   | int      | 是否在 DEXScreener 投放广告：1=是，0=否 |
| `dexscr_update_link`          | int      | 是否更新过 DEXScreener 链接：1=是，0=否 |
| `cto_flag`                    | int      | 是否 CTO（社区接管）：1=是，0=否         |
| `fund_from`                   | string   | 创建者资金来源地址                    |
| `fund_from_ts`                | int64    | 资金来源时间（Unix 秒）               |
| `creator_open_count`          | int      | 创建者历史开盘次数                    |
| `offchain`                    | bool     | 是否链下 Token                   |

**PriceInfo 字段**

各时间窗口字段后缀为 `_1m` / `_5m` / `_1h` / `_6h` / `_24h`。

| 字段                    | 类型     | 说明            |
| --------------------- | ------ | ------------- |
| `address`             | string | Token 合约地址    |
| `price`               | string | 当前价格（USD）     |
| `price_{window}`      | string | 对应窗口前价格（USD）  |
| `buys_{window}`       | int    | 对应窗口买入笔数      |
| `sells_{window}`      | int    | 对应窗口卖出笔数      |
| `volume_{window}`     | string | 对应窗口成交量（USD）  |
| `buy_volume_{window}` | string | 对应窗口买入量（USD）  |
| `sell_volume_{window}`| string | 对应窗口卖出量（USD）  |
| `swaps_{window}`      | int    | 对应窗口总交易笔数     |
| `hot_level`           | int    | 热度等级          |

**LinkInfo 字段**

| 字段                | 类型     | 说明                                              |
| ----------------- | ------ | ----------------------------------------------- |
| `address`         | string | Token 合约地址                                      |
| `gmgn`            | string | GMGN 页面链接                                       |
| `geckoterminal`   | string | GeckoTerminal 链接                                |
| `twitter_username`| string | Twitter 用户名                                     |
| `website`         | string | 官网 URL                                          |
| `telegram`        | string | Telegram 链接                                     |
| `description`     | string | 项目描述                                            |
| `verify_status`   | int    | 认证状态：0=未认证，1=已认证                                |
| 其他社媒字段            | string | `discord` / `github` / `medium` / `reddit` 等各平台链接 |

**RugInfo 字段**

| 字段                  | 类型       | 说明                                              |
| ------------------- | -------- | ----------------------------------------------- |
| `address`           | string   | Token 合约地址                                      |
| `rug_ratio`         | string   | Rug 风险比率（0~1）                                   |
| `holder_rugged_num` | int64    | 被 Rug 的持有人数量                                    |
| `holder_token_num`  | int64    | 总持有人数量                                          |
| `rugged_tokens`     | object[] | 关联历史 Rug Token 列表（含 `address` / `symbol` / `name` / `logo`） |

**VoteInfo 字段**

| 字段       | 类型    | 说明  |
| -------- | ----- | --- |
| `like`   | int64 | 点赞数 |
| `unlike` | int64 | 踩数  |

**TokenStatInfo 字段**

| 字段                                 | 类型     | 说明           |
| ---------------------------------- | ------ | ------------ |
| `holder_count`                     | int    | 持有人数量        |
| `bluechip_owner_count`             | int    | 蓝筹持有人数量      |
| `bluechip_owner_percentage`        | string | 蓝筹持有人占比      |
| `top_rat_trader_percentage`        | string | 老鼠仓交易者占比     |
| `top_bundler_trader_percentage`    | string | 捆绑交易者占比      |
| `top_entrapment_trader_percentage` | string | 套牢盘占比        |
| `creator_created_count`            | int    | 创建者历史创建代币数   |
| `bot_degen_count`                  | int    | Bot/Degen 数量 |
| `bot_degen_rate`                   | string | Bot/Degen 占比 |
| `fresh_wallet_rate`                | string | 新钱包占比        |
| `top_10_holder_rate`               | string | 前 10 持有人占比   |
| `dev_team_hold_rate`               | string | 开发团队持仓占比     |
| `creator_hold_rate`                | string | 创建者持仓占比      |
| `creator_token_balance`            | string | 创建者 Token 余额 |

**WalletTagsStatInfo 字段**

| 字段                   | 类型  | 说明         |
| -------------------- | --- | ---------- |
| `smart_wallets`      | int | 聪明钱包数量     |
| `fresh_wallets`      | int | 新钱包数量      |
| `renowned_wallets`   | int | 知名钱包数量     |
| `creator_wallets`    | int | 创建者钱包数量    |
| `sniper_wallets`     | int | 狙击钱包数量     |
| `rat_trader_wallets` | int | 老鼠仓钱包数量    |
| `whale_wallets`      | int | 巨鲸钱包数量     |
| `top_wallets`        | int | Top 钱包数量   |
| `bundler_wallets`    | int | 捆绑交易钱包数量   |

---

### GET /v1/token/pool_info

查询 Token 主池子信息。

| 参数        | 必填 | 说明               |
| --------- | -- | ---------------- |
| `chain`   | 是  | sol / bsc / base |
| `address` | 是  | Token 合约地址       |

**响应：** 标准信封，`data` 为主池子信息。字段同上方 PoolInfo 字段。

---

### GET /v1/token/security

查询 Token 安全信息。

| 参数        | 必填 | 说明               |
| --------- | -- | ---------------- |
| `chain`   | 是  | sol / bsc / base |
| `address` | 是  | Token 合约地址       |

**响应：** 标准信封，`data` 为 `TokenSecurityData`。

| 字段                      | 类型       | 说明                                   |
| ----------------------- | -------- | ------------------------------------ |
| `address`               | string   | Token 合约地址                           |
| `is_show_alert`         | bool     | 是否触发风险提醒                             |
| `top_10_holder_rate`    | string   | 前 10 持有人占比                           |
| `burn_ratio`            | string   | 销毁比例                                 |
| `burn_status`           | string   | 销毁状态：`burn`（部分销毁）/ `freeze`（冻结池）     |
| `dev_token_burn_amount` | string   | 开发者销毁数量                              |
| `dev_token_burn_ratio`  | string   | 开发者销毁比例                              |
| `is_open_source`        | bool     | 是否开源                                 |
| `is_blacklist`          | bool     | 是否有黑名单功能                             |
| `is_honeypot`           | bool     | 是否蜜罐                                 |
| `is_renounced`          | bool     | 合约是否已放弃所有权                           |
| `can_sell`              | int      | 可卖出标志（0/1）                           |
| `can_not_sell`          | int      | 不可卖出标志（0/1）                          |
| `buy_tax`               | string   | 买入税率（EVM）                            |
| `sell_tax`              | string   | 卖出税率（EVM）                            |
| `average_tax`           | string   | 平均税率                                 |
| `high_tax`              | string   | 最高税率                                 |
| `flags`                 | string[] | 风险标签列表                               |
| `hide_risk`             | bool     | 是否隐藏风险提示                             |
| `lock_summary`          | object   | 锁仓摘要，见下方 **LockSummary 字段**（可选）      |

**LockSummary 字段**

| 字段                  | 类型       | 说明                                                        |
| ------------------- | -------- | --------------------------------------------------------- |
| `is_locked`         | bool     | 是否有锁仓                                                     |
| `lock_percent`      | string   | 锁仓比例                                                      |
| `left_lock_percent` | string   | 剩余可流通比例                                                   |
| `lock_tags`         | string[] | 锁仓平台标签                                                    |
| `lock_detail`       | object[] | 锁仓明细，每项含 `percent`（锁仓比例）/ `pool`（池子地址）/ `is_blackhole`（是否黑洞地址） |
