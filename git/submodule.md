# Git：submodule，把另一个仓库嵌进来

```bash
git submodule add https://github.com/example/lib.git libs/lib
git status        # 多了 .gitmodules 和 libs/lib（记录的是某个 commit）
git clone --recurse-submodules <repo>   # 克隆时连子模块一起拉
git submodule update --init --recursive # 已克隆的仓库补拉子模块
git submodule update --remote           # 把子模块更新到远端最新
```

- 主仓库只记录子模块的 commit 指针，不记录它的文件内容。
- 子模块里改了代码要先在子模块提交推送，再回主仓库提交新指针。
- 忘了 --recurse-submodules 是最常见的坑，子模块目录会是空的。
