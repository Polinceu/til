# JS：Date 处理，记住这几个就够

```js
const d = new Date();
console.log(d.toISOString());          // 2026-11-15T02:30:00.000Z
console.log(d.toLocaleDateString());   // 按本地格式

// 格式化年月日（注意月份从 0 开始！）
const pad = (n) => String(n).padStart(2, "0");
const fmt = (x) => `${x.getFullYear()}-${pad(x.getMonth() + 1)}-${pad(x.getDate())}`;
console.log(fmt(d));  // 2026-11-15

// 加减天数
const next = new Date(d);
next.setDate(d.getDate() + 7);

// 时间戳
console.log(Date.now());               // 毫秒时间戳
```

- `getMonth()` 返回 0-11，一月是 0，格式化时记得 +1。
- `toISOString()` 是 UTC 时间，和本地时间差 8 小时，别直接拿来显示。
- 复杂格式化直接用 dayjs 这类库，别手写一堆 pad。
