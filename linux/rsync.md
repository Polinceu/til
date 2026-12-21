# Linux：rsync，同步文件比 cp 聪明

```bash
# 本地同步目录（源目录后加 / 表示同步目录里的内容）
rsync -av src/ dst/

# 同步到远程机器
rsync -av src/ user@host:/backup/

# 只传改过的文件，-n 是先演练不真传
rsync -avn src/ dst/

# 删掉目标端多余的文件（镜像同步）
rsync -av --delete src/ dst/
```

- `-a` 是归档模式：保留权限、时间、链接；`-v` 看过程。
- 源目录结尾的 `/` 有没有，意思完全不同，写之前想清楚。
- `--delete` 会删文件，第一次用先加 `-n` 演练一遍。
