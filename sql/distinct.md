# SQL：DISTINCT，去重查询

```sql
-- 城市列表，不重复
SELECT DISTINCT city FROM users;

-- 多列去重：组合不重复
SELECT DISTINCT city, age FROM users;

-- 统计有多少个不同城市
SELECT COUNT(DISTINCT city) FROM users;

-- DISTINCT 是对整行去重，不是某一列
SELECT DISTINCT city FROM users ORDER BY city;
```

- `DISTINCT` 作用于整行，`SELECT DISTINCT a, b` 是 (a, b) 组合去重。
- 只想对一列去重计数，用 `COUNT(DISTINCT col)`。
- 去重开销不小，大表上先确认有没有索引能帮忙。
