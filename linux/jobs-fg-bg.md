# Linux：Ctrl+Z、jobs、fg、bg 作业控制

```bash
sleep 100        # 前台运行中按 Ctrl+Z 暂停
jobs             # [1]+  Stopped   sleep 100
bg %1            # 让 1 号作业在后台继续跑
jobs             # [1]+  Running   sleep 100 &
fg %1            # 把 1 号作业拉回前台
# 直接后台启动
sleep 100 &
echo $!          # 刚才后台进程的 PID
```

- Ctrl+Z 是暂停（SIGTSTP）不是杀掉，进程还占着内存，fg/bg 后继续。
- 终端关掉时后台作业会收到 SIGHUP 被杀；想保活用 `nohup cmd &` 或 tmux。
- `kill %1` 可以按作业号杀，不用查 PID。
