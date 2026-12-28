# Docker：docker stats 看容器资源占用

```bash
# 实时刷新所有容器的 CPU/内存/网络
docker stats

# 只看一次快照（脚本里用）
docker stats --no-stream

# 只看指定容器，并自定义列
docker stats --no-stream --format "{{.Name}} CPU:{{.CPUPerc}} MEM:{{.MemUsage}}" web db
```

- `docker stats` 默认像 top 一样持续刷新，Ctrl+C 退出；自动化采集记得加 `--no-stream`。
- MEM% 是占用相对容器内存上限的百分比；没设上限时相对宿主机总内存。
- 容器内存逼近上限会被 OOM kill，`docker inspect` 里看 `OOMKilled` 字段确认。
