# Docker：build，把代码打成镜像

```bash
# 在当前目录按 Dockerfile 构建
docker build -t myapp:1.0 .

# 指定 Dockerfile 的位置
docker build -f docker/Dockerfile -t myapp:1.0 .

# 构建时传参数（配合 Dockerfile 里的 ARG）
docker build --build-arg VERSION=1.0 -t myapp:1.0 .

# 不用缓存，强制每层重新构建
docker build --no-cache -t myapp:1.0 .
```

- `-t` 是给镜像打名字和标签，没标签默认是 `latest`。
- 构建上下文是 `.` 这个目录，`.dockerignore` 能排除不需要的文件。
- 改了代码但构建没变化？先查是不是缓存了，`--no-cache` 验证一下。
