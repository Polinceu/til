# Go：encoding/json 基础

```go
package main

import (
	"encoding/json"
	"fmt"
)

type User struct {
	Name string `json:"name"`
	Age  int    `json:"age"`
}

func main() {
	data, _ := json.Marshal(User{Name: "tom", Age: 20})
	fmt.Println(string(data))  // {"name":"tom","age":20}

	var u User
	json.Unmarshal(data, &u)
	fmt.Println(u.Name)
}
```

- 结构体字段首字母大写才能被 `json` 包访问到。
- 标签 `json:"name"` 控制字段名，不写就用字段原名。
- `Marshal` 是编码（变 JSON），`Unmarshal` 是解码（变回结构体）。
