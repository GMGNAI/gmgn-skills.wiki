# 鉴权规范

## 1. 鉴权模式

外部接口支持两种鉴权模式，**单个中间件实例**通过路由配置决定使用哪种模式：

| 模式 | 校验内容 | 适用路由 |
|------|----------|----------|
| **普通鉴权** | key 存在且 active + IP 白名单 + client_id 防重放 | `/v1/market/*` |
| **关键鉴权** | 普通鉴权所有项 + 签名验证（调用 STS verify） | `/v1/trade/*` |

---

## 2. 请求鉴权头

```http
X-APIKEY: <api_key>
X-Signature: <base64(sign(message))>   # 仅关键鉴权需要
```

Query 必须携带：

| 参数 | 说明 |
|------|------|
| `timestamp` | Unix 秒级时间戳，有效窗口 ±5 秒 |
| `client_id` | 调用方生成的 UUID，7 秒内防重放 |

---

## 3. 签名消息格式

适用于关键鉴权。调用方用私钥签名以下消息：

```
message = "{sub_path}:{sorted_query_string}:{request_body}:{timestamp}"
```

- `sub_path`：请求路径，如 `/v1/trade/swap`
- `sorted_query_string`：所有 query 参数（含 `timestamp`、`client_id`）按 key 字母升序 `&` 拼接
- `request_body`：POST/PUT 请求体原文；GET 请求为空字符串
- `timestamp`：与 query 中的 timestamp 相同

`client_id` 参与 `sorted_query_string`，攻击者无法在不破坏签名的情况下替换 `client_id`。

### 签名算法

- `RSA-SHA256`：`RSA_PKCS1_PSS_Sign(privateKey, SHA256(message))`
- `Ed25519`：`Ed25519Sign(privateKey, message)`

---

> 鉴权实现细节、可观测指标与测试要求，见 [docs/dev.md](../dev.md)。
