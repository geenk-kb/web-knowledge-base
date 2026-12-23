# 浏览器存储：内存、缓存、会话与长期保存

面向 Web 前端开发者。本文按「存活时间」从短到长组织：存在内存、缓存，打开页面，关闭页面自动消失，一直到长期保存。先想清楚数据要活多久，再选存储方式。

## 1. 内存变量：页面打开期间存在

- 存在于 JS 内存（变量、闭包、框架状态管理）中，页面打开期间有效，**刷新或关闭页面即消失**。
- 场景：临时 UI 状态、未保存的表单草稿、运行时缓存（如已请求过的数据）。
- 注意内存泄漏：未清除的定时器、事件监听、被全局变量或闭包长期引用的大对象，都会让内存只增不减。组件卸载时记得清理。

```js
let draft = { title: '', content: '' }; // 刷新后重置
const cache = new Map(); // 运行时缓存，页面关闭即消失
```

## 2. sessionStorage：关闭标签页消失

- 同一个标签页的会话内保存：**刷新保留，关闭标签页消失**；新开标签页（即使同地址）是新的会话，互不共享。
- 场景：多步骤表单的中间状态、一次性流程状态（如支付流程步骤）、防止刷新丢失进度。
- 容量约 5MB（各浏览器不同），只能存字符串，对象需 JSON 序列化；API 同步。

```js
sessionStorage.setItem('step', '2');
const step = sessionStorage.getItem('step'); // '2'
sessionStorage.removeItem('step');
```

## 3. localStorage：长期保存

- **长期保存**：关浏览器、重启电脑都在，除非用户或代码手动清除（也可能被浏览器在存储压力下清理，不要当数据库用）。
- 场景：用户偏好、主题（深色/浅色）、语言、草稿自动保存、非敏感数据缓存。
- 容量约 5MB，同步 API（大批量读写会阻塞主线程），只能存字符串。

```js
// 存对象：JSON 序列化
localStorage.setItem('prefs', JSON.stringify({ theme: 'dark', lang: 'zh-CN' }));
const prefs = JSON.parse(localStorage.getItem('prefs') ?? '{}');
localStorage.removeItem('prefs');
```

注意：同源下所有标签页共享 localStorage，可用 `storage` 事件监听其他标签页的修改，实现多标签页同步。

## 4. Cookie：随请求自动发送

- 每次请求同域地址时**自动带上**，可设置过期时间；不设过期则是会话 Cookie，关浏览器消失。
- 场景：登录会话标识（session id）——服务端靠它认人。容量约 4KB，不要存大对象。

### 重要属性

| 属性 | 作用 |
| --- | --- |
| `HttpOnly` | JS 读不到，防 XSS 窃取；登录 Cookie 应由服务端设置此属性 |
| `Secure` | 只在 HTTPS 下发送 |
| `SameSite` | 控制跨站请求是否携带（Strict/Lax/None），防 CSRF |
| `Path` | 生效路径，如 `Path=/` 全站生效 |
| `Expires` / `Max-Age` | 过期时间；不设则为会话 Cookie |

```js
document.cookie = 'theme=dark; Path=/; Max-Age=2592000; SameSite=Lax';
```

不要在 Cookie 里存敏感明文（如密码、个人隐私）；能由服务端设置的登录 Cookie 不要用 JS 写。

## 5. IndexedDB：大容量结构化长期存储

- 浏览器内置的数据库：**大容量（通常可达数百 MB 甚至更多，视设备与浏览器配额）**、可存结构化对象和文件 Blob、异步 API 不阻塞主线程、长期保存。
- 场景：离线数据、大量记录（如离线笔记、聊天记录）、缓存文件、离线优先应用。
- 原生 API 偏繁琐，实际开发常用封装库（如 Dexie、idb）或自己封装 Promise。

```js
// 思路示例：用 Promise 封装打开数据库
function openDB() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open('app-db', 1);
    req.onupgradeneeded = () => {
      req.result.createObjectStore('notes', { keyPath: 'id' });
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}
```

## 6. Cache Storage + Service Worker：缓存页面资源

- Cache Storage 存的是请求/响应（页面、JS、CSS、图片等资源），由 Service Worker 拦截请求、决定用缓存还是网络。
- 场景：PWA 离线访问、静态资源缓存、弱网下秒开。
- 它缓存的是「资源」而不是业务数据；业务数据离线存储一般用 IndexedDB，两者常配合使用。

```js
// Service Worker 中：安装时预缓存，请求时缓存优先
self.addEventListener('install', (e) => {
  e.waitUntil(caches.open('v1').then((c) => c.addAll(['/', '/app.js', '/app.css'])));
});
self.addEventListener('fetch', (e) => {
  e.respondWith(caches.match(e.request).then((hit) => hit || fetch(e.request)));
});
```

## 7. 对比表

| 方式 | 容量 | 存活时间 | 随请求发送 | 同步/异步 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| 内存变量 | 受设备内存限制 | 页面打开期间，刷新/关闭消失 | 否 | 同步 | 临时状态、运行时缓存 |
| sessionStorage | 约 5MB | 同标签页会话，关闭标签页消失 | 否 | 同步 | 多步骤表单、流程状态 |
| localStorage | 约 5MB | 长期，手动清除才消失 | 否 | 同步 | 偏好、主题、草稿 |
| Cookie | 约 4KB | 可设过期；不设则关浏览器消失 | 是 | 同步 | 登录会话标识 |
| IndexedDB | 大（数百 MB 级） | 长期 | 否 | 异步 | 离线数据、大量记录、Blob |
| Cache Storage | 大（受配额限制） | 长期，可由 SW 更新清理 | 否（拦截请求） | 异步 | PWA、静态资源离线缓存 |

## 8. 选型建议

按三个问题选：

1. **要活多久？** 只在当前页面用 → 内存；刷新不丢、关标签页就清 → sessionStorage；长期保存 → localStorage / IndexedDB / Cookie。
2. **数据多大、什么结构？** 少量字符串/配置 → localStorage；大量结构化数据或文件 → IndexedDB；页面资源 → Cache Storage。
3. **服务端需要自动拿到吗？** 需要（如登录态）→ Cookie；不需要 → 其他方式。

### 敏感数据注意事项

- **密码永远不要存**在前端任何存储里。
- 令牌（token）：放 localStorage 会被 XSS 脚本读走；更安全的做法是服务端用 `HttpOnly + Secure + SameSite` 的 Cookie 下发，前端 JS 不接触令牌。若必须用 JS 保存令牌，要清楚 XSS 风险并做好防护。
- localStorage、sessionStorage、IndexedDB 里的数据用户都能在开发者工具中查看和篡改，不要存敏感明文，也不要信任读回来的数据（用前校验）。
- 退出登录时，清理本地保存的用户相关数据。
