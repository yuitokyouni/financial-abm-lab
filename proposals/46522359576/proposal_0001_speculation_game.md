# proposal #1 — speculation_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-11-30T22:01:02Z

## rationale

このパラメータスイープは、特徴量空間のヘビーテール領域を狙っています。選択したN、M、Bの値は、エージェントの戦略の多様性と相互作用を強化し、リターンの分布における厚い裾を生成することが期待されます。特に、参加者数の増加は集団行動を促進し、ボラティリティの高い状況を作り出します。

## params

```json
{
  "B": 8,
  "C": 2.5,
  "M": 4,
  "N": 300,
  "S": 3,
  "T": 2200
}
```

## predicted_fingerprint

```json
{
  "volatility": 15.0,
  "kurtosis": 12.0,
  "hill_tail_index": 5.0,
  "acf_ret_l1": 0.05,
  "acf_absret_mean": 0.1,
  "leverage": 0.01,
  "acf_absret_long": 0.02,
  "acf_absret_decay": -0.01,
  "agg_kurt_decay": 1.5
}
```

- predicted_novelty_distance: `4.5`
