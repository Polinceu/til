# Go：struct 的基础用法

```go
package main

import "fmt"

type User struct {
    Name  string
    Age   int
    email string // 小写字段只在包内可见
}

func main() {
    u1 := User{Name: "a", Age: 20}
    u2 := User{"b", 22} // 按顺序，不推荐，字段一改就崩

    fmt.Println(u1.Name)
    u1.Age = 21 // 结构体是值类型，赋值会整体拷贝
    fmt.Printf("%+v\n", u1) // %+v 打印字段名
}
```

- 大写字段导出，小写字段包内私有，和变量的规则一样。
- 初始化用字段名（`User{Name: "a"}`），别用位置，维护性好得多。
- struct 是值类型，传给函数会拷贝一份，大结构体传指针 `*User`。
