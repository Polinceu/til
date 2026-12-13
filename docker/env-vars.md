# Docker：往容器里传环境变量

```bash
docker run -e APP_ENV=prod -e PORT=8080 myapp
docker run --env-file .env myapp   # 一次传一堆
```

- `-e KEY=VALUE` 传一个，`--env-file` 从文件批量传。
- 密钥别写进 Dockerfile，写进 `--env-file` 的文件也别提交进仓库。
- 容器里读不到变量时，先 `docker exec 容器 env | grep KEY` 确认传没传进去。
