# proposal #1 — speculation_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-28T19:49:23Z

## rationale

この提案は、speculation_game モデルの特徴量空間の特定の領域を狙っています。特に、ボラティリティとクルトシスの高い領域を目指し、パラメータを変更することでより大きな価格変動を引き起こすことが期待されます。特に、Nを中程度に設定し、BとCを調整することで、エージェントの戦略の多様性を増し、特異な市場挙動を再現することを狙っています。

## params

```json
{
  "B": 8,
  "C": 2.5,
  "M": 4,
  "N": 300,
  "S": 3,
  "T": 2250
}
```

## predicted_fingerprint

```json
{
  "volatility": 25.0,
  "kurtosis": 12.0,
  "hill_tail_index": 18.0,
  "acf_ret_l1": 0.1,
  "acf_absret_mean": 0.2,
  "leverage": 0.02,
  "acf_absret_long": 0.05,
  "acf_absret_decay": -0.02,
  "agg_kurt_decay": 0.5
}
```

- predicted_novelty_distance: `4.5`
