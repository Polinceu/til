# Rust：trait，共享行为的接口

```rust
trait Summary {
    fn summarize(&self) -> String;
}

struct News {
    title: String,
}

impl Summary for News {
    fn summarize(&self) -> String {
        format!("新闻：{}", self.title)
    }
}

fn notify(item: &impl Summary) {
    println!("{}", item.summarize());
}

fn main() {
    notify(&News { title: "a".to_string() });
}
```

- `impl Trait` 是"实现了这个 trait 的某个类型"，比泛型写法省事。
- 标准库的 `Debug`、`Clone`、`Display` 都是 trait，`#[derive(Debug)]` 就是自动实现。
- trait 可以带默认实现，方法体写在 trait 里，实现方不写就用默认的。
