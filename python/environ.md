# Python：用 os.environ 读配置

```python
import os

debug = os.environ.get("DEBUG", "0") == "1"
port = int(os.environ.get("PORT", "8000"))
api_key = os.environ["API_KEY"]  # 没有就直接报错，别悄悄用默认值
```

- `os.environ.get("X", 默认值)` 读不到给默认值；`os.environ["X"]` 读不到抛 KeyError。
- 环境变量全是字符串，数字、布尔要自己转类型。
- 密钥、token 放环境变量，别写进代码、别提交进仓库。
