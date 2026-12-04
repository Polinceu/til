# 算法：链表，反转链表一次写对

```python
class Node:
    def __init__(self, val, nxt=None):
        self.val = val
        self.next = nxt

def reverse(head):
    prev = None
    cur = head
    while cur:
        nxt = cur.next  # 先保存下一个
        cur.next = prev  # 反转指针
        prev, cur = cur, nxt
    return prev

# 1 -> 2 -> 3
h = Node(1, Node(2, Node(3)))
r = reverse(h)
while r:
    print(r.val, end=" ")  # 3 2 1
    r = r.next
```

- 反转链表就三步：保存下一个、反转指针、前进，顺序别乱。
- 链表题先画图，指针指来指去靠脑补很容易错。
- 快慢指针找中点、判环，都是链表的标配技巧。
