# Python：Counter，词频统计不用手写循环

```python
from collections import Counter

c = Counter("aabbc")
print(c)  # Counter({'a': 2, 'b': 2, 'c': 1})

# 最常见的两个
print(c.most_common(2))  # [('a', 2), ('b', 2)]

# 不存在的 key 返回 0，不报错
print(c["z"])  # 0

# 计数器之间可以加减
a = Counter(["x", "y"])
b = Counter(["x"])
print(a - b)  # Counter({'y': 1})
```

- `Counter` 是 dict 的子类，`c["z"]` 不报错是它最方便的地方。
- `most_common(n)` 拿 TopN，比 `sorted` 再切片省事。
- 减法会丢掉 0 和负数，只保留正数项。
