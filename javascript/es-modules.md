# JS：ES 模块，import/export 的基本分工

```js
// math.js：导出
export function add(a, b) {
  return a + b;
}
export const PI = 3.14159;
export default function sub(a, b) {
  return a - b;
}

// main.js：导入
import sub, { add, PI } from "./math.js";
console.log(add(2, 3)); // 5
console.log(sub(5, 3)); // 2
console.log(PI);        // 3.14159

// 全部导入成一个对象
import * as math from "./math.js";
console.log(math.add(1, 2));
```

- 一个文件只能有一个 `export default`，具名导出可以有多个。
- 浏览器里用模块要写 `<script type="module">`。
- Node 里用 ES 模块，package.json 要加 `"type": "module"`，或用 `.mjs` 后缀。
