# Linux：diff，对比两个文件哪里不一样

```bash
# 基础对比：< 是第一个文件的行，> 是第二个文件的行
diff a.txt b.txt

# 忽略空白差异
diff -b a.txt b.txt

# 忽略大小写
diff -i a.txt b.txt

# 递归对比两个目录
diff -r dir1 dir2

# 生成统一格式的补丁（给别人打补丁就用它）
diff -u a.txt b.txt > fix.patch
```

- `diff` 的输出里，`a` 是增加，`d` 是删除，`c` 是修改。
- `-u` 格式带上下文，`patch` 命令可以直接用它打补丁。
- 对比目录时加 `-r`，不然只会说"这是目录"。
