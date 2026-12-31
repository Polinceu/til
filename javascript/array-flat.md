# JS：flat / flatMap，拍平嵌套数组

```js
const nested = [1, [2, 3], [4, [5]]];
console.log(nested.flat());     // [1, 2, 3, 4, [5]]，默认只拍一层
console.log(nested.flat(2));    // [1, 2, 3, 4, 5]
console.log(nested.flat(Infinity));  // 不管多深，全拍平

// flatMap：先 map 再拍一层
const words = ["hello world", "foo bar"];
console.log(words.flatMap(s => s.split(" ")));
// ["hello", "world", "foo", "bar"]
```

- `flat()` 默认深度 1，`Infinity` 是"拍到底"。
- `flatMap` 比 `map(...).flat()` 少一次中间数组。
- 空位（hole）会被 flat 直接丢掉，这是个小坑。
