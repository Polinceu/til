# TypeScript：联合类型，一个值可以是几种类型

```ts
// 参数可以是 string 或 number
function printId(id: string | number) {
  console.log("ID:", id);
}
printId(101);
printId("a-101");

// 联合类型的方法：只能用共有的
function getLen(x: string | string[]) {
  return x.length; // string 和数组都有 length
}

// 字面量联合：限制只能是这几个值
type Status = "pending" | "done" | "failed";
const s: Status = "done";
// const s2: Status = "other"; // 报错：不在这三个里
```

- `A | B` 表示"要么是 A，要么是 B"，用竖线分隔。
- 访问联合类型的属性时，只能用所有成员都有的那部分。
- 字面量联合是写枚举状态的好办法，比裸字符串安全。
