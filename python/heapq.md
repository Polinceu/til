# Python：heapq，取最小的几个不用全排序

```python
import heapq

nums = [5, 1, 8, 3, 9, 2]
print(heapq.nsmallest(3, nums))  # [1, 2, 3]
print(heapq.nlargest(2, nums))   # [9, 8]

# 维护一个最小堆：push/pop 都是 O(log n)
h = []
for n in nums:
    heapq.heappush(h, n)
print(heapq.heappop(h))  # 1，堆顶永远最小

# 任务队列：(优先级, 任务) 元组，优先级小的先出
tasks = [(2, "写周报"), (1, "修线上 bug"), (3, "整理桌面")]
heapq.heapify(tasks)
print(heapq.heappop(tasks))  # (1, '修线上 bug')
```

- 只取前 k 个时 `nsmallest/nlargest` 比 `sorted(...)[:k]` 快，数据越大越明显。
- heapq 只有最小堆；要最大堆就把数值取负存进去，取出再取负回来。
- 元组比较先比第一项，优先级相同时会继续比第二项，第二项不可比较时会报错，可加一个自增序号垫在中间。
