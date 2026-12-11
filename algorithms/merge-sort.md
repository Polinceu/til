# 算法：归并排序，分治的经典例子

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left = merge_sort(a[:mid])
    right = merge_sort(a[mid:])
    return merge(left, right)

def merge(left, right):
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i]); i += 1
        else:
            out.append(right[j]); j += 1
    return out + left[i:] + right[j:]

print(merge_sort([5, 2, 9, 1, 7]))  # [1, 2, 5, 7, 9]
```

- 先分一半、排好、再合并，时间复杂度稳定 O(n log n)。
- 归并是稳定排序，相等元素的相对顺序不变。
- 代价是需要 O(n) 的额外空间，原地归并写起来很麻烦。
