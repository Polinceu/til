# Python：textwrap，把长文本折行和缩进

```python
import textwrap

s = "Python is a programming language that lets you work quickly and integrate systems more effectively."
print(textwrap.fill(s, width=40))

# dedent：去掉公共前导空白，写多行模板时很有用
code = "    def f():
        return 1
"
print(textwrap.dedent(code))

# shorten：截断并加省略号
print(textwrap.shorten(s, width=30, placeholder="..."))
```

- `fill` 返回折好行的字符串，`wrap` 返回行列表。
- `dedent` 只去掉所有行共有的前导空白，相对缩进保留。
- 命令行帮助文本、日志排版时比手动拼空格靠谱。
