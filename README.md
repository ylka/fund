# 获取基金净值

基金没法看涨跌幅，懒得打开app，每天凌晨获取前一天基金净值，发送邮件，看邮件就好了

## 关键点位

指数名字、最大支撑点位、获取点位的 API 保存在 Supabase 的 index_levels 表(name、support_price、api_url)，当前点位每次实时获取，不保存。
蛋卷 API 取 data.current，雪球页面解析 div.stock-current strong。
