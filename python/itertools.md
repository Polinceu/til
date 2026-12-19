# Python：itertools 里最常用的三个

```python
from itertools import cycle, chain, groupby

# cycle：无限循环，轮询用
for i, x in zip(range(6), cycle(["a", "b", "c"])):
    print(i, x)  # a b c a b c

# chain：把多个可迭代对象拼成一个
print(list(chain([1, 2], [3, 4])))  # [1, 2, 3, 4]

# groupby：按 key 分组（注意：输入必须先按 key 排好序）
data = [("x", 1), ("x", 2), ("y", 3)]
for k, g in groupby(data, key=lambda t: t[0]):
    print(k, list(g))
```

- `cycle` 做轮询、轮播很方便，但记得配 `zip(range(n))` 限流，不然死循环。
- `chain` 比 `a + b` 省内存，不会先复制一份。
- `groupby` 不排序就分组，结果会按"连续相同"切分，容易踩坑。
