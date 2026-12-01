# Go：http.Get 的几个注意点

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "time"
)

func main() {
    client := &http.Client{Timeout: 10 * time.Second}
    resp, err := client.Get("https://example.com")
    if err != nil {
        fmt.Println("请求失败:", err)
        return
    }
    defer resp.Body.Close() // 一定要关，不然连接泄漏
    body, _ := io.ReadAll(resp.Body)
    fmt.Println(resp.Status, len(body))
}
```

- 永远 `defer resp.Body.Close()`，哪怕不读 body。
- 默认 `http.Get` 没有超时，服务端 hang 住就一直等，生产代码必须设 `Timeout`。
- 查状态码看 `resp.StatusCode`，别解析 `resp.Status` 字符串。
