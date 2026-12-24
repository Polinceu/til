# Python：tempfile，临时文件别自己拼路径

```python
import tempfile, os

# 临时文件：with 结束自动删除
with tempfile.NamedTemporaryFile(mode="w", suffix=".txt", delete=False) as f:
    f.write("hello")
    path = f.name
print(path, os.path.exists(path))  # /tmp/tmpXXXX.txt True
os.unlink(path)

# 临时目录：整棵目录用完自动删
with tempfile.TemporaryDirectory() as d:
    with open(os.path.join(d, "a.txt"), "w") as f:
        f.write("data")
    print(os.listdir(d))  # ['a.txt']
# 出了 with，目录已不存在
```

- 自己拼 `/tmp/xxx.txt` 有重名和安全问题（别人可预先建同名软链），tempfile 会随机生成且权限收紧。
- `delete=True`（默认）在文件关闭时删除；Windows 上打开期间别的进程打不开，需要传给外部程序时用 `delete=False` 并自己清理。
- `TemporaryDirectory` 适合解压、生成中间文件这类"用完即弃"的场景。
