# proposal #1 — minority_game

- status: `proposed`
- type: `param_sweep`
- llm_model: `openai/gpt-4o-mini`
- created_at: 2026-12-07T22:33:13Z

## rationale

このスイープは、minority_game モデルのエージェント数を増加させることで、参加者間の競争を促進し、ボラティリティを高めることを目指しています。特に、Nを100に設定することで、エージェントの戦略の多様性が向上し、結果的に市場の動的挙動が強化されます。このアプローチは、群集行動の変化を観察するための重要なステップとなるでしょう。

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
  "kurtosis": 11.0,
  "hill_tail_index": 5.5,
  "acf_ret_l1": 0.05,
  "acf_absret_mean": 0.15,
  "leverage": 0.02,
  "acf_absret_long": 0.03,
  "acf_absret_decay": -0.01,
  "agg_kurt_decay": 0.8
}
```

- predicted_novelty_distance: `4.8`
