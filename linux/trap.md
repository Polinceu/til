# Shell：trap，脚本退出时自动清理

```bash
#!/bin/bash
tmp=$(mktemp -d)
cleanup() {
  rm -rf "$tmp"
  echo "已清理 $tmp"
}
trap cleanup EXIT          # 无论正常结束还是出错都执行
trap 'echo 被中断; exit 130' INT  # Ctrl+C

echo "在 $tmp 里干活..."
sleep 1
# 脚本结束，cleanup 自动跑
```

- 临时文件/目录、锁文件、恢复终端状态，都适合挂在 `trap ... EXIT` 上。
- EXIT 不是信号而是 bash 的伪信号，正常结束、exit、set -e 出错退出都会触发。
- trap 的命令字符串用单引号，变量在触发时才求值；用双引号则在定义时就展开。
