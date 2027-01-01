# Docker：history，镜像每一层干了什么

```bash
docker history myimage:latest
# IMAGE          CREATED       CREATED BY                     SIZE
# <missing>      2 hours ago   CMD ["python", "app.py"]       0B
# <missing>      2 hours ago   COPY . /app                    12MB
# <missing>      2 hours ago   RUN pip install -r req.txt     180MB

docker history --no-trunc myimage   # 不截断完整命令
```

- 哪层最占体积一目了然，瘦身先砍大层。
- 构建缓存失效时，对照 history 看是哪一步开始重跑的。
- `--format` 可以只挑列输出，方便脚本处理。
