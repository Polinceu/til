# Git：git shortlog，按作者统计提交

```bash
# 每人提交数排行
git shortlog -sn

# 只看最近一个月
git shortlog -sn --since="1 month ago"

# 带上每个人的提交标题
git shortlog

# 按邮箱统计（同名不同邮箱分开算）
git shortlog -sne
```

- `-s` 只给计数，`-n` 按数量排序，组合起来就是贡献者排行榜。
- shortlog 默认按作者名归并；同一个人用过多个名字会被算成几个人，`.mailmap` 文件可以把它们映射成同一个。
- 加 `--no-merges` 可以排除合并提交，统计更干净。
