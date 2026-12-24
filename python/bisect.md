# Python：bisect，有序列表里二分查找

```python
import bisect

scores = [60, 70, 80, 90]
# 找插入位置（保持有序）
print(bisect.bisect_left(scores, 80))   # 2，第一个 >= 80 的位置
print(bisect.bisect_right(scores, 80))  # 3，第一个 > 80 的位置

# 插入并保持有序
bisect.insort(scores, 85)
print(scores)  # [60, 70, 80, 85, 90]

# 分档：按分数线判断等级
cuts = [60, 70, 80, 90]
grades = ["不及格", "及格", "中", "良", "优"]
print(grades[bisect.bisect_right(cuts, 85)])  # 良
```

- 前提是列表已经有序；bisect 只负责找位置，不负责排序。
- `bisect_left` 和 `bisect_right` 的区别只在有重复值时：一个插到重复值前面，一个插到后面。
- 查找是 O(log n)，但 `insort` 插入仍是 O(n)（列表要搬移元素），大量插入考虑换数据结构。
