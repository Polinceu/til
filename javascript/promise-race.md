# JS：Promise.race 和超时

```js
function timeout(ms) {
  return new Promise((_, reject) =>
    setTimeout(() => reject(new Error("超时了")), ms));
}

async function load() {
  const data = await Promise.race([
    fetch("https://example.com/api"),
    timeout(3000),
  ]);
  return data;
}
```

- `Promise.race` 谁先结束就用谁的结果，慢的那个会被忽略（但不会被取消）。
- 超时是 `race` 最常见的用法：请求 + 计时器赛跑。
- 记得 catch 超时错误，不然会变成未处理的 rejection。
