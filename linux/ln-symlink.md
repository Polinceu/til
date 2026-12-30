# Linux：ln，软链接和硬链接的区别

```bash
# 软链接（符号链接）：像快捷方式，存的是路径
ln -s /opt/app/config.yml ~/config.yml
ls -l ~/config.yml   # lrwxrwxrwx ... config.yml -> /opt/app/config.yml

# 硬链接：同一份数据的另一个名字
ln /opt/app/data.txt ~/data.txt

# 查看 inode：硬链接两边 inode 相同
ls -i /opt/app/data.txt ~/data.txt
```

- 软链接可以跨文件系统、可以指向目录；原文件删了就变成断链。
- 硬链接不能跨文件系统、一般不能链目录；删掉一个名字数据还在，直到最后一个名字被删。
- `ln -s` 目标写相对路径时，是相对链接所在目录解析的，容易链错，拿不准就写绝对路径；覆盖已有链接用 `ln -sf`。
