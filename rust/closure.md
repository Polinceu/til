# Rust：闭包会"捕获"周围的变量

```rust
fn main() {
    let n = 10;
    // 闭包捕获了 n
    let add_n = |x: i32| x + n;
    println!("{}", add_n(5)); // 15

    // sort_by_key 用闭包很方便
    let mut v = vec![3, 1, 2];
    v.sort_by_key(|x| *x);
    println!("{:?}", v);

    // move：把所有权移进闭包（多线程时常用）
    let s = String::from("hi");
    let f = move || println!("{}", s);
    f();
}
```

- 闭包三种捕获方式：不可变借用、可变借用、拿走所有权，编译器自动选。
- `move` 强制拿走所有权，`thread::spawn` 里必须用。
- 闭包的类型每个都不一样，存进 struct 要用 `Box<dyn Fn(...)>`。
