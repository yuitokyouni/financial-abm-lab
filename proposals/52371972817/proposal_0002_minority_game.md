# proposal #2 — minority_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-28T19:49:23Z

## rationale

このスイープは、minority_game モデルの特徴量空間の新しい領域を探索することを目指しています。特に、Mを増やすことでエージェントの戦略数を増やし、結果として市場の動的挙動をより複雑にすることが狙いです。このようにすることで、ボラティリティとクルトシスの特異なパターンを観察できると期待されます。

## params

```json
{
  "M": 5,
  "N": 100,
  "S": 3,
  "T": 2500
}
```

## predicted_fingerprint

```json
{
  "volatility": 30.0,
  "kurtosis": 16.0,
  "hill_tail_index": 20.0,
  "acf_ret_l1": 0.0,
  "acf_absret_mean": 0.01,
  "leverage": 0.01,
  "acf_absret_long": 0.0,
  "acf_absret_decay": -0.01,
  "agg_kurt_decay": 0.3
}
```

- predicted_novelty_distance: `5.0`
