# JS：Set 去重，Map 当字典

```js
// Set：去重
const s = new Set([1, 2, 2, 3]);
console.log([...s]);  // [1, 2, 3]
s.add(4);
console.log(s.has(2));  // true

// Map：键可以是任意类型
const m = new Map();
m.set({ id: 1 }, "a");   // 对象当键，普通对象做不到
console.log(m.size);     // 1

// 统计词频
const words = ["a", "b", "a"];
const freq = new Map();
for (const w of words) {
  freq.set(w, (freq.get(w) || 0) + 1);
}
```

- 数组去重：`[...new Set(arr)]`，一行搞定。
- 需要"对象当键"时用 Map，普通对象键会被转成字符串。
- `Map` 保留插入顺序，`for...of` 遍历是按插入顺序来的。
