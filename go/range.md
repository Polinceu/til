# Go：range，遍历数组、切片和 map

```go
nums := []int{10, 20, 30}

// 只要值
for _, v := range nums {
    fmt.Println(v)
}

// 只要下标
for i := range nums {
    fmt.Println(i)
}

// 遍历 map：顺序是随机的
m := map[string]int{"a": 1, "b": 2}
for k, v := range m {
    fmt.Println(k, v)
}

// 字符串：按 rune 遍历，中文不会乱
for i, ch := range "你好" {
    fmt.Println(i, ch)
}
```

- range 遍历 map 时顺序随机，别依赖它。
- 遍历字符串得到的是 rune（Unicode 码点），不是字节。
- 不想要下标或值时用 `_` 占位，不然编译报错。
