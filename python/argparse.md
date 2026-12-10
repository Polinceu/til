# Python：argparse 三行写一个命令行工具

```python
import argparse

p = argparse.ArgumentParser(description="统计文件行数")
p.add_argument("file", help="要统计的文件")
p.add_argument("-n", "--top", type=int, default=5, help="只显示前几行")
args = p.parse_args()
print(args.file, args.top)
```

- 位置参数（`file`）必填；带 `-` 的是可选参数。
- `type=int` 会自动转类型，转失败直接报错退出，不用自己 try。
- `--help` 是免费送的，description 会显示在帮助里。
