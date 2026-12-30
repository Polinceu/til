# JavaScript：structuredClone，原生深拷贝

```js
const original = {
  name: "配置",
  nested: { list: [1, 2, 3] },
  when: new Date("2026-01-01"),
};
const copy = structuredClone(original);
copy.nested.list.push(4);
console.log(original.nested.list); // [1, 2, 3]，没被影响
console.log(copy.when instanceof Date); // true，Date 还是 Date
```

- 以前深拷贝常用 `JSON.parse(JSON.stringify(x))`，但会丢掉 Date、undefined、Map/Set 等类型；structuredClone 都能正确复制。
- 函数、DOM 节点不能被克隆，会抛 DataCloneError。
- Node 17+ 和现代浏览器都内置，不用再引 lodash 的 cloneDeep 做简单场景。
