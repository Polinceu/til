# Python：difflib，算两段文本的差异

```python
import difflib

a = ["apple", "banana", "cherry"]
b = ["apple", "berry", "cherry", "date"]
for line in difflib.unified_diff(a, b, lineterm=""):
    print(line)

# get_close_matches：拼写纠错/模糊匹配
words = ["python", "java", "golang", "rust"]
print(difflib.get_close_matches("pythn", words))  # ['python']
```

- `unified_diff` 输出就是 git diff 那种格式，记得 `lineterm=""` 去掉多余空行。
- `SequenceMatcher.ratio()` 给 0~1 的相似度，粗筛重复文本够用。
- 输入要先 `splitlines()`，它按行比较，不按字符。
