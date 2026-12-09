# Go：指针，* 和 & 一次讲清

```go
x := 10
p := &x          // & 取地址：p 是指向 x 的指针
fmt.Println(*p)  // * 解引用：10
*p = 20          // 通过指针改 x
fmt.Println(x)   // 20

// 函数里改外部变量：传指针
func addOne(n *int) {
    *n++
}
addOne(&x)
fmt.Println(x)   // 21

// 指针的零值是 nil，用之前先判空
var q *int
fmt.Println(q == nil)  // true
```

- `&x` 拿地址，`*p` 拿地址里的值，两个符号别混。
- 大结构体传指针能省复制，小数据直接传值更简单。
- Go 没有指针运算，不能像 C 那样 `p++` 挪地址。
