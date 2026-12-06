# Git：switch，切换分支的新写法

```bash
# 切换到已有的分支
git switch dev

# 新建分支并切换过去（等价于 checkout -b）
git switch -c feature/login

# 从远程分支新建本地分支
git switch -c dev origin/dev

# 切换回上一个分支
git switch -
```

- `switch` 是 Git 2.23 之后推荐的写法，语义比 `checkout` 干净。
- `checkout` 还能切文件、切提交，容易误操作；只切分支就用 `switch`。
- 切换前工作区有未提交的改动，Git 会拦住，先提交或 stash。
