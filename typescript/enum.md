# TypeScript：enum 基础

```ts
enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}

function move(d: Direction) {
  console.log(d);
}
move(Direction.Up);  // "UP"
```

- 枚举是"一组有名字的常量"，传错值编译器直接拦。
- 字符串枚举（`Up = "UP"`）比数字枚举好调试，打印出来能看懂。
- 简单场景用联合类型（`"up" | "down"`）也行，枚举适合值多、复用广的情况。
