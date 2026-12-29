# Docker：cp，在宿主机和容器之间拷文件

```bash
# 从容器里拷出来
docker cp myapp:/app/config.yml ./config.yml

# 从宿主机拷进去
docker cp ./data.csv myapp:/app/data.csv

# 拷整个目录
docker cp myapp:/app/logs ./logs

# 容器要先在运行（或至少创建过），停掉的容器也能 cp
docker cp stopped-container:/app/a.txt ./
```

- `docker cp` 不用进容器就能拿文件，查问题时最省事。
- 拷进去的文件权限默认是 root，应用读不到时查一下属主。
- 经常要双向同步文件，考虑用 volume 挂载而不是反复 cp。
