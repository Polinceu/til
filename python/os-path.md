# Python：os.path，处理路径的老办法

```python
import os

p = "/home/user/docs/note.txt"
print(os.path.dirname(p))   # /home/user/docs
print(os.path.basename(p))  # note.txt
print(os.path.splitext(p))  # ('/home/user/docs/note', '.txt')

# 拼接路径：自动处理斜杠，别手写 + "/"
print(os.path.join("/home/user", "docs", "a.txt"))

# 判断存在、是文件还是目录
print(os.path.exists(p))   # True / False
print(os.path.isfile(p))
print(os.path.isdir("/home/user"))

# 绝对路径
print(os.path.abspath("note.txt"))
```

- 拼路径用 `os.path.join`，跨平台不会错。
- 新项目更推荐 `pathlib`，写法更直观。
- `exists` 只能告诉你存不存在，分不清文件还是目录。
