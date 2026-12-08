# JS：JSON.parse / stringify 的细节

```js
// stringify：函数和 undefined 会被丢掉
console.log(JSON.stringify({ a: 1, b: undefined, c: () => {} }));
// {"a":1}

// parse：非法 JSON 直接抛错，记得 try
try {
  JSON.parse("{bad}");
} catch (e) {
  console.log("解析失败:", e.message);
}

// 深拷贝的捷径（有局限）
const copy = JSON.parse(JSON.stringify({ a: { b: 1 } }));

// 美化输出
console.log(JSON.stringify({ b: 1, a: 2 }, null, 2));
```

- `JSON.parse(JSON.stringify(x))` 深拷贝很快，但会丢函数、Date 变字符串、undefined 消失。
- `stringify` 的第三个参数是缩进，写日志和调试时很好用。
- 解析用户输入的 JSON 一定要 try/catch，别让整个流程崩掉。
