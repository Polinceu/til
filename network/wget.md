# 网络：wget 下载文件

```bash
wget https://example.com/file.zip
wget -O data.zip https://example.com/file.zip   # 指定保存名字
wget -c https://example.com/file.zip             # 断点续传
wget -q https://example.com/file.zip             # 安静模式
```

- `-O` 指定保存的文件名，不加就是 URL 最后一段。
- `-c` 断点续传，大文件下载中断了不用从头来。
- 有些服务器会拒绝 wget 的默认 UA，被拦时加 `--user-agent` 换一个。
