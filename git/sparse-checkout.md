# Git：sparse-checkout，大仓库只拉一部分目录

```bash
# 克隆时不检出文件
git clone --filter=blob:none --no-checkout <repo-url>
cd repo

# 只检出需要的目录
git sparse-checkout init --cone
git sparse-checkout set src docs
git checkout main

# 看当前检出了哪些、再加一个
git sparse-checkout list
git sparse-checkout add tests
```

- monorepo 巨大时，sparse-checkout + 部分克隆（`--filter=blob:none`）能把体积降到只剩自己那块。
- `--cone` 模式按目录选，简单且快；非 cone 模式能写 gitignore 风格的模式但慢。
- 没检出的文件在仓库里依然存在，切分支、看历史都不受影响，只是工作区里看不到。
