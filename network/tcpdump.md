# 网络：tcpdump，命令行抓包看个大概

```bash
# 抓 80 端口的包，只抓 10 个
sudo tcpdump -i any port 80 -c 10

# 抓某个主机的流量，不解析域名（快）
sudo tcpdump -n host 192.168.1.10

# 存成文件，用 Wireshark 打开细看
sudo tcpdump -i eth0 -w /tmp/capture.pcap

# 只看 SYN 包（谁在发起连接）
sudo tcpdump -n 'tcp[tcpflags] & tcp-syn != 0'
```

- 需要 root 或 CAP_NET_RAW 权限；`-i any` 抓所有网卡，排查时最省事。
- `-n` 不做 DNS 解析，避免抓包工具自己产生流量还拖慢输出。
- 线上抓包注意过滤条件和 `-c` 限量，全量抓高流量机器会把磁盘和 CPU 吃满。
