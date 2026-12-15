# Go：select，同时等多个 channel

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(100 * time.Millisecond)
        ch1 <- "from 1"
    }()
    go func() {
        time.Sleep(200 * time.Millisecond)
        ch2 <- "from 2"
    }()

    for i := 0; i < 2; i++ {
        select {
        case m := <-ch1:
            fmt.Println(m)
        case m := <-ch2:
            fmt.Println(m)
        case <-time.After(500 * time.Millisecond):
            fmt.Println("超时了")
        }
    }
}
```

- `select` 哪个 case 先就绪就走哪个，多个同时就绪随机挑。
- `time.After` 做超时控制是标准写法。
- 想写"不阻塞地试一下"：加个 `default` 分支，select 立刻返回。
