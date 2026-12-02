# 获取基金净值

基金没法看涨跌幅，懒得打开app，每天凌晨获取前一天基金净值，发送邮件，看邮件就好了

## 关键点位

`index.txt` 每行一个指数：`名字 最大支撑点位 获取点位的API`。蛋卷 API 取 `data.current`，雪球页面解析 `div.stock-current strong`。
指数点位保存到 Supabase 的 `index_levels` 表，建表 SQL：

```sql
create table index_levels (
  name text primary key,
  current_price numeric,
  support_price numeric,
  distance numeric,
  updated_at timestamptz default now()
);
```
