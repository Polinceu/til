# Git：git grep，只搜被跟踪的文件

```bash
git grep "TODO"                 # 当前工作区所有被跟踪文件
git grep -n "def main"          # 带行号
git grep -l "import os"         # 只列文件名
git grep "config" -- '*.py'     # 限定路径模式
git grep "oldFunc" HEAD~5       # 在某个历史版本里搜
```

- 只搜仓库跟踪的文件，自动跳过 .gitignore 的东西，比 grep -r 干净。
- 搜历史版本不用切分支：`git grep pattern <commit>`。
- `-I` 跳过二进制文件，`-i` 忽略大小写，习惯和普通 grep 一致。
