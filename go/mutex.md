# Go：Mutex，多个 goroutine 写同一份数据时用

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var mu sync.Mutex
    count := 0
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            mu.Lock()
            count++ // 临界区：一次只进一个
            mu.Unlock()
        }()
    }
    wg.Wait()
    fmt.Println(count) // 100，不加锁大概率不到 100
}
```

- `count++` 不是原子的：读、加、写三步，两个 goroutine 交错就丢数。
- `defer mu.Unlock()` 是好习惯，临界区里 return/panic 也不怕忘解锁。
- 读多写少用 `sync.RWMutex`，读锁可以多个同时拿。
