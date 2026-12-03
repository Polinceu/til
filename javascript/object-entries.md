# JS：Object.keys / values / entries 遍历对象

```js
const user = { name: "a", age: 20, city: "bj" };

console.log(Object.keys(user));    // ["name", "age", "city"]
console.log(Object.values(user));  // ["a", 20, "bj"]
console.log(Object.entries(user)); // [["name","a"], ["age",20], ["city","bj"]]

// 最常用：entries + 解构遍历
for (const [k, v] of Object.entries(user)) {
  console.log(k, "=", v);
}

// 对象转 Map
const m = new Map(Object.entries(user));
```

- `for...in` 也能遍历，但会把原型链上的属性也带出来，一般不用。
- `Object.fromEntries` 是反向操作：键值对数组转回对象。
- 三个方法都不包含 Symbol 键，也不包含不可枚举属性。
