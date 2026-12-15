# Go：切片的 len 和 cap

```go
s := make([]int, 2, 5)
fmt.Println(len(s), cap(s))  // 2 5

s = append(s, 1, 2, 3)
fmt.Println(len(s), cap(s))  // 5 5

s = append(s, 4)
fmt.Println(len(s), cap(s))  // 6 10（容量翻倍了）
```

- `len` 是当前元素个数，`cap` 是底层数组还能装多少。
- `append` 超出容量时 Go 会分配更大的新数组，旧数组就扔了。
- 扩容有成本，知道大概要多大就 `make` 时直接给够容量。
