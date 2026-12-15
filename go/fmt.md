# Go：fmt 格式化速记

```go
package main

import "fmt"

func main() {
    fmt.Printf("%d\n", 42)        // 42
    fmt.Printf("%05d\n", 42)      // 00042，补零
    fmt.Printf("%.2f\n", 3.14159) // 3.14
    fmt.Printf("%s\n", "hi")      // hi
    fmt.Printf("%q\n", "hi")      // "hi"，带引号
    fmt.Printf("%v\n", []int{1})  // [1]，通用格式
    fmt.Printf("%+v\n", struct{ A int }{A: 1}) // {A:1}，带字段名
    fmt.Printf("%T\n", 42)        // int，类型
    fmt.Printf("%x\n", 255)       // ff，十六进制
}
```

- `%v` 万能，`%+v` 打印 struct 带字段名，调试时最常用。
- `%q` 给字符串加引号，日志里一眼看出首尾空格。
- `%T` 打印类型，接口值到底是什么类型时很有用。
