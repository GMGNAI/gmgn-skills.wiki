[← 返回首页](Home-Chinese)

# 交易接口

需要 API Key 鉴权 + 钱包绑定校验（关键鉴权：普通鉴权 + 签名验证）。鉴权规范见 [docs/auth.md](API-Auth-Chinese)。

---

### POST /v1/trade/swap

提交兑换。请求体（JSON）：


| 字段                         | 必填  | 类型      | 说明                                      |
| -------------------------- | --- | ------- | --------------------------------------- |
| `chain`                    | 是   | string  | sol / bsc / base                        |
| `from_address`             | 是   | string  | 发起钱包地址，必须与 API Key 绑定一致                 |
| `input_token`              | 是   | string  | 输入 token 合约地址                           |
| `output_token`             | 是   | string  | 输出 token 合约地址                           |
| `input_amount`             | 是   | string  | 输入数量（最小单位）                              |
| `input_amount_bps`         | 否   | string  | 按比例指定输入数量（万分之），如 `"5000"` = 50%。使用时 `input_amount` 传 `"0"`。仅当 input_token 为非货币 token（非 SOL/BNB/ETH/USDC）时有效。 |
| `swap_mode`                | 否   | string  | 兑换模式，透传给 broker                         |
| `output_amount`            | 否   | string  | 指定输出数量（与 `input_amount` 二选一）             |
| `slippage`                 | 否   | float64 | 滑点（如 `0.01` = 1%，`0.1` = 10%）。与 `auto_slippage` 二选一必传。 |
| `auto_slippage`            | 否   | bool    | 启用自动滑点                                  |
| `min_output_amount`        | 否   | string  | 最小输出数量                                  |
| `is_anti_mev`              | 否   | bool    | 启用防 MEV（默认 true）                        |
| `auto_tip_fee`             | 否   | bool    | 启用自动 Tip 费                               |
| `priority_fee`             | 否   | string  | 优先费（仅 SOL，范围 0.0001～0.1 SOL，超出自动截断）     |
| `tip_fee`                  | 否   | string  | Tip 费（SOL / BSC 可选；ETH/BASE 无效，强制为 "0"） |
| `max_auto_fee`             | 否   | string  | 自动费上限                                   |
| `gas_price`                | 否   | string  | Gas 价格（BSC / ETH / BASE 适用，超出范围自动截断）    |
| `max_fee_per_gas`          | 否   | string  | EIP-1559 最大 Gas 费（Base/ETH）             |
| `max_priority_fee_per_gas` | 否   | string  | EIP-1559 优先费（Base/ETH）                  |


**链别 Fee 字段及截断规则：**

> 所有 fee 字段超出范围时自动截断（不报错）。填 `"0"` 或留空则不做限制。


| 链        | 字段             | 最小值                      | 最大值                        |
| -------- | -------------- | ------------------------- | --------------------------- |
| SOL      | `priority_fee` | 0.00001 SOL               | 0.1 SOL                     |
| SOL      | `tip_fee`      | 0.00001 SOL               | 0.1 SOL                     |
| BSC      | `gas_price`    | 50000000 wei（≈ 0.05 gwei）  | 10000000000 wei（≈ 10 gwei）  |
| BSC      | `tip_fee`      | 0.000001 BNB              | 0.001 BNB                   |
| ETH/BASE | `gas_price`    | 10000000 wei（≈ 0.01 gwei） | 10000000000 wei（≈ 10 gwei）  |
| ETH/BASE | `tip_fee`      | —                         | —                           |

> **注**：`gas_price` 传入单位为 **wei**（整数字符串）；`priority_fee` / `tip_fee` 传入单位为链原生代币（SOL / BNB）。


```json
{
  "chain": "sol",
  "from_address": "So1xxx...",
  "input_token": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
  "output_token": "So11111111111111111111111111111111111111111",
  "input_amount": "1000000",
  "slippage": 0.01
}
```

额外校验（鉴权之后）：`from_address` 必须与该 API Key 绑定的 `chain` 钱包地址完全一致。

**响应：** `{"code":0,"data":{...}}` 信封，`data` 为订单状态（见下方 OrderResponse）。

---

### GET /v1/trade/quote

获取兑换报价（不提交交易）。使用普通鉴权，但仍需 `from_address` 与 API Key 绑定钱包一致。


| 参数             | 必填 | 类型      | 说明                                          |
| -------------- | -- | ------- | ------------------------------------------- |
| `chain`        | 是  | string  | sol / bsc / base                            |
| `from_address` | 是  | string  | 发起钱包地址，必须与 API Key 绑定一致                     |
| `input_token`  | 是  | string  | 输入 token 合约地址                               |
| `output_token` | 是  | string  | 输出 token 合约地址                               |
| `input_amount` | 是  | string  | 输入数量（最小单位）                                  |
| `slippage`     | 是  | float64 | 滑点（如 `0.01` = 1%，`0.1` = 10%）               |


**响应 `data` 字段（QuoteResult）：**


| 字段                | 类型      | 说明             |
| ----------------- | ------- | -------------- |
| `input_token`     | string  | 输入 token 合约地址  |
| `output_token`    | string  | 输出 token 合约地址  |
| `input_amount`    | string  | 输入数量（最小单位）     |
| `output_amount`   | string  | 预期输出数量（最小单位）   |
| `min_output_amount` | string | 最小输出数量（扣除滑点后）  |
| `slippage`        | float64 | 实际滑点百分比        |


**SOL 响应示例：**

```json
{
  "code": 0,
  "data": {
    "input_token": "So11111111111111111111111111111111111111112",
    "output_token": "7R7c7VFcvpbwLjCTJ2kNqjVpzhrHhqqEW5GN5JQHrFDB",
    "input_amount": "100000",
    "output_amount": "2357881591",
    "min_output_amount": "1650517113",
    "slippage": 30
  }
}
```

**EVM（Base）响应示例：**

```json
{
  "code": 0,
  "data": {
    "input_token": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "output_token": "0x4200000000000000000000000000000000000006",
    "input_amount": "1000000",
    "output_amount": "380124567890123456",
    "min_output_amount": "378223925102173088",
    "slippage": 30
  }
}
```

---

### GET /v1/trade/query_order

查询单个订单。


| 参数          | 必填  | 说明                 |
| ----------- | --- | ------------------ |
| `order_id`  | 是   | 订单 ID              |
| `chain`     | 是   | sol / bsc / base   |
| `timestamp` | 是   | 鉴权用                |
| `client_id` | 是   | 鉴权用（防重放 UUID）      |


不需要 `from_address` 校验。

---

### OrderResponse（交易接口响应体 data 字段）


| 字段                    | 类型     | 说明                                                        |
| --------------------- | ------ | --------------------------------------------------------- |
| `status`              | string | 订单状态：`pending` / `processed` / `confirmed` / `failed` / `expired` |
| `hash`                | string | 交易哈希                                                      |
| `order_id`            | string | 订单 ID                                                     |
| `error_code`          | string | 失败时的错误码                                                   |
| `error_status`        | string | 失败时的错误描述                                                  |
| `confirmation.state`  | string | 确认状态（processed / confirmed / failed / expired）            |
| `confirmation.detail` | string | 确认详情                                                      |
