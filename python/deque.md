# Python：deque，两头都能高效进出

```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)       # 右边进
q.appendleft(0)   # 左边进
print(q)          # deque([0, 1, 2, 3, 4])
print(q.popleft())  # 0，左边出
print(q.pop())      # 4，右边出

# maxlen：只保留最近 N 条，自动淘汰旧的
recent = deque(maxlen=3)
for x in ["a", "b", "c", "d"]:
    recent.append(x)
print(recent)  # deque(['b', 'c', 'd'], maxlen=3)

# rotate：整体轮转
d = deque([1, 2, 3, 4])
d.rotate(1)
print(d)  # deque([4, 1, 2, 3])
```

- `list.pop(0)` 是 O(n)（后面元素全要前移），做队列请用 deque 的 `popleft`，O(1)。
- `maxlen` 很适合"最近日志/最近操作"这类滑动窗口，不用手动删旧数据。
- deque 按下标随机访问是 O(n)，需要频繁按下标取值还是用 list。
