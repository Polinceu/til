# TypeScript：类型断言 as，告诉编译器"我知道它是什么"

```ts
// 从 JSON 里拿到的值是 unknown，断言成具体类型
const data = JSON.parse('{"name": "amy"}') as { name: string };
console.log(data.name);

// DOM 元素：断言成具体类型才能用专属属性
const input = document.getElementById("q") as HTMLInputElement;
console.log(input.value);

// 断言只能在"有重叠"的类型之间转
const n = "123" as unknown as number; // 两次断言，先转 unknown 再转

// 非空断言：! 表示"这个值肯定不是 null"
function len(s?: string) {
  return s!.length;
}
```

- 断言只是编译期的说法，运行时不会做任何转换或检查。
- `as` 断言错了，运行时该报错还是报错，别拿它当类型转换用。
- 能用类型守卫（`typeof`、`instanceof`）的地方，优先用守卫。
