# 网络请求：GET、POST 等方法怎么用

面向 Web 前端开发者：HTTP 方法表达的是「想对资源做什么」，选对方法能让接口语义清晰、缓存与重试更安全，也便于服务端和中间层理解请求意图。

## 1. HTTP 方法总览

| 方法 | 语义 | 请求体 | 幂等 | 安全 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| GET | 读取资源 | 通常无 | 是 | 是 | 列表、详情、搜索 |
| POST | 创建资源或提交处理 | 有 | 否 | 否 | 登录、表单提交、创建订单、文件上传 |
| PUT | 整体替换资源 | 有 | 是 | 否 | 用完整对象覆盖更新 |
| PATCH | 局部更新资源 | 有 | 通常否* | 否 | 只改昵称、状态等少数字段 |
| DELETE | 删除资源 | 通常无 | 是 | 否 | 删除一条记录 |
| HEAD | 只取响应头 | 无 | 是 | 是 | 检查资源是否存在、大小、更新时间 |
| OPTIONS | 查询允许的方法/跨域预检 | 通常无 | 是 | 是 | CORS 预检、探测接口能力 |

- **安全（Safe）**：只读，不改变服务端状态。GET、HEAD、OPTIONS 是安全的。
- **幂等（Idempotent）**：同样的请求执行一次和多次，最终效果相同。GET、PUT、DELETE 幂等；POST 一般不幂等。
- *PATCH 是否幂等取决于操作本身，例如「设为已读」幂等，「余额 +10」不幂等。

## 2. GET：查数据

- 参数放在 URL 的 query 中，如 `/api/articles?page=1&keyword=fetch`。
- 会被浏览器、CDN 等缓存；地址可收藏、可分享，适合列表、详情、搜索等只读场景。
- 注意：URL 有长度限制（各浏览器与服务器不同，不要塞大段数据）；URL 会出现在历史记录、日志、Referer 中，**敏感数据（密码、令牌）不要放 URL**。

```js
const params = new URLSearchParams({ page: '1', keyword: 'fetch' });
const res = await fetch(`/api/articles?${params}`);
const data = await res.json();
```

## 3. POST：创建与提交

- 参数放在请求体（body）中，适合登录、表单提交、创建资源、文件上传等会改变状态的操作。
- POST 一般不被缓存，重复提交可能重复创建（例如重复下单），提交按钮要做防重复处理。

### 常见 Content-Type

| Content-Type | 场景 | 前端写法 |
| --- | --- | --- |
| `application/json` | 前后端 API 最常用，传结构化数据 | `JSON.stringify(obj)` 并手动设请求头 |
| `application/x-www-form-urlencoded` | 传统表单、OAuth 等 | `new URLSearchParams(obj)` |
| `multipart/form-data` | 文件上传、图文混合表单 | `FormData`，不要手动设 Content-Type（浏览器自动加 boundary） |

```js
// POST JSON
const res = await fetch('/api/articles', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: '标题', content: '正文' }),
});

// 文件上传
const form = new FormData();
form.append('file', fileInput.files[0]);
await fetch('/api/upload', { method: 'POST', body: form });
```

## 4. PUT vs PATCH

- **PUT = 整体替换**：提交完整对象，未提交的字段可能被清空或置为默认值。场景：编辑页保存整份资料。
- **PATCH = 局部更新**：只提交要改的字段。场景：切换开关、修改单个字段、改订单状态。

```js
// PATCH：只改标题
await fetch('/api/articles/42', {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: '新标题' }),
});
```

## 5. DELETE：删除资源

```js
await fetch('/api/articles/42', { method: 'DELETE' });
```

DELETE 幂等：删一次和删多次结果一致（资源不存在），但服务端对「重复删除」返回 200、204 还是 404，要以接口约定为准。删除是不可逆操作，界面上应有确认，并校验权限。

## 6. fetch 完整示例：状态码、错误与超时

注意：`fetch` 只有在网络失败时才 reject，404、500 等状态码不会抛错，必须自己检查 `res.ok`。

```js
async function request(url, options = {}, timeoutMs = 8000) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const res = await fetch(url, { ...options, signal: controller.signal });
    if (!res.ok) {
      const text = await res.text();
      throw new Error(`HTTP ${res.status}: ${text}`);
    }
    return res.status === 204 ? null : await res.json();
  } catch (err) {
    if (err.name === 'AbortError') throw new Error('请求超时');
    throw err; // 网络错误等
  } finally {
    clearTimeout(timer);
  }
}

// GET 带参数
const list = await request('/api/articles?page=1');
// POST JSON
const created = await request('/api/articles', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ title: '标题' }),
});
```

## 7. 状态码速查

| 类别 | 含义 | 常见码 |
| --- | --- | --- |
| 2xx | 成功 | 200 OK、201 Created、204 No Content |
| 3xx | 重定向 | 301 永久重定向、302 临时重定向、304 未修改（走缓存） |
| 4xx | 客户端错误 | 400 参数错误、401 未登录、403 无权限、404 不存在、409 冲突、429 太频繁 |
| 5xx | 服务端错误 | 500 服务器错误、502 网关错误、503 服务不可用、504 网关超时 |

## 8. 常见问题

### 跨域 CORS 是什么？
浏览器同源策略默认阻止页面读取不同源（协议、域名、端口任一不同）的响应。CORS 是服务端通过 `Access-Control-Allow-Origin` 等响应头，明确允许哪些源访问的机制。注意：请求可能已经到达服务端，只是浏览器不让前端读响应，所以不能用 CORS 当权限控制。

### 预检请求 OPTIONS 何时触发？
当请求是「非简单请求」时，浏览器会先发一个 OPTIONS 预检，确认服务端允许后才发正式请求。常见触发条件：使用 PUT、PATCH、DELETE 等方法；`Content-Type` 是 `application/json`；带自定义请求头（如 `Authorization`）。

### GET 能不能带 body？
规范上没有明确禁止，但很多服务器、代理会忽略 GET 的 body，`fetch` 也直接禁止给 GET/HEAD 设置 body。结论：不要用，参数放 query。

### 幂等为什么重要？
网络会超时、会重试。如果请求幂等，自动重试是安全的；如果不幂等（如 POST 创建订单），盲目重试可能重复创建。需要重试的创建类接口，常用「幂等键（Idempotency-Key）」让服务端去重。
