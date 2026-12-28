# Same-Day Samples — 当天交付样品

首单锚点：¥19.9-49 / $15-30。私信开场：您好，这是同类样品，您发文件/大纲我先报交付时间和验收标准，确认再开工。

## 样品1 Python数据清洗前后对比
脏数据：`name,amount,date\n 张三 ,￥1,200,2026/1/2\n张三,1200,2026-01-02\n李四,,2026-01-03`
清洗后：`name,amount,date\n张三,1200,2026-01-02\n李四,0,2026-01-03`（去空格/货币符号/千分位、日期统一、去重、缺失填0）
```python
import pandas as pd
df=pd.read_csv('in.csv');df.columns=[c.strip() for c in df.columns]
for c in df.select_dtypes('object'):df[c]=df[c].str.strip()
df['amount']=df['amount'].astype(str).str.replace('[￥,]','',regex=True).astype(float).fillna(0)
df['date']=pd.to_datetime(df['date']).dt.date;df=df.drop_duplicates();df.to_csv('out.csv',index=False)
```
卖点：可复跑脚本+清洗报告，当天交付。

## 样品2 PPT一页样张
见 slide.html（深色科技风一页：标题/三要点/数据卡，可截图发买家）。卖点：母版统一、可编辑、当天套版。

## 样品3 中文产品文案（保温杯）
- 电商风：316不锈钢长效保温12小时，500ml大容量，通勤健身一杯搞定，今天下单明天用上。
- 情感风：冬天再冷，也有一口热的等你。
- 专业风：真空双层结构，杯口密封防漏，食品级材质，参数经得起对比。
卖点：3风格可选、标题+详情一套。
