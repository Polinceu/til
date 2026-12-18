# Python：any / all，一行代替循环判断

```python
nums = [2, 4, 6, 8]

print(all(n % 2 == 0 for n in nums))  # True，全是偶数
print(any(n > 7 for n in nums))       # True，至少一个大于 7
print(any([]))  # False，空序列的 any 是 False
print(all([]))  # True，空序列的 all 是 True（空真）
```

- `all([])` 是 True 这点反直觉：空集合里"所有元素都满足条件"空洞地成立。
- 配合生成器表达式用，不会先建中间列表。
- 判断"有没有不满足的"，写 `not all(...)` 比再写个循环清楚。
