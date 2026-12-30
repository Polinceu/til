# Linux：sort 和 uniq

```bash
sort names.txt              # 排序
sort -n numbers.txt         # 按数字排（不加 -n 会按字典序）
sort names.txt | uniq -c    # 计数去重
sort -r names.txt           # 倒序
```

- `sort` 默认按字典序排，`10` 会排在 `2` 前面，数字要加 `-n`。
- `uniq` 只去重"连续重复"的行，所以先 `sort` 再 `uniq`。
- `uniq -c` 前面加出现次数，找最频繁的值很好用。
