# proposal #2 — minority_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-11-30T22:01:02Z

## rationale

この提案は、プライスレスモデルの特徴量空間における新しい領域を探索することを目指しています。Nを120に設定することで、エージェントの参加が増加し、結果としてリターンの分布がよりヘビーテール的になることが期待されます。

## params

```json
{
  "M": 5,
  "N": 120,
  "S": 3,
  "T": 2500
}
```

## predicted_fingerprint

```json
{
  "volatility": 40.0,
  "kurtosis": 15.0,
  "hill_tail_index": 20.0,
  "acf_ret_l1": 0.15,
  "acf_absret_mean": 0.02,
  "leverage": -0.02,
  "acf_absret_long": -0.005,
  "acf_absret_decay": 0.03,
  "agg_kurt_decay": 2.5
}
```

- predicted_novelty_distance: `5.0`
