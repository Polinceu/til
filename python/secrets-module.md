# Python：生成密码/令牌用 secrets，别用 random

```python
import secrets, string

# 随机令牌（URL 安全）
print(secrets.token_urlsafe(16))  # 类似 'xK9..._aB'，每次不同
print(secrets.token_hex(8))       # 16 个十六进制字符

# 生成 12 位密码：字母+数字
alphabet = string.ascii_letters + string.digits
pwd = "".join(secrets.choice(alphabet) for _ in range(12))
print(pwd)

# 安全比较：防时序攻击
print(secrets.compare_digest("abc", "abc"))  # True
```

- `random` 是伪随机，种子可预测，生成密码、验证码、令牌必须用 `secrets`（走系统熵源）。
- `token_urlsafe(n)` 里 n 是字节数，生成的字符串会比 n 长（base64 编码）。
- 比较令牌/签名用 `compare_digest`，普通 `==` 会因提前返回泄露匹配长度。
