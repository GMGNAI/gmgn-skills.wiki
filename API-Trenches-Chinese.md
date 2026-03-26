[← 返回首页](Home-Chinese)

# Trenches 接口

需要 API Key 鉴权（普通鉴权）。鉴权规范见 [docs/auth.md](API-Auth-Chinese)。

> **所有接口均需携带以下 Query 参数用于鉴权：**
> - `timestamp`（必填）：Unix 秒级时间戳，有效窗口 ±5 秒
> - `client_id`（必填）：调用方生成的 UUID，7 秒内防重放

---

### POST /v1/trenches

查询三栏战壕新创建的代币（按阶段分类的热门代币列表，含内盘新创建、即将打满、已开外盘）。

| 参数      | 必填 | 默认值 | 说明               |
| ------- | -- | --- | ---------------- |
| `chain` | 是  | —   | sol / bsc / base |

其余 query 参数将透传至上游作为过滤条件（如 `limit`、`launchpad` 等），由上游决定支持范围。

**响应：** 标准信封，`data` 包含三个代币数组。

| 字段             | 类型         | 说明          |
| -------------- | ---------- | ----------- |
| `new_creation` | RankItem[] | 新创建代币列表     |
| `pump`         | RankItem[] | Pump 阶段代币列表 |
| `completed`    | RankItem[] | 已完成迁移代币列表   |

每个 `RankItem` 结构与 `GET /v1/market/rank` 响应中的 rank 元素相同，参见 [市场数据](API-Market-Chinese) 中的字段说明。

**响应示例**

```json
{
  "code": 0,
  "message": "",
  "reason": "",
  "data": {
    "new_creation": [{ "address": "...", "symbol": "...", "price": 0.0001 }],
    "pump":         [{ "address": "...", "symbol": "...", "price": 0.001  }],
    "completed":    [{ "address": "...", "symbol": "...", "price": 0.01   }]
  }
}
```
