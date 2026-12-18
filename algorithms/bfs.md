# 算法：BFS，广度优先搜索

```python
from collections import deque

def bfs(graph, start):
    seen = {start}
    q = deque([start])
    order = []
    while q:
        node = q.popleft()
        order.append(node)
        for nxt in graph.get(node, []):
            if nxt not in seen:
                seen.add(nxt)
                q.append(nxt)
    return order

print(bfs({"a": ["b", "c"], "b": ["d"], "c": [], "d": []}, "a"))
# ['a', 'b', 'c', 'd']
```

- BFS 用队列，先访问离起点近的节点，一层一层往外扩。
- 无权图的最短路径就是 BFS，第一次访问到目标就是最短的。
- `seen` 要在入队时就标记，别等出队再标记，不然会重复入队。
