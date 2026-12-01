# Docker：run 的常用参数

```bash
docker run -d --name web -p 8080:80 nginx   # 后台跑，映射端口
docker run --rm -it ubuntu bash              # 退出自动删容器
docker run -v /host/data:/data myapp         # 挂载目录
docker run -e KEY=value myapp                # 传环境变量
docker run --restart=always myapp            # 崩了自动重启
docker run --network mynet myapp             # 指定网络
```

- `-d` 后台，`-it` 交互，`--rm` 退出即删，三个最常用。
- `-p 宿主机:容器`，写反了就访问不通。
- 数据要持久化一定挂 volume，别写容器里，容器删了数据就没了。
