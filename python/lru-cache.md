# Python：lru_cache 给函数加缓存

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(100))  # 没有缓存要算到天荒地老
```

- 参数必须是可哈希的（str/int/tuple 行，list/dict 不行）。
- `maxsize=None` 是无上限缓存；`cache_info()` 能看命中率。
- 带副作用（写文件、发请求）的函数别加缓存，结果会错。
