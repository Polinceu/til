# Linux：chown 改文件属主

```bash
sudo chown user:group file.txt   # 属主和属组一起改
sudo chown -R user:group dir/    # 递归改整个目录
sudo chown user file.txt         # 只改属主
```

- `chown` 要 root 权限，普通用户改不了别人的文件。
- 冒号左边是用户，右边是组；只写用户不改组。
- `-R` 递归，目录里所有文件一起改，误操作影响大，路径先确认。
