# Docker：HEALTHCHECK，让容器自己报告健不健康

```dockerfile
# Dockerfile 里写
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

```bash
# 看健康状态
docker ps            # STATUS 列会显示 (healthy) 或 (unhealthy)
docker inspect --format='{{.State.Health.Status}}' myapp

# Compose 里依赖健康状态再启动
# depends_on:
#   condition: service_healthy
```

- 健康检查失败不代表容器会重启，它只是把状态标出来。
- Compose 里 `depends_on` 配 `service_healthy`，等依赖真的可用了再启动。
- 检查命令要轻量，别在健康检查里做重操作。
