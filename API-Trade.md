[← Back to Home](Home)

# Trade Endpoints

Requires API Key authentication + wallet binding verification (critical auth: standard auth + signature verification). See [docs/auth.md](API-Auth).

---

### POST /v1/trade/swap

Submit a swap. Request body (JSON):

| Field                      | Required | Type    | Description                                                                                                                                                     |
| -------------------------- | -------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `chain`                    | Yes      | string  | sol / bsc / base                                                                                                                                                |
| `from_address`             | Yes      | string  | Initiating wallet address; must match the address bound to the API Key                                                                                          |
| `input_token`              | Yes      | string  | Input token contract address                                                                                                                                    |
| `output_token`             | Yes      | string  | Output token contract address                                                                                                                                   |
| `input_amount`             | Yes      | string  | Input amount (minimum unit)                                                                                                                                     |
| `input_amount_bps`         | No       | string  | Proportional input amount (in basis points), e.g. `"5000"` = 50%. When used, pass `"0"` for `input_amount`. Only valid when input_token is a non-currency token (not SOL/BNB/ETH/USDC). |
| `swap_mode`                | No       | string  | Swap mode; passed through to the broker                                                                                                                         |
| `output_amount`            | No       | string  | Specify output amount (mutually exclusive with `input_amount`)                                                                                                  |
| `slippage`                 | No       | float64 | Slippage (e.g. `0.01` = 1%, `0.1` = 10%). Mutually exclusive with `auto_slippage`; one must be provided.                                                      |
| `auto_slippage`            | No       | bool    | Enable auto slippage                                                                                                                                            |
| `min_output_amount`        | No       | string  | Minimum output amount                                                                                                                                           |
| `is_anti_mev`              | No       | bool    | Enable MEV protection (default true)                                                                                                                            |
| `auto_tip_fee`             | No       | bool    | Enable auto tip fee                                                                                                                                             |
| `priority_fee`             | No       | string  | Priority fee (SOL only; range 0.0001~0.1 SOL; automatically clamped if out of range)                                                                           |
| `tip_fee`                  | No       | string  | Tip fee (optional for SOL/BSC; invalid for ETH/BASE, forced to `"0"`)                                                                                          |
| `max_auto_fee`             | No       | string  | Auto fee cap                                                                                                                                                    |
| `gas_price`                | No       | string  | Gas price (applicable to BSC/ETH/BASE; automatically clamped if out of range)                                                                                  |
| `max_fee_per_gas`          | No       | string  | EIP-1559 max gas fee (Base/ETH)                                                                                                                                 |
| `max_priority_fee_per_gas` | No       | string  | EIP-1559 priority fee (Base/ETH)                                                                                                                                |

**Per-chain Fee Fields and Clamping Rules:**

> All fee fields are automatically clamped when out of range (no error). Passing `"0"` or leaving empty applies no limit.

| Chain    | Field          | Min                            | Max                             |
| -------- | -------------- | ------------------------------ | ------------------------------- |
| SOL      | `priority_fee` | 0.00001 SOL                    | 0.1 SOL                         |
| SOL      | `tip_fee`      | 0.00001 SOL                    | 0.1 SOL                         |
| BSC      | `gas_price`    | 50000000 wei (≈ 0.05 gwei)    | 10000000000 wei (≈ 10 gwei)    |
| BSC      | `tip_fee`      | 0.000001 BNB                   | 0.001 BNB                       |
| ETH/BASE | `gas_price`    | 10000000 wei (≈ 0.01 gwei)    | 10000000000 wei (≈ 10 gwei)    |
| ETH/BASE | `tip_fee`      | —                              | —                               |

> **Note**: `gas_price` is passed in **wei** (integer string); `priority_fee` / `tip_fee` are passed in the chain's native token (SOL / BNB).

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

Additional validation (after auth): `from_address` must exactly match the wallet address bound to the API Key for the specified `chain`.

**Response:** `{"code":0,"data":{...}}` envelope; `data` is the order status (see OrderResponse below).

---

### GET /v1/trade/quote

Get a swap quote (does not submit a transaction). Uses standard auth, but still requires `from_address` to match the API Key's bound wallet.

| Parameter      | Required | Type    | Description                                         |
| -------------- | -------- | ------- | --------------------------------------------------- |
| `chain`        | Yes      | string  | sol / bsc / base                                    |
| `from_address` | Yes      | string  | Initiating wallet address; must match the bound API Key wallet |
| `input_token`  | Yes      | string  | Input token contract address                        |
| `output_token` | Yes      | string  | Output token contract address                       |
| `input_amount` | Yes      | string  | Input amount (minimum unit)                         |
| `slippage`     | Yes      | float64 | Slippage (e.g. `0.01` = 1%, `0.1` = 10%)          |

**Response `data` fields (QuoteResult):**

| Field               | Type    | Description                              |
| ------------------- | ------- | ---------------------------------------- |
| `input_token`       | string  | Input token contract address             |
| `output_token`      | string  | Output token contract address            |
| `input_amount`      | string  | Input amount (minimum unit)              |
| `output_amount`     | string  | Expected output amount (minimum unit)    |
| `min_output_amount` | string  | Minimum output amount (after slippage)   |
| `slippage`          | float64 | Actual slippage percentage               |

**SOL Response Example:**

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

**EVM (Base) Response Example:**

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

Query a single order.

| Parameter   | Required | Description                       |
| ----------- | -------- | --------------------------------- |
| `order_id`  | Yes      | Order ID                          |
| `chain`     | Yes      | sol / bsc / base                  |
| `timestamp` | Yes      | For authentication                |
| `client_id` | Yes      | For authentication (anti-replay UUID) |

No `from_address` validation required.

---

### OrderResponse (data field of trade endpoint responses)

| Field                 | Type   | Description                                                              |
| --------------------- | ------ | ------------------------------------------------------------------------ |
| `status`              | string | Order status: `pending` / `processed` / `confirmed` / `failed` / `expired` |
| `hash`                | string | Transaction hash                                                         |
| `order_id`            | string | Order ID                                                                 |
| `error_code`          | string | Error code on failure                                                    |
| `error_status`        | string | Error description on failure                                             |
| `confirmation.state`  | string | Confirmation state (processed / confirmed / failed / expired)            |
| `confirmation.detail` | string | Confirmation details                                                     |
