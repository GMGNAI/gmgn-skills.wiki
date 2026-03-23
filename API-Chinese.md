[← 返回首页](Home-Chinese)

# gmgn-openapi 文档

## 响应格式

所有接口统一使用以下 JSON 信封结构：

**成功（HTTP 200，code=0）**

```json
{
  "code": 0,
  "data": { ... }
}
```

**失败（HTTP 4xx/5xx，code≠0）**

```json
{
  "code": 401,
  "error": "AUTH_KEY_INVALID",
  "message": "api key not found",
  "source_ip": "1.2.3.4"
}
```

- `code`：始终为整数。`0` 表示成功，非零值等于 HTTP 状态码。
- `data`：成功时携带业务数据（object）。
- `error`：错误时的机器可读错误码（string），见[错误码](#错误码)。
- `message`：错误时的人类可读描述。
- `source_ip`：可选，仅在部分鉴权失败场景返回，表示服务端识别到并用于鉴权的来源 IP。

> **注**：所有外部接口（`/v1/token/*`、`/v1/market/*`、`/v1/user/*`）统一应用此信封结构（`code` / `data`），`code` 和 `message` 字段来自上游服务原始值（成功时 `code=0`）。部分接口响应的 `data` 字段会合并多个下游服务的数据（如 `/v1/token/info` 会聚合 market、rug/vote、stat 三个下游）。交易接口（`/v1/trade/*`）同样应用此信封，`code` 始终由本服务赋值（`0` 或错误码）。

---

## 接口分类与鉴权方式

本服务承担两类外部接口，对应两套鉴权机制：


| 路由前缀           | 调用方        | 鉴权方式                       | 说明               |
| -------------- | ---------- | -------------------------- | ---------------- |
| `/v1/token/*`  | 外部 API 调用方 | 普通鉴权（key + IP + client_id） | Token 基础信息接口     |
| `/v1/market/*` | 外部 API 调用方 | 普通鉴权（key + IP + client_id） | 行情数据接口           |
| `/v1/user/*`   | 外部 API 调用方 | 普通鉴权（key + IP + client_id） | 用户钱包及个人信息接口      |
| `/v1/trade/*`  | 外部 API 调用方 | 关键鉴权（普通鉴权 + 签名验证）+ 钱包绑定    | 交易接口             |


鉴权模式按接口单独配置，详见 [docs/api/auth.md](API-Auth-Chinese)。

---

## 外部 API 鉴权规范

适用于所有外部接口（`/v1/token/*`、`/v1/market/*`、`/v1/user/*`、`/v1/trade/*`）。详见 [docs/api/auth.md](API-Auth-Chinese)。

### 请求头

```http
X-APIKEY: <api_key>
X-Signature: <base64(sign(message))>   # 仅关键鉴权需要
```

### 签名消息构造（关键鉴权）

```
message = "{sub_path}:{sorted_query_string}:{request_body}:{timestamp}"
```

- `sorted_query_string`：所有 query 参数按 key 字母升序 `&` 拼接（含 `client_id`、`timestamp`）
- `request_body`：POST/PUT 请求体原文；GET 请求为空字符串
- `timestamp`：Unix 秒级时间戳，有效窗口 ±5 秒

所有外部接口 query 必须携带：


| 参数          | 说明                                |
| ----------- | --------------------------------- |
| `timestamp` | Unix 秒级时间戳                        |
| `client_id` | 调用方生成的 UUID，同一 api_key 在 7s 内不可重复 |


### 签名算法

- `RSA-SHA256`：`RSA_PKCS1_PSS_Sign(privateKey, SHA256(message))`
- `Ed25519`：`Ed25519Sign(privateKey, message)`

---

## Token 接口

详见 [docs/api/token.md](API-Token-Chinese)。

---

## 市场数据接口

详见 [docs/api/market.md](API-Market-Chinese)。

---

## 用户接口

详见 [docs/api/user.md](API-User-Chinese)。

---

## 交易接口

详见 [docs/api/trade.md](API-Trade-Chinese)。

---

## 限频策略

三条维度独立计算，命中任一返回 429。


| 维度             | 接口分组 | 默认阈值（可配置） |
| -------------- | ---- | --------- |
| 全局 IP          | 所有路径 | 500 req/s |
| path + user_id | 市场数据 | 100 req/s |
| path + user_id | 交易   | 10 req/s  |
| path + ip      | 市场数据 | 200 req/s |
| path + ip      | 交易   | 20 req/s  |


超出限频返回 HTTP 429，错误码 `RATE_LIMIT_EXCEEDED`。Redis 不可用时 fail-open。

---

## 错误码

`code` 字段始终为整数（等于 HTTP 状态码）；`error` 字段为机器可读的字符串错误码。


| error                           | HTTP / code | 说明                   |
| ------------------------------- | ----------- | -------------------- |
| —                               | 200 / `0`   | 成功                   |
| `AUTH_KEY_INVALID`              | 401         | API Key 不存在或已删除      |
| `AUTH_IP_BLOCKED`               | 403         | 来源 IP 不在白名单          |
| `AUTH_IP_INVALID`               | 403         | 来源 IP 格式无效            |
| `AUTH_IP_NOT_SUPPORTED`         | 403         | 来源 IP 不支持（仅支持 IPv4）   |
| `AUTH_INVALID`                  | 401         | 鉴权信息缺失或无效            |
| `AUTH_SIGNATURE_INVALID`        | 401         | 签名验证失败；当 STS 返回 `IpNotAllowed` 时会额外附带 `source_ip` |
| `AUTH_TIMESTAMP_EXPIRED`        | 401         | timestamp 超出有效窗口     |
| `AUTH_CLIENT_ID_REPLAYED`       | 401         | client_id 重放         |
| `RATE_LIMIT_EXCEEDED`           | 429         | 超出限频                 |
| `AUTH_REPLAY_CHECK_UNAVAILABLE` | 503         | 关键鉴权防重放 Redis 不可用    |
| `TRADE_WALLET_MISMATCH`         | 403         | fromAddress 与绑定钱包不一致 |
| `CHAIN_NOT_SUPPORTED`           | 400         | 不支持的链                |
| `INTERNAL_API_UNAVAILABLE`      | 502         | 下游市场接口不可用            |
| `BROKER_UNAVAILABLE`            | 502         | 下游交易 broker 不可用      |
| `BAD_REQUEST`                   | 400         | 请求参数缺失或格式错误          |
| `INTERNAL_ERROR`                | 500         | 服务内部错误               |


