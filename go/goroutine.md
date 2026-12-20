# Go：goroutine，一行 `go` 就是一个并发任务

```go
package main

import (
    "fmt"
    "time"
)

func say(s string) {
    for i := 0; i < 3; i++ {
        fmt.Println(s, i)
        time.Sleep(100 * time.Millisecond)
    }
}

func main() {
    go say("hello") // 新开一个 goroutine
    say("world")    // 主 goroutine 自己跑
    time.Sleep(time.Second)
}
```

- `go f()` 只是"启动"，不等它跑完；main 结束所有 goroutine 直接退出。
- goroutine 很轻量，几 KB 栈起步，开几千个没问题。
- 别用 `time.Sleep` 等结果，正式代码用 channel 或 WaitGroup 同步。
