# Git：git clean，删掉未跟踪的文件

```bash
# 先演习：只看会删什么，不真删
git clean -n

# 真删未跟踪文件
git clean -f

# 连未跟踪的目录一起删
git clean -fd

# 连被 .gitignore 忽略的也删（构建产物、node_modules）
git clean -fdx
```

- clean 只动未跟踪文件，已跟踪文件的修改它不管（那是 `git restore` 的活）。
- 养成习惯：永远先 `-n` 看一眼清单，clean 删掉的东西找不回来（不在 git 里）。
- `-x` 会把 .env 这类被忽略的本地文件也删掉，用之前想清楚。
