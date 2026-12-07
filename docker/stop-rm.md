# Docker：stop、rm 和 rmi

```bash
docker stop web        # 停容器（给进程时间收尾）
docker rm web          # 删已停的容器
docker rm -f web       # 强制删正在跑的容器
docker rmi nginx       # 删镜像
docker ps -a           # 看所有容器，包括已停的
```

- `stop` 是优雅停，`kill` 是强制停，和 Linux 的 kill 一个道理。
- 删容器前要先停，`-f` 能一步到位但会丢容器里没保存的数据。
- `docker ps` 只看运行中的，`docker ps -a` 才看得到已停的。
