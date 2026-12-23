# Rust：HashMap，键值对的哈希表

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();
scores.insert("amy", 90);
scores.insert("bob", 85);

// 取值：返回 Option
println!("{:?}", scores.get("amy")); // Some(90)
println!("{:?}", scores.get("tom")); // None

// 不存在时给默认值
let v = scores.entry("tom").or_insert(0);
*v += 10;

// 遍历
for (name, score) in &scores {
    println!("{}: {}", name, score);
}
```

- `get` 返回 `Option`，不存在是 `None`，取值要处理两种情况。
- `entry().or_insert()` 是"没有就插入"的标准写法，计数器就靠它。
- 遍历顺序不固定，依赖顺序的场景先排好序。
