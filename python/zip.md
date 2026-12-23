# Python：zip 把两个列表"拉链"起来

```python
names = ["a", "b", "c"]
scores = [90, 85, 95]

for name, score in zip(names, scores):
    print(name, score)

# 转成字典
print(dict(zip(names, scores)))  # {'a': 90, 'b': 85, 'c': 95}

# 解包：zip(*...) 是反向操作
pairs = [("a", 90), ("b", 85)]
n, s = zip(*pairs)
print(n)  # ('a', 'b')
```

- 长度不一样时，`zip` 按最短的截断，多余的悄悄丢掉。
- 需要按最长的对齐，用 `itertools.zip_longest`，缺失处填 `fillvalue`。
- `zip` 返回的是迭代器，只能消费一次，需要复用先转 list。
