# Sample 02 — ICT Technical Documentation (Chinese → English)

Excerpt from a fictional API reference: authentication, rate limiting, error handling, and idempotency. Code, parameter names, and HTTP status codes are unchanged.

## 原文

### 身份认证

所有 API 请求必须通过 HTTPS 发送，并在请求头中携带访问令牌：

```
Authorization: Bearer <access_token>
```

访问令牌的有效期为 2 小时。令牌过期后，接口将返回 `401 Unauthorized`，客户端应使用刷新令牌重新获取访问令牌，不要直接重试原请求。刷新令牌的有效期为 30 天，且只能使用一次：每次刷新成功后，旧的刷新令牌立即失效，响应中会返回新的刷新令牌。

请勿将访问令牌写入前端代码或提交到代码仓库。令牌泄露后，应立即在控制台吊销，并重新签发。

### 频率限制

每个应用每分钟最多可发起 600 次请求。超过限制后，接口返回 `429 Too Many Requests`，响应头中的 `Retry-After` 字段表示需要等待的秒数。客户端应按指数退避策略重试，首次等待 1 秒，之后每次翻倍，最长不超过 60 秒，并加入随机抖动，避免多个客户端同时重试造成雪崩。

批量接口单次最多处理 100 条记录。超过 100 条时，接口直接返回 `400 Bad Request`，不会部分执行。

### 幂等性

创建订单等写操作支持幂等键。客户端在请求头中传入 `Idempotency-Key`（建议使用 UUID），服务端在 24 小时内对相同幂等键的重复请求返回首次执行的结果，不会重复扣款或重复创建订单。

注意：幂等键相同但请求体不同的请求会被拒绝，返回 `409 Conflict`。幂等键的有效期为 24 小时，过期后再次使用同一幂等键将被视为新请求。

### 错误码

| 错误码 | 含义 | 处理建议 |
| --- | --- | --- |
| `400` | 请求参数不合法 | 检查参数类型与取值范围 |
| `401` | 访问令牌无效或已过期 | 刷新令牌后重试 |
| `403` | 无权限访问该资源 | 确认应用是否已开通对应权限 |
| `404` | 资源不存在 | 确认资源 ID 是否正确 |
| `409` | 状态冲突 | 重新拉取资源最新状态后再操作 |
| `429` | 请求过于频繁 | 按 `Retry-After` 等待后重试 |
| `500` | 服务端内部错误 | 记录请求 ID 并联系技术支持 |

错误响应统一为 JSON 格式，包含 `code`、`message` 和 `request_id` 三个字段。排查问题时请提供 `request_id`，以便定位日志。

## Translation

### Authentication

All API requests must be sent over HTTPS and carry an access token in the request header:

```
Authorization: Bearer <access_token>
```

Access tokens are valid for 2 hours. Once a token expires, the API returns `401 Unauthorized`. The client should obtain a new access token with its refresh token rather than retrying the original request. Refresh tokens are valid for 30 days and are single-use: after each successful refresh, the old refresh token is invalidated immediately and a new one is returned in the response.

Never embed access tokens in front-end code or commit them to a source repository. If a token is compromised, revoke it in the console immediately and issue a new one.

### Rate limits

Each application may make up to 600 requests per minute. Requests beyond this limit receive `429 Too Many Requests`, and the `Retry-After` response header indicates how many seconds to wait before retrying. Clients should retry with exponential backoff — starting at 1 second, doubling after each attempt, capped at 60 seconds — and add random jitter so that multiple clients do not retry at the same moment and overwhelm the service.

Batch endpoints process at most 100 records per call. A request containing more than 100 records is rejected outright with `400 Bad Request`; no partial execution takes place.

### Idempotency

Write operations such as order creation support idempotency keys. When the client sends an `Idempotency-Key` header (a UUID is recommended), the server returns the result of the first execution for any repeat request carrying the same key within 24 hours, without charging the customer twice or creating duplicate orders.

Note that a request reusing an idempotency key with a different request body is rejected with `409 Conflict`. Idempotency keys expire after 24 hours; reusing a key after it has expired is treated as a new request.

### Error codes

| Code | Meaning | Recommended action |
| --- | --- | --- |
| `400` | Invalid request parameters | Check parameter types and value ranges |
| `401` | Access token invalid or expired | Refresh the token and retry |
| `403` | No permission to access the resource | Confirm the application has been granted the required permission |
| `404` | Resource not found | Confirm the resource ID is correct |
| `409` | State conflict | Fetch the latest state of the resource before retrying |
| `429` | Too many requests | Wait for the period given in `Retry-After`, then retry |
| `500` | Internal server error | Record the request ID and contact support |

Error responses are always returned as JSON with three fields: `code`, `message`, and `request_id`. When reporting an issue, include the `request_id` so the corresponding logs can be located.

## Terminology

| 中文 | English | Note |
| --- | --- | --- |
| 访问令牌 | access token | |
| 刷新令牌 | refresh token | |
| 请求头 / 响应头 | request header / response header | |
| 频率限制 | rate limit | |
| 指数退避 | exponential backoff | |
| 随机抖动 | jitter | |
| 雪崩 | (retry storm) | Rendered descriptively: "overwhelm the service" |
| 幂等键 | idempotency key | |
| 吊销 | revoke | For tokens and credentials |
| 签发 | issue | |
| 控制台 | console | Admin console |
| 批量接口 | batch endpoint | |
| 请求体 | request body | |
| 扣款 | charge | "without charging the customer twice" |
