---

# 📊 顧客行動分析（Customer Behavior Analysis）

---

## ■ 概要
本分析では、売上データをもとに顧客の購買行動を分析し、  
購買頻度の違いや商品ごとの特徴を明らかにすることを目的とする。

---

## ■ 使用データ

以下の項目を使用

- customer_id（顧客ID）
- product_id（商品ID）
- order_date（購入日）
- quantity（購入数量）
- sales_amount（売上金額）

---

## ■ 分析内容

### ① 購入間隔分析

顧客ごとの購入間隔（日数）を算出し、リピート速度を分析

```python
df_sorted = df.sort_values(["customer_id", "order_date"])

df_sorted["purchase_order"] = (
    df_sorted.groupby("customer_id").cumcount() + 1
)

repeat_df = df_sorted[df_sorted["purchase_order"] >= 2].copy()

repeat_df["repeat_interval_days"] = (
    repeat_df["order_date"]
    - repeat_df.groupby("customer_id")["order_date"].shift(1)
).dt.days
```

### ② 高頻度顧客分析

```python
customer_summary = (
    df.groupby("customer_id")
    .agg(purchase_count=("order_id", "count"))
    .reset_index()
)

threshold = customer_summary["purchase_count"].quantile(0.7)

customer_summary["high_frequency_flg"] = (
    customer_summary["purchase_count"] >= threshold
)
```

### ③ 購入間隔の比較

```python
repeat_summary = (
    repeat_df
    .dropna(subset=["repeat_interval_days"])
    .groupby("customer_id")
    .agg(avg_repeat_interval_days=("repeat_interval_days", "mean"))
    .reset_index()
)

repeat_merged = pd.merge(
    customer_summary,
    repeat_summary,
    on="customer_id",
    how="left"
)

repeat_compare = (
    repeat_merged
    .groupby("high_frequency_flg")
    .agg(avg_repeat_interval_days=("avg_repeat_interval_days", "mean"))
    .reset_index()
)
```

---

## ■ 分析結果

### 【結果①】購入間隔の違い

- 高頻度顧客の方が購入間隔が短い
- 平均・中央値の両方で同様の傾向

⇒ 高頻度顧客は短い周期で継続購入している

### 【結果②】分布の特徴

- 高頻度顧客は常に短い間隔側に位置
- 非高頻度顧客は間隔が長い傾向

⇒購買頻度の差は「購入間隔」によって説明可能

### ■ 購入間隔の比較

![購買間隔グラフ](repeat_interval.png)

- 高頻度顧客は非高頻度顧客と比較して購入間隔が短く、
より高い頻度で継続的に購買していることが確認できる。
