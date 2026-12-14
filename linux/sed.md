# Linux：sed，流编辑器，替换文本最顺手

```bash
# 把文件里的 foo 换成 bar（只改显示，不改文件）
sed 's/foo/bar/' file.txt

# 全局替换：一行里出现多次也全换
sed 's/foo/bar/g' file.txt

# 直接改文件：加 -i（先备份一份更稳）
sed -i.bak 's/foo/bar/g' file.txt

# 删行：删掉含 debug 的行
sed '/debug/d' app.log

# 只打印第 10 到 20 行
sed -n '10,20p' file.txt
```

- `s/旧/新/` 是 sed 最常用的命令，`g` 表示一行内全部替换。
- `-i` 直接改文件，养成先加 `.bak` 备份的习惯。
- 复杂的多行处理别硬上 sed，awk 或 Python 更合适。
