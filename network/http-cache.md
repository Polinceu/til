# HTTP：Cache-Control 缓存头怎么读

```http
Cache-Control: public, max-age=3600
Cache-Control: private, no-cache
Cache-Control: no-store
Cache-Control: max-age=0, must-revalidate
ETag: "abc123"
```

- `max-age=3600`：响应在 3600 秒内新鲜，浏览器直接用缓存不发请求。
- `no-cache` 不是不用缓存，而是用之前必须向服务器验证（带 ETag 问一句变没变，没变回 304）。
- `no-store` 才是彻底不存，敏感页面用这个。
- `private` 表示只能浏览器存、CDN 不能存；`public` 则 CDN 也能缓存。
- 带 hash 的静态资源（app.a1b2c3.js）可以放心 `max-age=31536000, immutable`，内容变了文件名就变。
