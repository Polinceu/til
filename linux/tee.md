# Linux：tee，输出同时去屏幕和文件

```bash
# 一边看日志一边存一份
tail -f app.log | tee /tmp/app-copy.log

# 追加而不是覆盖
echo "新行" | tee -a notes.txt

# 写需要 root 权限的文件（sudo 重定向不生效时的经典解法）
echo "127.0.0.1 myhost" | sudo tee -a /etc/hosts

# 一份输出分给多个文件
ls | tee a.txt b.txt
```

- `sudo echo x > /etc/hosts` 失败是因为重定向由当前 shell 执行、没 root 权限；`sudo tee` 让写文件的进程带 sudo。
- 默认覆盖，`-a` 追加；写系统文件前先想清楚要不要 -a。
- tee 的标准输出还能继续接管道，比如 `cmd | tee log.txt | grep error`。
