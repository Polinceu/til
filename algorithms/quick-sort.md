# 算法：快速排序，选基准、分区、递归

```python
def quick_sort(a):
    if len(a) <= 1:
        return a
    pivot = a[len(a) // 2]
    left = [x for x in a if x < pivot]
    mid = [x for x in a if x == pivot]
    right = [x for x in a if x > pivot]
    return quick_sort(left) + mid + quick_sort(right)

print(quick_sort([5, 2, 9, 1, 7]))  # [1, 2, 5, 7, 9]
```

- 平均 O(n log n)，常数很小，实际跑起来常常最快。
- 最坏情况是每次基准都选到最大/最小，退化成 O(n²)。
- 工程实现会随机选基准或三数取中，避免被刻意构造的数据坑到。
