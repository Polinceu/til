# Linux：echo 和引号

```bash
echo "hello"          # 输出一行
echo -n "hello"       # 不换行
echo "a" > out.txt    # 写文件（覆盖）
echo "b" >> out.txt   # 追加到文件
echo "PATH=$PATH"     # 双引号里变量会展开
echo 'PATH=$PATH'     # 单引号里原样输出
```

- `>` 覆盖写文件，`>>` 追加，别搞混，覆盖丢数据找不回来。
- 双引号里 `$变量` 会展开，单引号里原样输出。
- `echo -n` 不换行，适合拼一行输出。
