# SQL：ORDER BY + LIMIT 分页

```sql
-- 最新 10 条
SELECT * FROM orders ORDER BY created_at DESC LIMIT 10;

-- 分页：第 3 页，每页 10 条
SELECT * FROM orders ORDER BY id LIMIT 10 OFFSET 20;

-- 排序 NULL 的位置
SELECT * FROM users ORDER BY email IS NULL, email;  -- 有值的在前
```

- 没有 ORDER BY 的 LIMIT，结果顺序是不确定的，别依赖它。
- 深分页（OFFSET 几十万）会越来越慢，大表分页用"上次的最大 id"做游标。
- `LIMIT 10 OFFSET 20` 就是跳过 20 条取 10 条。
