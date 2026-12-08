# Linux：tar 打包解包就这几个

```bash
tar -czf backup.tar.gz dir/      # 打包并压缩
tar -xzf backup.tar.gz           # 解压到当前目录
tar -xzf backup.tar.gz -C /tmp/  # 解压到指定目录
tar -tzf backup.tar.gz           # 只看包里有什么，不解压
tar -czf - dir/ | ssh host "cat > /tmp/b.tar.gz"  # 打包直接传走
```

- 参数记忆：c 创建、x 解压、t 列表、z 用 gzip、f 指定文件名。
- 解压前先 `-t` 看一眼，确认顶层目录名，别解出一堆散文件。
- `-C` 切换目录再解压，`--strip-components=1` 可以去掉顶层目录。
