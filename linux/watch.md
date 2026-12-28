# Linux：watch，隔几秒看一次命令输出

```bash
# 每 2 秒刷新一次内存占用
watch -n 2 free -h

# 看磁盘用量变化
watch df -h

# 高亮变化的部分
watch -d -n 1 'ps aux | grep python'

# 退出：Ctrl+C
```

- 默认 2 秒刷新一次，`-n` 改间隔。
- `-d` 高亮两次输出不一样的地方，盯着变化很方便。
- watch 里命令带管道要加引号，不然管道会被外层 shell 先解析。
