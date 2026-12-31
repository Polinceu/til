# Docker：tag、push、pull 镜像流转

```bash
docker build -t myapp:1.0 .
docker tag myapp:1.0 registry.example.com/team/myapp:1.0
docker push registry.example.com/team/myapp:1.0
docker pull registry.example.com/team/myapp:1.0

docker tag myapp:1.0 myapp:latest   # latest 只是个普通标签
```

- tag 只是给镜像起别名，不复制数据，多个标签指向同一镜像。
- push 前标签里必须带仓库地址前缀，不然默认推 Docker Hub。
- 生产部署别用 latest 浮动标签，钉死版本号才能回滚和复现。
