# JavaScript：Intl，数字和日期的本地化格式

```js
// 千分位 + 小数位
console.log(new Intl.NumberFormat("zh-CN").format(1234567.89));
// 1,234,567.89

// 货币
console.log(new Intl.NumberFormat("zh-CN", {
  style: "currency", currency: "CNY",
}).format(99.5)); // ¥99.50

// 日期
console.log(new Intl.DateTimeFormat("zh-CN", {
  dateStyle: "full", timeStyle: "short",
}).format(new Date("2026-12-14T08:41:00")));

// 相对时间
const rtf = new Intl.RelativeTimeFormat("zh-CN", { numeric: "auto" });
console.log(rtf.format(-1, "day")); // 昨天
console.log(rtf.format(3, "hour")); // 3小时后
```

- 别再手写千分位正则和日期拼接，Intl 是浏览器/Node 内置的，locale 一换格式自动适配。
- NumberFormat/DateTimeFormat 对象创建有成本，循环里复用同一个实例。
- `numeric: "auto"` 会把 -1 天显示成"昨天"而不是"1天前"。
