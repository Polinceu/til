# 网络：openssl s_client，手动查 TLS 证书

```bash
# 看服务器证书的颁发者、有效期、域名
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null   | openssl x509 -noout -issuer -subject -dates -ext subjectAltName

# 只看握手是否成功、用的 TLS 版本
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null   | grep -E "Protocol|Cipher|Verify return code"
```

- `-servername` 是 SNI，一个 IP 上挂多个站点时不带它可能拿到错误的默认证书。
- `Verify return code: 0 (ok)` 表示证书链验证通过；非 0 时看具体原因（过期、自签、域名不匹配）。
- 排查"浏览器报证书错误"时，先用它确认服务器实际下发的证书长什么样。
