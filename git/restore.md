# Git：restore，撤销改动的标准姿势

```bash
# 丢弃工作区的改动，回到上次提交的状态
git restore file.txt

# 把文件从暂存区撤回，改动还留在工作区
git restore --staged file.txt

# 撤销所有改动（危险！改过的文件全丢）
git restore .

# 把文件恢复到某次提交的样子
git restore --source=a1b2c3d file.txt
```

- `restore` 分两步想：不加 `--staged` 动工作区，加了动暂存区。
- 丢弃改动不可逆，删之前确认这些改动真的不要了。
- 旧教程里的 `git checkout -- file` 和 `git reset HEAD file` 就是这两个操作。
