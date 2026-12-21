# proposal #1 — speculation_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-21T18:41:06Z

## rationale

この提案は、ボラティリティが高く、ヘビーテールの特徴を持つ領域を目指しています。特に、Nを最大限に近づけることで、参加者の相互作用が強化され、価格変動が大きくなることが期待されます。文献に基づく直接的な参照はありませんが、一般的なエージェントベースモデルの特性に基づいています。

## params

```json
{
  "B": 10,
  "C": 3.5,
  "M": 5,
  "N": 400,
  "S": 3,
  "T": 2500
}
```

## predicted_fingerprint

```json
{
  "volatility": 30.0,
  "kurtosis": 15.0,
  "hill_tail_index": 5.0,
  "acf_ret_l1": 0.1,
  "acf_absret_mean": 0.1,
  "leverage": 0.02,
  "acf_absret_long": 0.05,
  "acf_absret_decay": 0.01,
  "agg_kurt_decay": 1.5
}
```

- predicted_novelty_distance: `5.5`
