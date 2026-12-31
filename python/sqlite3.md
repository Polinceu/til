# Python：sqlite3，标准库自带的小数据库

```python
import sqlite3

con = sqlite3.connect(":memory:")  # 内存库；传文件名就是落盘
cur = con.cursor()
cur.execute("CREATE TABLE notes (id INTEGER PRIMARY KEY, title TEXT)")
cur.execute("INSERT INTO notes (title) VALUES (?)", ("第一条",))
cur.executemany("INSERT INTO notes (title) VALUES (?)", [("第二条",), ("第三条",)])
con.commit()

for row in cur.execute("SELECT id, title FROM notes ORDER BY id"):
    print(row)  # (1, '第一条') ...

print(cur.execute("SELECT COUNT(*) FROM notes").fetchone()[0])  # 3
con.close()
```

- 参数永远用 `?` 占位符传，不要用 f-string 拼 SQL，防注入也防引号转义问题。
- 写操作后记得 `commit()`；用 `with con:` 可以自动提交/回滚。
- 单机小工具、缓存、本地数据存 sqlite 比 JSON 文件好查得多，还自带事务。
