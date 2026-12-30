# Linux：jq，命令行里的 JSON 处理器

```bash
echo '{"name": "amy", "age": 18}' | jq '.name'      # "amy"
echo '{"name": "amy", "age": 18}' | jq -r '.name'    # amy（去掉引号）

# 取嵌套字段
echo '{"user": {"id": 1}}' | jq '.user.id'  # 1

# 数组：取第一个、取长度
echo '[10, 20, 30]' | jq '.[0]'     # 10
echo '[10, 20, 30]' | jq 'length'   # 3

# 格式化输出：把压缩的 JSON 打漂亮
cat data.json | jq '.'
```

- `-r` 输出原始字符串，不带引号，写脚本时几乎必加。
- `jq '.'` 就是 JSON 格式化器，接口返回一坨时先过一遍它。
- 取不到的字段返回 `null`，不报错，配合 `//` 给默认值：`.name // "未知"`。
