# Linux：flock，给脚本加文件锁

```bash
# 同一时刻只允许一个实例跑，抢不到锁直接退出
exec 200>/tmp/myjob.lock
flock -n 200 || { echo "already running"; exit 1; }
# ... 干活 ...
```

```bash
# 一行版：包装任意命令
flock -n /tmp/myjob.lock /path/to/job.sh
```

- cron 任务跑超时和下一轮重叠时，flock 是最简单的防重入手段。
- `-n` 非阻塞：抢不到立刻失败；不加则一直等。
- 锁随进程退出自动释放，脚本崩了也不会死锁。
