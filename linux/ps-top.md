# Linux：ps 和 top，看进程状态

```bash
ps aux | grep nginx     # 看某个进程（grep 自己也会被搜到，加 [n]ginx 避开）
ps -ef --forest         # 树形看父子关系
ps aux --sort=-%mem | head  # 按内存排序看前几名

top                     # 实时看，q 退出
top -u myuser           # 只看某用户
htop                    # 更好看的 top（需要安装）
```

- `ps aux` 的 STAT 列：R 运行、S 睡眠、D 不可中断睡眠、Z 僵尸。
- CPU 100% 先 `top` 看是谁，再 `ps -o pid,ppid,cmd -p <pid>` 看它是谁生的。
- 僵尸进程（Z）是父进程没回收，杀子进程没用，得找父进程处理。
