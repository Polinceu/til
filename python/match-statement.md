# Python：match 语句（3.10+），不只是 switch

```python
def handle(cmd):
    match cmd.split():
        case ["quit"]:
            return "退出"
        case ["go", direction]:
            return f"向{direction}走"
        case ["take", *items]:
            return f"拿起 {items}"
        case _:
            return "听不懂"

print(handle("go north"))       # 向north走
print(handle("take key coin"))  # 拿起 ['key', 'coin']
print(handle("dance"))          # 听不懂

# 匹配字典结构 + 守卫条件
event = {"type": "click", "x": 10, "y": 20}
match event:
    case {"type": "click", "x": x, "y": y} if x > 5:
        print("点击", x, y)
```

- `case` 里小写名字是"捕获变量"，不是比较值；要匹配常量得用带点的名字（如 `Color.RED`）或字面量。
- `case _:` 是兜底分支，相当于 else。
- 结构解构是 match 的杀手锏，处理嵌套 dict/list 的消息格式时比一串 if 清晰。
