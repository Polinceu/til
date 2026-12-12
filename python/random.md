# Python：random，随机数常用姿势

```python
import random

print(random.random())        # 0 到 1 之间的浮点数
print(random.randint(1, 6))   # 1 到 6 的整数，含两端
print(random.choice(["a", "b", "c"]))  # 随机挑一个

nums = [1, 2, 3, 4, 5]
print(random.sample(nums, 3))  # 不放回抽 3 个
random.shuffle(nums)           # 原地打乱
print(nums)

# 可复现的随机：固定种子，调试时很有用
random.seed(42)
print(random.randint(1, 100))
```

- `randint` 含两端，`randrange` 不含右端，别搞混。
- `sample` 不放回抽样，`choice` 是抽一个。
- 测试里要固定种子，生产代码别固定。
