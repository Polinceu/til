# Python：namedtuple，给元组起名字段

```python
from collections import namedtuple

# 定义一个带字段名的元组类型
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y)  # 3 4
print(p[0])      # 还能按下标取：3

# _asdict 转成字典，_replace 改一个字段
print(p._asdict())          # {'x': 3, 'y': 4}
print(p._replace(x=10))     # Point(x=10, y=4)，原对象不变

# 拆包也行
x, y = p
```

- 元组轻量、不可变，namedtuple 再给它加上可读的字段名。
- 临时存一组相关数据用 namedtuple，比写个 class 省事。
- 字段多了、需要方法时再升级成 dataclass。
