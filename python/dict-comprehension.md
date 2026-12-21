# Python：字典推导式，一行造字典

```python
names = ["amy", "bob", "cindy"]
scores = [90, 85, 95]

# 两个列表合成字典
d = {n: s for n, s in zip(names, scores)}
print(d)  # {'amy': 90, 'bob': 85, 'cindy': 95}

# 平方表
print({x: x * x for x in range(5)})  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# 带条件：只留及格的
print({n: s for n, s in d.items() if s >= 90})

# 反转字典（值不重复时才安全）
print({v: k for k, v in d.items()})
```

- 字典推导式和列表推导式一个套路，只是花括号加冒号。
- key 必须可哈希，列表不能当 key。
- 反转字典时值重复会丢数据，先确认值唯一。
