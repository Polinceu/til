# 网络：ping 排障的三步

```bash
ping -c 4 8.8.8.8        # 4 次就停，不然一直跑
ping -c 4 example.com    # 域名也能 ping，顺带测 DNS
ping -M do -s 1472 example.com  # 测 MTU（1472 + 28 字节头 = 1500）
```

- 能 ping 通 IP 但 ping 不通域名：DNS 的问题，查 `/etc/resolv.conf`。
- 丢包率高：先看是本地网关丢还是对端丢，`ping 网关` 对比一下。
- 有些服务器禁 ping，ping 不通不等于服务挂了，拿 `curl -I` 再确认。
