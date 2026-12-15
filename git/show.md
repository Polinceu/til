# Git：show，看一次提交到底改了什么

```bash
# 看最新一次提交
git show

# 看某次提交（用短 hash）
git show a1b2c3d

# 只看改了哪些文件，不看具体内容
git show --stat a1b2c3d

# 只看某个文件的改动
git show a1b2c3d -- src/main.py
```

- `git show` 默认看最新提交，加 hash 就能看任意一次。
- `--stat` 先看改了哪些文件，再决定要不要看完整 diff。
- 结合 `git log --oneline` 找 hash，再用 `show` 看详情。
