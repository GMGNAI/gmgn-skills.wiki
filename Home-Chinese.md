# GMGN OpenAPI

[English](Home) | 简体中文

GMGN OpenAPI 提供对多条区块链（Solana、BSC、Base）上链上 Token 数据、市场分析、钱包情报及交易执行的程序化访问。通过这些接口，您可以查询实时 Token 价格、K 线数据、安全风险指标、Top 交易者/持有人排行、钱包持仓与交易历史，以及提交和追踪链上兑换订单——所有功能均通过统一的鉴权接口提供。

---

## 文档目录

| 页面 | 说明 |
| --- | --- |
| [概览](API-Chinese) | 响应信封格式、接口分类与鉴权方式说明、限频策略及完整错误码表 |
| [鉴权规范](API-Auth-Chinese) | 普通鉴权与关键鉴权的区别、请求头与 Query 参数要求、签名消息格式及签名算法 |
| [Token 接口](API-Token-Chinese) | 查询 Token 基础信息（价格、供应量、持有人、社媒链接、风险评分）、主池子详情、安全信息（蜜罐、税率、锁仓状态） |
| [市场数据](API-Market-Chinese) | 热门代币 Swap 排行榜（支持多维过滤与排序）、K 线（OHLCV）数据、Token 的 Top 交易者与 Top 持有人查询 |
| [交易接口](API-Trade-Chinese) | 提交兑换交易、获取兑换报价（不提交上链）、查询订单状态；含各链 Fee 字段说明、滑点选项与防 MEV 配置 |
| [用户接口](API-User-Chinese) | 查询绑定钱包列表及余额、钱包全量 Token 持仓与 PnL 统计、交易活动记录、钱包统计数据、单 Token 余额查询 |
| [三栏战壕接口](API-Trenches-Chinese) | 查询三栏战壕新币流（内盘新创建、即将打满、已开外盘） |
