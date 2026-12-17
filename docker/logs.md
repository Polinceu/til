# Docker：日志查看的几个参数

```bash
docker logs myapp                  # 看全部日志
docker logs -f myapp               # 实时跟，像 tail -f
docker logs --tail 100 myapp       # 只看最后 100 行
docker logs --since 2026-11-15T00:00:00 myapp  # 从某个时间开始
docker logs -t myapp               # 每行带时间戳
```

- 容器日志默认是 json-file 驱动，存在宿主机上，`docker inspect` 能看到路径。
- 日志一直涨会吃磁盘，`docker run --log-opt max-size=10m --log-opt max-file=3` 限制一下。
- 应用日志打到 stdout/stderr 就行，别在容器里再写日志文件。
