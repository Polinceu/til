# Python：str.format，老式格式化还没过时

```python
name, age = "amy", 18
print("我是 {}，今年 {} 岁".format(name, age))

# 编号：可以复用同一个参数
print("{0} 和 {0} 是同一个人".format(name))

# 关键字参数
print("名字：{n}，年龄：{a}".format(n=name, a=age))

# 对齐和补零
print("{:>10}".format("hi"))    # 右对齐，宽 10
print("{:05d}".format(42))      # 补零到 5 位：00042
print("{:.2f}".format(3.14159)) # 保留两位小数：3.14
```

- f-string 是首选，但 `str.format` 在需要动态拼接模板字符串时更灵活。
- `{:05d}` 补零、`{:.2f}` 定小数位，格式化数字就靠这两个。
- 大括号本身要输出时写双份：`"{{}}".format()` 得到 `{}`。
