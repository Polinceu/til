# Python：hashlib，算摘要不用自己写

```python
import hashlib

data = "hello world".encode()

print(hashlib.md5(data).hexdigest())
# 5d41402abc4b2a76b9719d911017c592

print(hashlib.sha256(data).hexdigest())
# b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9

# 大文件：分块喂，别一次读进内存
h = hashlib.sha256()
with open("big.bin", "rb") as f:
    while chunk := f.read(8192):
        h.update(chunk)
print(h.hexdigest())
```

- 校验文件完整性用 sha256，md5 只适合做非安全的指纹。
- 密码千万别直接存 md5/sha256，要加盐并用专门的算法。
- 分块 `update` 多次调用和一次喂全部数据，结果一样。
