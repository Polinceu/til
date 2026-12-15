# Python：shutil，复制移动删除文件

```python
import shutil

# 复制文件（连权限一起拷用 copy2）
shutil.copy("a.txt", "b.txt")
shutil.copy2("a.txt", "c.txt")

# 复制整个目录树
shutil.copytree("src_dir", "dst_dir")

# 移动文件或目录（跨磁盘也能用）
shutil.move("old.txt", "new_dir/old.txt")

# 删除整个目录树（危险！没有回收站）
shutil.rmtree("tmp_dir")

# 看磁盘用量
total, used, free = shutil.disk_usage("/")
print(f"剩余 {free // 1024 // 1024} MB")
```

- `copy` 只拷内容，`copy2` 连修改时间、权限一起拷。
- `rmtree` 删目录树没有确认也没有回收站，用之前三思。
- 判断"删错了能不能回"：不能，先备份。
